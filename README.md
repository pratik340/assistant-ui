## aui-perf nightly record

_2 points · 2026-12-04T14:03:38.872Z to 2026-12-05T13:32:44.750Z · latest runner: AMD EPYC 7763 64-Core Processor · Node v26.14.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 847.05µs |  |  | 845.78µs | 847.05µs | 2 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.270ms |  |  | 1.270ms | 1.291ms | 2 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 53.71µs |  |  | 53.71µs | 54.73µs | 2 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 612.35µs |  |  | 612.35µs | 617.18µs | 2 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 9.504ms |  |  | 9.504ms | 9.536ms | 2 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 268.10µs |  |  | 268.10µs | 271.54µs | 2 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 2.420ms |  |  | 2.410ms | 2.420ms | 2 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 9.491ms |  |  | 9.467ms | 9.491ms | 2 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 9.48µs |  |  | 9.48µs | 9.67µs | 2 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 84.63µs |  |  | 84.63µs | 85.93µs | 2 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 336.11µs |  |  | 336.11µs | 340.41µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 139.20µs |  |  | 139.20µs | 144.38µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 93.50µs |  |  | 93.50µs | 96.28µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 98.03µs |  |  | 98.03µs | 100.97µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 353.47µs |  |  | 351.83µs | 353.47µs | 2 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 72.83µs |  |  | 72.83µs | 73.34µs | 2 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 801.81µs |  |  | 801.81µs | 837.84µs | 2 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 10.59µs |  |  | 10.59µs | 10.74µs | 2 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 87.42µs |  |  | 87.42µs | 88.83µs | 2 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 717.80µs |  |  | 717.80µs | 744.95µs | 2 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 5.824ms |  |  | 5.824ms | 5.985ms | 2 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 23.066ms |  |  | 23.066ms | 23.560ms | 2 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 3.782ms |  |  | 3.782ms | 3.929ms | 2 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 99.163ms |  |  | 99.163ms | 109.862ms | 2 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 16.841ms |  |  | 16.841ms | 18.357ms | 2 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 303.38µs |  |  | 303.38µs | 312.79µs | 2 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.887ms |  |  | 2.887ms | 2.913ms | 2 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 11.470ms |  |  | 11.470ms | 11.736ms | 2 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 277.36µs |  |  | 268.42µs | 277.36µs | 2 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 2.318ms |  |  | 2.318ms | 2.522ms | 2 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 80.18µs |  |  | 80.18µs | 80.79µs | 2 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 812.82µs |  |  | 812.82µs | 826.91µs | 2 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 4.278ms |  |  | 4.278ms | 4.363ms | 2 |
| external-message-conversion › core: external message tool results › 100 matches | 93.42µs |  |  | 93.42µs | 95.41µs | 2 |
| external-message-conversion › core: external message tool results › 1000 matches | 951.85µs |  |  | 951.85µs | 951.88µs | 2 |
| external-message-conversion › core: external message tool results › 5000 matches | 4.926ms |  |  | 4.926ms | 5.054ms | 2 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 41.02µs |  |  | 41.02µs | 42.48µs | 2 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 404.02µs |  |  | 404.02µs | 417.70µs | 2 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 2.114ms |  |  | 2.114ms | 2.177ms | 2 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.27µs |  |  | 0.27µs | 0.27µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.47µs |  |  | 0.47µs | 0.47µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.47µs |  |  | 2.47µs | 2.48µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.65µs |  |  | 0.65µs | 0.66µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 3.50µs |  |  | 3.50µs | 3.58µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 32.69µs |  |  | 31.53µs | 32.69µs | 2 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 143.52µs |  |  | 142.88µs | 143.52µs | 2 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 849.47µs |  |  | 846.47µs | 849.47µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.795ms |  |  | 2.795ms | 2.823ms | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 206.82µs |  |  | 206.54µs | 206.82µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 3.740ms |  |  | 3.740ms | 3.771ms | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 499.69µs |  |  | 499.69µs | 512.97µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 712.20µs |  |  | 712.20µs | 720.05µs | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 7.971ms |  |  | 7.971ms | 8.101ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 930.54µs |  |  | 930.54µs | 932.14µs | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 23.994ms |  |  | 23.994ms | 24.178ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 3.696ms |  |  | 3.696ms | 3.745ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 2.744ms |  |  | 2.744ms | 2.789ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 3.148ms |  |  | 3.148ms | 3.314ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 3.313ms |  |  | 3.313ms | 3.330ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 21.313ms |  |  | 21.313ms | 21.926ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 22.057ms |  |  | 22.057ms | 22.714ms | 2 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.681ms |  |  | 1.681ms | 1.727ms | 2 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 3.247ms |  |  | 3.241ms | 3.247ms | 2 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 10.716ms |  |  | 10.716ms | 10.984ms | 2 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.826ms |  |  | 1.826ms | 1.855ms | 2 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 2.909ms |  |  | 2.909ms | 3.001ms | 2 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 8.562ms |  |  | 8.562ms | 9.276ms | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 311.03µs |  |  | 311.03µs | 319.32µs | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.614ms |  |  | 2.614ms | 2.714ms | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 309.600ms |  |  | 309.600ms | 309.627ms | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 12.489ms |  |  | 12.489ms | 12.912ms | 2 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 2.25µs |  |  | 2.25µs | 2.26µs | 2 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 9.21µs |  |  | 9.21µs | 9.28µs | 2 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 41.95µs |  |  | 41.95µs | 43.63µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 6.44µs |  |  | 6.44µs | 6.44µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 20.29µs |  |  | 20.29µs | 20.50µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 62.59µs |  |  | 62.59µs | 62.70µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 242.47µs |  |  | 242.47µs | 259.81µs | 2 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 7.306ms |  |  | 7.262ms | 7.306ms | 2 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 46.667ms |  |  | 46.667ms | 48.650ms | 2 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 467.446ms |  |  | 467.446ms | 483.455ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 680.69µs |  |  | 652.57µs | 680.69µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 978.98µs |  |  | 978.98µs | 1.034ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 4.364ms |  |  | 4.364ms | 4.751ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 641.90µs |  |  | 641.90µs | 647.79µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.577ms |  |  | 1.463ms | 1.577ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 12.820ms |  |  | 12.820ms | 15.233ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 627.04µs |  |  | 590.48µs | 627.04µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 1.119ms |  |  | 1.101ms | 1.119ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 7.583ms |  |  | 7.583ms | 7.637ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 349.58µs |  |  | 349.58µs | 352.69µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 559.49µs |  |  | 559.49µs | 567.96µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 3.059ms |  |  | 3.059ms | 3.072ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 41.45µs |  |  | 41.45µs | 43.63µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 52.35µs |  |  | 52.35µs | 53.82µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 292.54µs |  |  | 292.54µs | 296.66µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 814.55µs |  |  | 802.29µs | 814.55µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.241ms |  |  | 1.241ms | 1.382ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 7.998ms |  |  | 7.998ms | 9.496ms | 2 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 256.18µs |  |  | 256.18µs | 258.37µs | 2 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 2.182ms |  |  | 2.182ms | 2.210ms | 2 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 1.093ms |  |  | 1.093ms | 1.104ms | 2 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 314.04µs |  |  | 314.04µs | 318.69µs | 2 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.565ms |  |  | 2.565ms | 2.578ms | 2 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.304ms |  |  | 1.304ms | 1.311ms | 2 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 347.61µs |  |  | 347.15µs | 347.61µs | 2 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 25.942ms |  |  | 25.942ms | 26.172ms | 2 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 677.559ms |  |  | 677.559ms | 678.571ms | 2 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 236.81µs |  |  | 236.81µs | 244.62µs | 2 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.830ms |  |  | 1.830ms | 1.865ms | 2 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 942.99µs |  |  | 942.99µs | 967.66µs | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 207.10µs |  |  | 207.10µs | 207.28µs | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 938.00µs |  |  | 938.00µs | 952.15µs | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 232.96µs |  |  | 232.96µs | 239.93µs | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 1.009ms |  |  | 1.009ms | 1.011ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 3.598ms |  |  | 3.539ms | 3.598ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 3.588ms |  |  | 3.514ms | 3.588ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 3.535ms |  |  | 3.497ms | 3.535ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 3.754ms |  |  | 3.754ms | 3.891ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 2.248ms |  |  | 2.233ms | 2.248ms | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 3.283ms |  |  | 3.283ms | 3.367ms | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 3.255ms |  |  | 3.255ms | 3.347ms | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 256.98µs |  |  | 251.81µs | 256.98µs | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 148.78µs |  |  | 144.79µs | 148.78µs | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.711ms |  |  | 1.711ms | 1.753ms | 2 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 2.010ms |  |  | 2.007ms | 2.010ms | 2 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 2.098ms |  |  | 2.098ms | 2.108ms | 2 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 52.88µs |  |  | 52.88µs | 54.24µs | 2 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 53.80µs |  |  | 53.80µs | 55.20µs | 2 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 68.24µs |  |  | 68.24µs | 69.39µs | 2 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.510ms |  |  | 1.510ms | 1.511ms | 2 |

informational; points come from different runners of the same class, so read trends, not single deltas.
