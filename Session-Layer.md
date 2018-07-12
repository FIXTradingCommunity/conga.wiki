# Requirements
The session layer should support configurable message delivery guarantees and asymmetrical delivery requirements for each direction. Supported delivery guarantees should include these flows:
* **Idempotent**: guarantee at-most-once delivery
* **Recoverable**: guarantee exactly-once message delivery
* **Unsequenced**: best-effort delivery supported by the underlying transport 
* **None**: no application messages flow in one direction of a session

The session layer should take advantage of the services of lower level protocols and avoid duplication of effort with regard to:
* In-sequence packet delivery and flow control (TCP)
* Message framing (WebSocket)
* Authentication and encryption (TLS)
