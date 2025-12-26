# D-Chat — Real-time WebSocket Chat (Spring Boot + STOMP)

D-Chat is a lightweight real-time chat application built with Spring Boot using **STOMP over WebSocket** (with **SockJS** fallback).  
It demonstrates a clean baseline architecture for pub/sub messaging with `/app` application destinations and `/topic` broadcasts.


---

## Demo
- Local: `http://localhost:8080/chat` (depending on your controller/view mapping)
- WebSocket endpoint: `/chat` (SockJS)

---

## Core Capabilities
- Real-time broadcast chat using STOMP
- SockJS fallback for environments where native WebSocket is restricted
- Simple message model: `sender`, `content`
- Minimal UI client implemented with `sockjs-client` + `stomp.js`

---

## Architecture Overview
### Message flow
1. Client opens a SockJS connection to `/chat`
2. Client subscribes to `/topic/messages`
3. Client sends a message to `/app/sendMessage`
4. Server routes messages from `/app/**` to controller methods and broadcasts to `/topic/**`

Spring’s STOMP setup follows the standard separation:
- `/app/**` → handled by `@MessageMapping` methods
- `/topic/**` → handled by the in-memory broker for subscriptions/broadcasts.

---

## Endpoints & Destinations
### WebSocket / SockJS
- SockJS endpoint: `GET /chat`

### STOMP
- Subscribe: `/topic/messages`
- Send: `/app/sendMessage`

---

## Tech Stack
- Java 17
- Spring Boot
- Spring WebSocket (STOMP)
- Thymeleaf (server-rendered view)
- Bootstrap (UI)
- SockJS + stomp.js (client)

---


## Getting Started (Local)
### Prerequisites
- Java 17
- Maven 3.x

### Run
`mvn spring-boot:run`


Then open the application in the browser (based on your MVC route):
- `http://localhost:8080/chat`

---


