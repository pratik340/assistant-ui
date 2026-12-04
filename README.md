## aui-perf nightly record

_1 points · 2026-12-04T14:03:38.872Z to 2026-12-04T14:03:38.872Z · latest runner: AMD EPYC 7763 64-Core Processor · Node v26.14.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 845.78µs |  |  | 845.78µs | 845.78µs | 1 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.291ms |  |  | 1.291ms | 1.291ms | 1 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 54.73µs |  |  | 54.73µs | 54.73µs | 1 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 617.18µs |  |  | 617.18µs | 617.18µs | 1 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 9.536ms |  |  | 9.536ms | 9.536ms | 1 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 271.54µs |  |  | 271.54µs | 271.54µs | 1 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 2.410ms |  |  | 2.410ms | 2.410ms | 1 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 9.467ms |  |  | 9.467ms | 9.467ms | 1 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 9.67µs |  |  | 9.67µs | 9.67µs | 1 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 85.93µs |  |  | 85.93µs | 85.93µs | 1 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 340.41µs |  |  | 340.41µs | 340.41µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 144.38µs |  |  | 144.38µs | 144.38µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 96.28µs |  |  | 96.28µs | 96.28µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 100.97µs |  |  | 100.97µs | 100.97µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 351.83µs |  |  | 351.83µs | 351.83µs | 1 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 73.34µs |  |  | 73.34µs | 73.34µs | 1 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 837.84µs |  |  | 837.84µs | 837.84µs | 1 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 10.74µs |  |  | 10.74µs | 10.74µs | 1 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 88.83µs |  |  | 88.83µs | 88.83µs | 1 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 744.95µs |  |  | 744.95µs | 744.95µs | 1 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 5.985ms |  |  | 5.985ms | 5.985ms | 1 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 23.560ms |  |  | 23.560ms | 23.560ms | 1 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 3.929ms |  |  | 3.929ms | 3.929ms | 1 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 109.862ms |  |  | 109.862ms | 109.862ms | 1 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 18.357ms |  |  | 18.357ms | 18.357ms | 1 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 312.79µs |  |  | 312.79µs | 312.79µs | 1 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.913ms |  |  | 2.913ms | 2.913ms | 1 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 11.736ms |  |  | 11.736ms | 11.736ms | 1 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 268.42µs |  |  | 268.42µs | 268.42µs | 1 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 2.522ms |  |  | 2.522ms | 2.522ms | 1 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 80.79µs |  |  | 80.79µs | 80.79µs | 1 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 826.91µs |  |  | 826.91µs | 826.91µs | 1 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 4.363ms |  |  | 4.363ms | 4.363ms | 1 |
| external-message-conversion › core: external message tool results › 100 matches | 95.41µs |  |  | 95.41µs | 95.41µs | 1 |
| external-message-conversion › core: external message tool results › 1000 matches | 951.88µs |  |  | 951.88µs | 951.88µs | 1 |
| external-message-conversion › core: external message tool results › 5000 matches | 5.054ms |  |  | 5.054ms | 5.054ms | 1 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 42.48µs |  |  | 42.48µs | 42.48µs | 1 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 417.70µs |  |  | 417.70µs | 417.70µs | 1 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 2.177ms |  |  | 2.177ms | 2.177ms | 1 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.27µs |  |  | 0.27µs | 0.27µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.47µs |  |  | 0.47µs | 0.47µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.48µs |  |  | 2.48µs | 2.48µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.66µs |  |  | 0.66µs | 0.66µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 3.58µs |  |  | 3.58µs | 3.58µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 31.53µs |  |  | 31.53µs | 31.53µs | 1 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 142.88µs |  |  | 142.88µs | 142.88µs | 1 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 846.47µs |  |  | 846.47µs | 846.47µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.823ms |  |  | 2.823ms | 2.823ms | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 206.54µs |  |  | 206.54µs | 206.54µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 3.771ms |  |  | 3.771ms | 3.771ms | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 512.97µs |  |  | 512.97µs | 512.97µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 720.05µs |  |  | 720.05µs | 720.05µs | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 8.101ms |  |  | 8.101ms | 8.101ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 932.14µs |  |  | 932.14µs | 932.14µs | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 24.178ms |  |  | 24.178ms | 24.178ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 3.745ms |  |  | 3.745ms | 3.745ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 2.789ms |  |  | 2.789ms | 2.789ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 3.314ms |  |  | 3.314ms | 3.314ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 3.330ms |  |  | 3.330ms | 3.330ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 21.926ms |  |  | 21.926ms | 21.926ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 22.714ms |  |  | 22.714ms | 22.714ms | 1 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.727ms |  |  | 1.727ms | 1.727ms | 1 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 3.241ms |  |  | 3.241ms | 3.241ms | 1 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 10.984ms |  |  | 10.984ms | 10.984ms | 1 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.855ms |  |  | 1.855ms | 1.855ms | 1 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 3.001ms |  |  | 3.001ms | 3.001ms | 1 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 9.276ms |  |  | 9.276ms | 9.276ms | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 319.32µs |  |  | 319.32µs | 319.32µs | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.714ms |  |  | 2.714ms | 2.714ms | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 309.627ms |  |  | 309.627ms | 309.627ms | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 12.912ms |  |  | 12.912ms | 12.912ms | 1 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 2.26µs |  |  | 2.26µs | 2.26µs | 1 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 9.28µs |  |  | 9.28µs | 9.28µs | 1 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 43.63µs |  |  | 43.63µs | 43.63µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 6.44µs |  |  | 6.44µs | 6.44µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 20.50µs |  |  | 20.50µs | 20.50µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 62.70µs |  |  | 62.70µs | 62.70µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 259.81µs |  |  | 259.81µs | 259.81µs | 1 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 7.262ms |  |  | 7.262ms | 7.262ms | 1 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 48.650ms |  |  | 48.650ms | 48.650ms | 1 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 483.455ms |  |  | 483.455ms | 483.455ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 652.57µs |  |  | 652.57µs | 652.57µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 1.034ms |  |  | 1.034ms | 1.034ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 4.751ms |  |  | 4.751ms | 4.751ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 647.79µs |  |  | 647.79µs | 647.79µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.463ms |  |  | 1.463ms | 1.463ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 15.233ms |  |  | 15.233ms | 15.233ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 590.48µs |  |  | 590.48µs | 590.48µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 1.101ms |  |  | 1.101ms | 1.101ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 7.637ms |  |  | 7.637ms | 7.637ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 352.69µs |  |  | 352.69µs | 352.69µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 567.96µs |  |  | 567.96µs | 567.96µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 3.072ms |  |  | 3.072ms | 3.072ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 43.63µs |  |  | 43.63µs | 43.63µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 53.82µs |  |  | 53.82µs | 53.82µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 296.66µs |  |  | 296.66µs | 296.66µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 802.29µs |  |  | 802.29µs | 802.29µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.382ms |  |  | 1.382ms | 1.382ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 9.496ms |  |  | 9.496ms | 9.496ms | 1 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 258.37µs |  |  | 258.37µs | 258.37µs | 1 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 2.210ms |  |  | 2.210ms | 2.210ms | 1 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 1.104ms |  |  | 1.104ms | 1.104ms | 1 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 318.69µs |  |  | 318.69µs | 318.69µs | 1 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.578ms |  |  | 2.578ms | 2.578ms | 1 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.311ms |  |  | 1.311ms | 1.311ms | 1 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 347.15µs |  |  | 347.15µs | 347.15µs | 1 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 26.172ms |  |  | 26.172ms | 26.172ms | 1 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 678.571ms |  |  | 678.571ms | 678.571ms | 1 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 244.62µs |  |  | 244.62µs | 244.62µs | 1 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.865ms |  |  | 1.865ms | 1.865ms | 1 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 967.66µs |  |  | 967.66µs | 967.66µs | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 207.28µs |  |  | 207.28µs | 207.28µs | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 952.15µs |  |  | 952.15µs | 952.15µs | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 239.93µs |  |  | 239.93µs | 239.93µs | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 1.011ms |  |  | 1.011ms | 1.011ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 3.539ms |  |  | 3.539ms | 3.539ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 3.514ms |  |  | 3.514ms | 3.514ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 3.497ms |  |  | 3.497ms | 3.497ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 3.891ms |  |  | 3.891ms | 3.891ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 2.233ms |  |  | 2.233ms | 2.233ms | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 3.367ms |  |  | 3.367ms | 3.367ms | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 3.347ms |  |  | 3.347ms | 3.347ms | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 251.81µs |  |  | 251.81µs | 251.81µs | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 144.79µs |  |  | 144.79µs | 144.79µs | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.753ms |  |  | 1.753ms | 1.753ms | 1 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 2.007ms |  |  | 2.007ms | 2.007ms | 1 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 2.108ms |  |  | 2.108ms | 2.108ms | 1 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 54.24µs |  |  | 54.24µs | 54.24µs | 1 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 55.20µs |  |  | 55.20µs | 55.20µs | 1 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 69.39µs |  |  | 69.39µs | 69.39µs | 1 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.511ms |  |  | 1.511ms | 1.511ms | 1 |

informational; points come from different runners of the same class, so read trends, not single deltas.
