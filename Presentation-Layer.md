# Requirements
* The Conga project should support high performance binary message encodings. First among them is [Simple Binary Encoding](https://github.com/FIXTradingCommunity/fix-simple-binary-encoding) (SBE), a FIX standard. SBE supports all FIX datatypes and deterministic message layouts enforced by templates.
* The project should allow substitution of other message encodings. Message wire format should be isolated from business logic.

# Implementation
In the initial implementation, both application and session messages are encoded with the same protocol. However, this is not an absolute requirement. It would be possible encode application and session messages differently.

Module `conga-common-sbe` contains two SBE message schemas, one for FIXP session messages, and another for sample application messages. The module build encoders and decoders for defined messages.

## Possible Future Enhancements
Implementers who wish to use a different message encoding need to create a new module, equivalent to `conga-common-sbe`, with encoders and decoders for application and session messages. For the application messages, implementers need to realize the interfaces in package `io.fixprotocol.conga.messages` of module `conga-common`.
