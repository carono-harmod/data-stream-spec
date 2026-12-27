# Framed Data Stream

Identifier: harmod.data-stream
Version: 0.1.0 (draft)
Normative terms follow BCP 14 and the Harmod Specification Standard.

## Scope

This independently publishable capability defines its own data representation or behavior. It makes no assumptions about the source, the user interface, the recipient, or the application. No other module is required to use it. Refer to the machine-readable contract for its operation schemas.

## Requirements

DATA-STREAM-001: Open allocates an isolated stream with a unique opaque identifier and expected sequence 0. Append MUST accept only the next sequence, return the frame unchanged, and advance the accepted count once. Concurrent append operations MUST have an atomic order. Duplicate, out-of-order, unknown or terminal stream frames MUST fail explicitly without advancing state.

DATA-STREAM-002: Close terminates the open stream and returns its count. Cancel terminates it without rolling back already accepted frames. Operations on one stream MUST NOT mutate another. UNKNOWN_STREAM, STREAM_CLOSED and INVALID_SEQUENCE distinguish failure conditions. No requirement to buffer, concatenate, store or interpret frames. Native transport streaming, unsolicited callbacks and resource recovery are not specified here.

DATA-COMMON-001: Implementations MUST declare limits and enforce authorization; reject invalid input or exceeded limits without implying persistence, delivery or processing. Optional metadata is opaque and never grants authority. Use INVALID_INPUT, RESOURCE_LIMIT and ACCESS_DENIED as applicable.

## Integration and conformance

The composition explicitly selects an implementation or adapter if this capability is needed. Merely installing it MUST NOT change other modules. The capability can be used by user-input, other sources, or no source at all. The portable cases are draft requirements, not executed test results. An implementation must pin this specification and demonstrate conformance.
