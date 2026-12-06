## aui-perf nightly record

_3 points · 2026-12-04T14:03:38.872Z to 2026-12-06T13:43:05.300Z · latest runner: AMD EPYC 7763 64-Core Processor · Node v26.14.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 849.61µs |  |  | 845.78µs | 849.61µs | 3 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.265ms |  |  | 1.265ms | 1.291ms | 3 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 54.28µs |  |  | 53.71µs | 54.73µs | 3 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 630.08µs |  |  | 612.35µs | 630.08µs | 3 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 9.792ms |  |  | 9.504ms | 9.792ms | 3 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 270.95µs |  |  | 268.10µs | 271.54µs | 3 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 2.447ms |  |  | 2.410ms | 2.447ms | 3 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 9.657ms |  |  | 9.467ms | 9.657ms | 3 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 9.49µs |  |  | 9.48µs | 9.67µs | 3 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 85.53µs |  |  | 84.63µs | 85.93µs | 3 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 339.05µs |  |  | 336.11µs | 340.41µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 136.78µs |  |  | 136.78µs | 144.38µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 93.76µs |  |  | 93.50µs | 96.28µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 100.82µs |  |  | 98.03µs | 100.97µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 355.68µs |  |  | 351.83µs | 355.68µs | 3 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 72.97µs |  |  | 72.83µs | 73.34µs | 3 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 831.47µs |  |  | 801.81µs | 837.84µs | 3 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 10.79µs |  |  | 10.59µs | 10.79µs | 3 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 85.63µs |  |  | 85.63µs | 88.83µs | 3 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 745.36µs |  |  | 717.80µs | 745.36µs | 3 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 5.937ms |  |  | 5.824ms | 5.985ms | 3 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 23.556ms |  |  | 23.066ms | 23.560ms | 3 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 3.791ms |  |  | 3.782ms | 3.929ms | 3 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 104.977ms |  |  | 99.163ms | 109.862ms | 3 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 17.418ms |  |  | 16.841ms | 18.357ms | 3 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 307.55µs |  |  | 303.38µs | 312.79µs | 3 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.926ms |  |  | 2.887ms | 2.926ms | 3 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 11.568ms |  |  | 11.470ms | 11.736ms | 3 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 279.97µs |  |  | 268.42µs | 279.97µs | 3 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 2.240ms |  |  | 2.240ms | 2.522ms | 3 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 80.17µs |  |  | 80.17µs | 80.79µs | 3 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 819.38µs |  |  | 812.82µs | 826.91µs | 3 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 4.285ms |  |  | 4.278ms | 4.363ms | 3 |
| external-message-conversion › core: external message tool results › 100 matches | 93.53µs |  |  | 93.42µs | 95.41µs | 3 |
| external-message-conversion › core: external message tool results › 1000 matches | 944.08µs |  |  | 944.08µs | 951.88µs | 3 |
| external-message-conversion › core: external message tool results › 5000 matches | 4.973ms |  |  | 4.926ms | 5.054ms | 3 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 41.14µs |  |  | 41.02µs | 42.48µs | 3 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 406.51µs |  |  | 404.02µs | 417.70µs | 3 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 2.121ms |  |  | 2.114ms | 2.177ms | 3 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.27µs |  |  | 0.27µs | 0.27µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.46µs |  |  | 0.46µs | 0.47µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.47µs |  |  | 2.47µs | 2.48µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.65µs |  |  | 0.65µs | 0.66µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 3.41µs |  |  | 3.41µs | 3.58µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 31.37µs |  |  | 31.37µs | 32.69µs | 3 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 144.11µs |  |  | 142.88µs | 144.11µs | 3 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 836.21µs |  |  | 836.21µs | 849.47µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.796ms |  |  | 2.795ms | 2.823ms | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 206.95µs |  |  | 206.54µs | 206.95µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 3.780ms |  |  | 3.740ms | 3.780ms | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 509.18µs |  |  | 499.69µs | 512.97µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 724.45µs |  |  | 712.20µs | 724.45µs | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 7.927ms |  |  | 7.927ms | 8.101ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 933.78µs |  |  | 930.54µs | 933.78µs | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 24.011ms |  |  | 23.994ms | 24.178ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 3.700ms |  |  | 3.696ms | 3.745ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 2.797ms |  |  | 2.744ms | 2.797ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 3.239ms |  |  | 3.148ms | 3.314ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 3.303ms |  |  | 3.303ms | 3.330ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 21.537ms |  |  | 21.313ms | 21.926ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 22.401ms |  |  | 22.057ms | 22.714ms | 3 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.712ms |  |  | 1.681ms | 1.727ms | 3 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 3.224ms |  |  | 3.224ms | 3.247ms | 3 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 10.601ms |  |  | 10.601ms | 10.984ms | 3 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.840ms |  |  | 1.826ms | 1.855ms | 3 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 3.046ms |  |  | 2.909ms | 3.046ms | 3 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 9.096ms |  |  | 8.562ms | 9.276ms | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 328.03µs |  |  | 311.03µs | 328.03µs | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.781ms |  |  | 2.614ms | 2.781ms | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 302.037ms |  |  | 302.037ms | 309.627ms | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 13.107ms |  |  | 12.489ms | 13.107ms | 3 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 2.25µs |  |  | 2.25µs | 2.26µs | 3 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 9.51µs |  |  | 9.21µs | 9.51µs | 3 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 40.01µs |  |  | 40.01µs | 43.63µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 6.43µs |  |  | 6.43µs | 6.44µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 19.76µs |  |  | 19.76µs | 20.50µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 62.62µs |  |  | 62.59µs | 62.70µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 256.48µs |  |  | 242.47µs | 259.81µs | 3 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 7.600ms |  |  | 7.262ms | 7.600ms | 3 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 48.437ms |  |  | 46.667ms | 48.650ms | 3 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 489.302ms |  |  | 467.446ms | 489.302ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 673.06µs |  |  | 652.57µs | 680.69µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 1.086ms |  |  | 978.98µs | 1.086ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 4.491ms |  |  | 4.364ms | 4.751ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 744.84µs |  |  | 641.90µs | 744.84µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.509ms |  |  | 1.463ms | 1.577ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 16.732ms |  |  | 12.820ms | 16.732ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 661.54µs |  |  | 590.48µs | 661.54µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 1.201ms |  |  | 1.101ms | 1.201ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 9.405ms |  |  | 7.583ms | 9.405ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 360.02µs |  |  | 349.58µs | 360.02µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 656.74µs |  |  | 559.49µs | 656.74µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 4.101ms |  |  | 3.059ms | 4.101ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 44.13µs |  |  | 41.45µs | 44.13µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 54.64µs |  |  | 52.35µs | 54.64µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 297.86µs |  |  | 292.54µs | 297.86µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 849.93µs |  |  | 802.29µs | 849.93µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.250ms |  |  | 1.241ms | 1.382ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 10.342ms |  |  | 7.998ms | 10.342ms | 3 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 259.66µs |  |  | 256.18µs | 259.66µs | 3 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 2.213ms |  |  | 2.182ms | 2.213ms | 3 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 1.112ms |  |  | 1.093ms | 1.112ms | 3 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 318.12µs |  |  | 314.04µs | 318.69µs | 3 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.571ms |  |  | 2.565ms | 2.578ms | 3 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.310ms |  |  | 1.304ms | 1.311ms | 3 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 347.65µs |  |  | 347.15µs | 347.65µs | 3 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 26.330ms |  |  | 25.942ms | 26.330ms | 3 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 680.811ms |  |  | 677.559ms | 680.811ms | 3 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 243.80µs |  |  | 236.81µs | 244.62µs | 3 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.850ms |  |  | 1.830ms | 1.865ms | 3 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 956.27µs |  |  | 942.99µs | 967.66µs | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 209.25µs |  |  | 207.10µs | 209.25µs | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 951.66µs |  |  | 938.00µs | 952.15µs | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 237.93µs |  |  | 232.96µs | 239.93µs | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 1.017ms |  |  | 1.009ms | 1.017ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 3.546ms |  |  | 3.539ms | 3.598ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 3.545ms |  |  | 3.514ms | 3.588ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 3.513ms |  |  | 3.497ms | 3.535ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 3.760ms |  |  | 3.754ms | 3.891ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 2.203ms |  |  | 2.203ms | 2.248ms | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 3.245ms |  |  | 3.245ms | 3.367ms | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 3.216ms |  |  | 3.216ms | 3.347ms | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 262.54µs |  |  | 251.81µs | 262.54µs | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 146.61µs |  |  | 144.79µs | 148.78µs | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.744ms |  |  | 1.711ms | 1.753ms | 3 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.933ms |  |  | 1.933ms | 2.010ms | 3 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 2.068ms |  |  | 2.068ms | 2.108ms | 3 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 53.10µs |  |  | 52.88µs | 54.24µs | 3 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 54.93µs |  |  | 53.80µs | 55.20µs | 3 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 69.22µs |  |  | 68.24µs | 69.39µs | 3 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.528ms |  |  | 1.510ms | 1.528ms | 3 |

informational; points come from different runners of the same class, so read trends, not single deltas.
