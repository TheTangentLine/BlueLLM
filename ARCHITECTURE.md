# Architecture & Protocol Design

## 1. High-Level Architecture

The system follows a **Headless Server / Rich Client** pattern over a **GATT (Generic Attribute Profile)** architecture.

```mermaid
graph LR
    User[Mobile User] -->|UI Input| Client[Flutter App]
    Client -->|BLE Write| Server[Python Server]
    Server -->|Inference| LLM[Llama-3 Model]
    LLM -->|Token Stream| Server
    Server -->|BLE Notify| Client
    Client -->|Reassembly| User
```

## 2. Project Folder Strucucture

```
blue-llm-project/
├── server/
│   ├── model.gguf                # The Quantized LLM (Llama-3)
│   ├── server.py                 # Main Entry: Handles BLE & Inference
│   └── requirements.txt          # Python dependencies
│
└── client/
    ├── lib/
    │   ├── main.dart             # Entry Point
    │   ├── core/
    │   │   ├── constants/        # UUID Definitions
    │   │   └── services/         # Bluetooth Driver Logic
    │   └── features/
    │       ├── chat/             # Chat UI & State Management
    │       └── connection/       # Scanning & Pairing Screens
    └── pubspec.yaml
```

## 3. Tech Stack

| Layer                | Technology              | Rationale                                                                     |
| -------------------- | ----------------------- | ----------------------------------------------------------------------------- |
| **Client UI**        | **Flutter (Dart)**      | Single codebase for iOS/Android; `robust flutter_blue_plus` library.          |
| **Transport**        | **Bluetooth LE (GATT)** | Low energy, works on iOS without MFi, supports "Server" mode on standard PCs. |
| **Server Logic**     | **Python 3**            | Native support for AI libraries; easy Bluetooth access via `bleak/bless`.     |
| **Inference Engine** | **llama.cpp (GGUF)**    | CPU-optimized inference allows running on non-GPU laptops.                    |

## 4. The Blue-LLM Protocol (v1.0)

### 4.1 Service Definition

The Server advertises a custom Primary Service.

- **Service UUID:** `A07498CA-AD5B-474E-940D-16F1FBE7E8CD`

### 4.2 Characteristics

The protocol uses two distinct characteristics for full-duplex communication.

| Characteristic    | UUID         | Properties | Purpose                                        |
| ----------------- | ------------ | ---------- | ---------------------------------------------- |
| **PROMPT_CHAR**   | `...FEC021B` | `WRITE`    | Client writes user query here (UTF-8 encoded). |
| **RESPONSE_CHAR** | `...FEC021C` | `NOTIFY`   | Server pushes token chunks here.               |

### 4.3 Fragmentation Strategy

Bluetooth LE has a limited MTU (Maximum Transmission Unit). Sending a 1KB paragraph will fail.

- **Server Logic:**

1. LLM generates a token (e.g., "Hello").
2. Server encodes to UTF-8 bytes.
3. If bytes > 20 (Safety limit), split into multiple packets.
4. Write packet to RESPONSE_CHAR.
5. Wait 20ms (Buffer drain).`
6. Repeat.

- **Client Logic:**

1. Subscribe to `RESPONSE_CHAR`.
2. On `valueReceived`: Append bytes to `CurrentMessageBuffer`.
3. Decode UTF-8 to String and update UI.

### 4.4 Control Signals

Since the stream is continuous, we need a delimiter to signal "Done Generating."

- **End Token:** `<<END>>`
- **Behavior:** When Client buffer contains `<<END>>`, it strips the tag, finalizes the UI bubble, and re-enables the input field.

## 5. Data Flow Sequence

1. **Handshake:**

- Server starts advertising `Service UUID`.
- Client scans, finds UUID, and connects.
- Client negotiates MTU (requests 512 bytes).
- Client subscribes (Enables Notifications) on `RESPONSE_CHAR`.

2. **Request:**

- User types "Why is sky blue?".
- Client converts to bytes -> Writes to `PROMPT_CHAR`.

3. **Processing:**

- Server receives write request.
- Server invokes `llm(prompt, stream=True)`.

4. **Response (Streaming):**

- **T=0ms:** Server sends "The" -> Client displays "The".
- **T=50ms:** Server sends " sky" -> Client displays "The sky".
- **T=100ms:** Server sends " is" -> Client displays "The sky is".
- ...
- **T=End:** Server sends `"<<END>>"`.
- Client stops listening and unlocks UI.

## 5. Security Model

- **Pairing:** Relies on OS-level Bluetooth pairing (Just Works / Passkey) for link-level encryption.

- **Visibility:** Server is only discoverable when the Python script is running.

- **Data Persistence:** No logs are saved on the Server. RAM-only operation ensures privacy if the Server hardware is seized.
