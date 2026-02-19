# Local-First iOS Todo Assistant (On-Device Model)

A privacy-first, native iOS application designed to convert natural language into reliable task management state using on-device LLMs.

---

## 1. Vision & Scope

### Core Principles
1. **Privacy First:** All inference and data storage happen on-device. No user data leaves the hardware.
2. **Deterministic Reliability:** Natural language is a *UI layer*; the source of truth is a structured local database.
3. **High Availability:** Core features (create, update, list) must work offline.

### Launch Policy (Selected)
*   **Tiered Support (Broader Reach):** 
    *   **Tier 1:** Native Apple Foundation Models for hardware supporting Apple Intelligence.
    *   **Tier 2:** Bundled `llama.cpp` runtime (XCFramework) for older hardware.

---

## 2. The "Intelligence" Pipeline

To ensure reliability, the app processes user input through a strictly defined pipeline rather than direct model-to-database mutation.

### Step 1: Deterministic Normalization
Before the LLM is invoked, Swift-native logic (e.g., `RelativeDateTimeFormatter`) normalizes the input. 
*   *Input:* "Remind me to buy milk tomorrow"
*   *Injected Context:* "Current Date: 2026-02-19. User Timezone: EST."

### Step 2: Structured Intent Extraction
The LLM must output a valid JSON schema. If the output is non-compliant, the pipeline triggers a single retry with a "repair" prompt before failing over to a clarifying question.

```json
{
  "action": "create|update|complete|delete|list|reschedule|clarify",
  "task_ref": { "id": "uuid?", "query": "string?" },
  "fields": {
    "title": "string",
    "due_at": "ISO-8601",
    "priority": "low|medium|high",
    "tags": ["string"]
  },
  "confidence": 0.0,
  "requires_confirmation": boolean,
  "clarifying_question": "string?"
}
```

### Step 3: Validation & State Machine (TaskEngine)
The `TaskEngine` validates the extraction:
1.  **Confidence Check:** If `confidence < 0.85`, ask for clarification.
2.  **State Merge:** For `update` actions, the Engine fetches the current `Task`, merges suggested changes, and validates the resulting object.
3.  **Destructive Guard:** `delete` or "Clear All" actions require a mandatory UI confirmation.

---

## 3. Data & Persistence

### SwiftData Models
*   **`Task`**: Core entity (`id`, `title`, `status`, `dueAt`, `priority`, `tags`, etc.).
*   **`TaskEvent`**: An immutable audit log of every mutation. 
    *   Stores `payloadBefore` and `payloadAfter`.
    *   Enables the **10-20 second Undo window** by reverting to the previous event state.
*   **`ConversationSummary`**: A rolling, compact history used only for LLM context, not as a data source.

---

## 4. Hardware & Runtime Strategy

### `ModelProvider` Interface
A protocol-based abstraction allows the app to swap runtimes at launch:
*   **`AppleIntelligenceProvider`**: Leverages `FoundationModels` framework for M1/A17+ chips.
*   **`LlamaCppProvider`**: Loads a quantized GGUF model via XCFramework for older devices.

### Thermal & Battery Guardrails
*   **Token Limits:** Context window is capped at 5 recent turns + relevant task metadata.
*   **Inference Throttling:** Background indexing or complex extractions are paused during low-power mode or high thermal state.

---

## 5. 10-Week Delivery Roadmap

1.  **Week 1-2:** Core Data Layer (SwiftData) & Basic CRUD UI.
2.  **Week 3-4:** `ModelProvider` implementation & Intent Extraction (JSON Schema).
3.  **Week 5-6:** Intent Pipeline integration (Normalization + TaskEngine State Machine).
4.  **Week 7-8:** Audit Logs, Undo functionality, and App Intents/Shortcuts.
5.  **Week 9-10:** `llama.cpp` Fallback, Battery/Latency profiling, and TestFlight.

---

## 6. Quality Gates

*   **Accuracy:** >95% success rate on "Gold Standard" command corpus.
*   **Safety:** 0% rate of unconfirmed destructive actions.
*   **Latency:** P50 < 1.5s for initial extraction on Tier 1 devices.
*   **Stability:** >99.5% crash-free rate.
