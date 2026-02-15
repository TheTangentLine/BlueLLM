# Blue-LLM: Tethered Intelligence Protocol (TIP) Specification

## 1. Overview

**Blue-LLM** is an offline, air-gapped system that enables low-power mobile devices to access Large Language Model (LLM) intelligence by tethering to a nearby compute node via Bluetooth Low Energy (BLE). This system decouples "Intelligence" (Compute) from "Connectivity" (Internet), allowing for AI assistance in environments with zero network infrastructure.

## 2. Goals & Objectives

- **Zero Internet Dependency:** The system must function entirely without Wi-Fi, 4G/5G, or cloud access.
- **Universal Accessibility:** The client must run on standard consumer hardware (Android/iOS) without requiring specialized NPU/GPU hardware on the phone itself.
- **Low Latency Perception:** The user must see text streaming in real-time (token-by-token) rather than waiting for full generation.
- **Security:** The system must operate in a strictly local, peer-to-peer manner, invisible to the public internet.

## 3. System Components

### 3.1 The "Brain" (Server Node)

- **Role:** Runs the LLM inference and manages the Bluetooth GATT server.
- **Hardware Requirement:** Laptop (Windows/Linux/Mac) or High-end SBC (e.g., Jetson/Orange Pi) with >= 8GB RAM.
- **Software:** Python 3.10+, `bleak`, `llama-cpp-python`.

### 3.2 The "Terminal" (Client Node)

- **Role:** Provides the chat UI, sends prompts, and reassembles incoming data streams.
- **Hardware Requirement:** Android (API 21+) or iOS (12.0+) smartphone.
- **Software:** Flutter Mobile Application.

## 4. Functional Requirements

### 4.1 Connection Phase

- **REQ-01:** The Client must be able to scan for and identify the Server by a specific Service UUID.
- **REQ-02:** The Client must automatically handle BLE connection parameters (MTU negotiation) to maximize throughput.
- **REQ-03:** The App must display a visual indicator of connection status (Connected/Disconnected).

### 4.2 Interaction Phase

- **REQ-04:** The User must be able to input text prompts via the mobile keyboard.
- **REQ-05:** The Server must accept prompts up to 512 characters.
- **REQ-06:** The Server must acknowledge receipt of the prompt immediately.
- **REQ-07:** The Server must stream the AI response back to the Client in chunks (tokens).

### 4.3 Protocol Handling

- **REQ-08:** The System must implement a fragmentation strategy to handle BLE Maximum Transmission Unit (MTU) limits (default ~23 bytes, max ~512 bytes).
- **REQ-09:** The Client must detect the "End of Turn" signal to unlock the input field for the next query.

## 5. Non-Functional Requirements

- **Performance:** Latency between "Send" and "First Token Received" should be < 2 seconds.
- **Reliability:** The app must automatically attempt to reconnect if the Bluetooth link drops.
- **Battery:** The Client app should minimize radio usage when idle (stop scanning after connection).

## 6. Constraints

- **Range:** ~10-30 meters (Bluetooth 5.0 limitation).
- **Bandwidth:** ~2 Mbps theoretical, ~100 kbps practical (Text-only; no image/audio support in v1).
- **Concurrent Users:** v1 is limited to **1 Client per Server** to preserve LLM VRAM resources.
