# Portfolio Case Study: AI Property Bot

## Section 1: Context

### One-paragraph description
The **AI Property Bot** is a production-grade conversational agent designed to automate real estate discovery and listing management across WhatsApp and Web channels. Built using LangGraph and FastAPI, it allows users to search for properties, list new ones via natural language, and manage interactions with potential buyers/sellers. The bot serves as an intelligent intermediary, using LLMs to extract structured property data from unstructured chats and managing complex multi-turn negotiations.

### Primary technical constraints
*   **Platform Lifecycle**: Adhering to the Meta WhatsApp Business API's 24-hour service window for session-based messaging.
*   **LLM Throughput**: Managing token rate limits (TPM/RPM) and latency for multi-agent reasoning chains (Superviser, Searcher, Lister).
*   **State Persistence**: Maintaining a consistent conversation "brain" across a distributed Dockerized environment with high concurrency.

---

## Section 2: Technical Implementation

### Architecture Diagram
```mermaid
graph TD
    User["📱 User (WhatsApp/Web)"] -- "Webhook (POST)" --> API["⚡ FastAPI Backend"]
    API -- "Background Task" --> IO["🛠️ IOManager (Preprocess)"]
    IO -- "Lock/Key Rotation" --> Redis["💾 Redis"]
    IO -- "Load Context" --> PG["🗄️ PostgreSQL"]
    IO -- "Execute" --> LG["🧠 LangGraph Engine"]
    
    subgraph "LangGraph Agent"
        LG --> Superviser["👤 Superviser"]
        Superviser --> Searcher["🔍 Searcher Agent"]
        Superviser --> Lister["📝 Lister Agent"]
        Searcher --> Tools["🔧 Property Tools"]
    end
    
    LG -- "Updated State" --> PG
    LG -- "Response" --> Post["✉️ IOManager (Postprocess)"]
    Post -- "Direct API Call" --> Meta["Meta/2Chat API"]
```

**Explanation**: The architecture adopts a decoupled "Gateway-Brain" pattern where a FastAPI backend handles high-concurrency webhooks and offloads the heavy LangGraph reasoning to background workers. This ensures the communication platform (WhatsApp) receives an immediate acknowledgment, while Redis prevents race conditions by locking active sessions during agent processing.

### Code Walk-through: Critical Function
The `IOManager.preprocess` function (located in [input_ouput_manager.py](file:///c:/Users/pooja/Downloads/properties.ai/AI-properties/my_app/my_agent/agent_handler/input_ouput_manager.py#L287-389)) is critical as it serves as the project's normalization layer.

```python
async def preprocess(self) -> Tuple[bool, AgentState|None]:
    # 1. Platform Normalization: Unpacks Meta, 2Chat, or Web payloads into a standard format.
    if self.source == "meta_whatsapp":
        unpacked = await self._unpack_meta_payload()
    # ...
    
    # 2. Media Buffering: If the message contains media, it accumulates items in a buffer
    # instead of triggering the LLM immediately, saving tokens and processing time.
    if isinstance(unpacked, dict) and unpacked.get("is_media"):
        await message_buffer_manager.add_message(...)
        return False, None # Suspend execution until buffer expires or text arrives
    
    # 3. Session Locking & State Integrity: Checks guardrails and retrieves historical 
    # context from Postgres to ensure the agent has full "memory" of the user.
    allowed, state = await agent_guardrails.is_allowed(thread_id)
    state = await session_manager.get_session_state(thread_id, user_query=message)
    
    return True, state
```

### Data Flow: Key Operation (Property Search)
1.  **Ingress**: A user sends "Hi, find me a 2BHK in Mumbai" via WhatsApp.
2.  **Preprocessing**: FastAPI pushes the JSON to `IOManager`, which retrieves the user's profile and last 10 messages from PostgreSQL.
3.  **Routing**: The `Superviser` node in LangGraph identifies the "Searcher" intent and routes the state to the `searcher_agent_node`.
4.  **Tool Execution**: The Searcher calls the `property_match_tool`, querying the database for listings matching the criteria.
5.  **Egress**: The `postprocess` function receives the formatted property list, extracts image URLs, and sends a multi-part WhatsApp message (Text + Images) back to the user.

---

## Section 3: Technical Decisions

### Technology Choices & Trade-offs
1.  **LangGraph for Orchestration**:
    *   *Trade-off*: Steep learning curve compared to linear LangChain chains.
    *   *Decision*: Chosen because it natively supports **cycles** (e.g., the agent asking the user for clarification if a listing is incomplete) and provides fine-grained control over state updates via "Checkpointers".
2.  **Redis for LLM Key Rotation**:
    *   *Trade-off*: Increased infrastructure overhead (another container).
    *   *Decision*: Essential for bypasssing free-tier LLM rate limits. By storing "exhausted" flags in Redis with a 24-hour TTL, the `GeminiLoadBalancer` can seamlessly switch between multiple API keys without restarting the app.

### Scaling Bottleneck & Mitigation
**Bottleneck**: **LLM Rate Limits (429 Errors)**. In a multi-agent system, a single user request can trigger 3-5 LLM calls, quickly exhausting individual API key quotas.
**Mitigation**: Implementation of a **Custom Load Balancer** ([load_balancer.py](file:///c:/Users/pooja/Downloads/properties.ai/AI-properties/my_app/my_agent/utils/load_balancer.py)). It implements a Singleton manager that monitors "working" vs "exhausted" keys in Redis. When a key failure is detected, it automatically rotates to the next available healthy key in mid-execution, ensuring zero downtime for the user.

---

## Section 4: Learning & Iteration

### Technical Mistake & Learning
**Mistake**: Initially treating all Meta Webhook notifications as user messages. This led to "echo-processing" loops where the bot would try to "respond" to its own delivery receipts (status: delivered).
**Learning**: Production webhooks require a strict **Event Filtering** layer. I implemented a robust check in `_unpack_meta_payload` to explicitly ignore `statuses` and only process `messages` objects.

### One thing I'd do differently today
I would implement a **Task Queue (Celery/RabbitMQ)** for the background processing. Currently, the project uses FastAPI's `BackgroundTasks`, which is memory-resident. If the server restarts while an agent is thinking, that conversation state is lost. A persistent task queue would provide better durability and retry logic for the complex reasoning chains.
