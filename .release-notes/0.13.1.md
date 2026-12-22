## Fix compile error on 32-bit platforms

mare didn't compile on 32-bit platforms, because it shifted a `USize` by more than 31 bits. It does now.

A WebSocket frame can say that it has more than 4 GB of payload. On a 32-bit platform, mare closes the connection with the status "message too big" when a client sends such a frame.

