---
'ai': patch
'@ai-sdk/react': patch
---

fix(ai): stop upstream generation when the last stream consumer cancels

Cancelling the consumer of a `streamText` result (e.g. when the HTTP client
disconnects or the user stops the response) now propagates upstream and
cancels the provider stream, instead of letting the model keep generating
(and accruing token usage) in the background. Cancellation that originates
from a downstream error does not tear down the pipeline, and the stream
keeps running while other consumers are still active.

feat(react): throttle `useChat` message updates by default

`useChat` now throttles message and data updates with a 50ms default so
providers that stream very small chunks no longer trigger a re-render per
chunk. Pass `throttle: 0` to disable throttling, or a custom interval to
override the default.
