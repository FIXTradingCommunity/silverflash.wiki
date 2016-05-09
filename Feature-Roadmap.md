## Release 1.1
**Goal: Implement all FIXP features** -- conformant to [FIXP specification Release Candidate 3](https://github.com/FIXTradingCommunity/fixp-specification) and [SBE specification Release Candidate 4](https://github.com/FIXTradingCommunity/fix-simple-binary-encoding)

## Release 1.0
**Goal: Implement all FIXP features** -- conformant to [FIXP specification Release Candidate 2](https://github.com/FIXTradingCommunity/fixp-specification).
* Point-to-point session negotiation and establishment, transport unbinding, and end of logical flow
* All flow types: Recoverable, Idempotent, Unsequenced, None
* Retransmission request and retransmission for Recoverable flow
* NotApplied gap notification for Idempotent flow
* Multicast session with Topic message
* Session multiplexing

**Goal: integration with presentation layer**
* Message framing -- pluggable framing header including simple message size prefix and [Simple Open Framing Header](https://github.com/FIXTradingCommunity/fix-simple-open-framing-header)
* Session messages encoded with [Simple Binary Encoding (SBE)](https://github.com/FIXTradingCommunity/fix-simple-binary-encoding)

**Goal: integration with transport layer**
* Transport wrappers for TCP, UDP unicast, UDP multicast, in-memory transport for internal messaging

**Goal: message storage for Recoverable flows**
* At least one cluster implementation and at least one in-memory store implementation

## To be prioritized
* Out-of-band recovery

