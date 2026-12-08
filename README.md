## aui-perf nightly record

_5 points · 2026-12-04T14:03:38.872Z to 2026-12-08T15:41:14.726Z · latest runner: AMD EPYC 9V74 80-Core Processor · Node v26.14.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 706.03µs |  |  | 703.17µs | 849.61µs | 5 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.053ms |  |  | 1.053ms | 1.291ms | 5 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 44.11µs |  |  | 44.11µs | 54.73µs | 5 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 505.42µs |  |  | 497.77µs | 630.08µs | 5 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 7.998ms |  |  | 7.856ms | 9.792ms | 5 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 212.39µs |  |  | 210.89µs | 271.54µs | 5 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.998ms |  |  | 1.969ms | 2.447ms | 5 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 7.843ms |  |  | 7.701ms | 9.657ms | 5 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 8.30µs |  |  | 8.30µs | 9.67µs | 5 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 69.23µs |  |  | 68.63µs | 85.93µs | 5 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 275.07µs |  |  | 271.63µs | 340.41µs | 5 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 88.38µs |  |  | 88.38µs | 144.38µs | 5 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 50.62µs |  |  | 50.62µs | 96.28µs | 5 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 53.39µs |  |  | 52.96µs | 100.97µs | 5 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 255.74µs |  |  | 255.74µs | 355.68µs | 5 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 59.04µs |  |  | 58.85µs | 73.34µs | 5 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 515.72µs |  |  | 515.72µs | 837.84µs | 5 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 8.12µs |  |  | 8.12µs | 10.79µs | 5 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 66.66µs |  |  | 66.66µs | 88.83µs | 5 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 585.54µs |  |  | 585.54µs | 745.36µs | 5 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 5.116ms |  |  | 4.986ms | 5.985ms | 5 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 19.885ms |  |  | 19.885ms | 23.560ms | 5 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 2.932ms |  |  | 2.932ms | 3.929ms | 5 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 93.573ms |  |  | 91.672ms | 109.862ms | 5 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 14.578ms |  |  | 14.113ms | 18.357ms | 5 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 252.17µs |  |  | 252.17µs | 312.79µs | 5 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.466ms |  |  | 2.460ms | 2.926ms | 5 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 9.755ms |  |  | 9.755ms | 11.736ms | 5 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 220.33µs |  |  | 220.33µs | 279.97µs | 5 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 2.015ms |  |  | 1.850ms | 2.522ms | 5 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 56.55µs |  |  | 55.98µs | 80.79µs | 5 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 571.46µs |  |  | 571.46µs | 826.91µs | 5 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 3.063ms |  |  | 3.027ms | 4.363ms | 5 |
| external-message-conversion › core: external message tool results › 100 matches | 70.14µs |  |  | 69.94µs | 95.41µs | 5 |
| external-message-conversion › core: external message tool results › 1000 matches | 712.17µs |  |  | 712.17µs | 951.88µs | 5 |
| external-message-conversion › core: external message tool results › 5000 matches | 3.884ms |  |  | 3.748ms | 5.054ms | 5 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 31.65µs |  |  | 31.38µs | 42.48µs | 5 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 306.19µs |  |  | 304.46µs | 417.70µs | 5 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.608ms |  |  | 1.608ms | 2.177ms | 5 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.22µs |  |  | 0.22µs | 0.27µs | 5 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.37µs |  |  | 0.37µs | 0.47µs | 5 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.17µs |  |  | 2.17µs | 2.48µs | 5 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.50µs |  |  | 0.50µs | 0.66µs | 5 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.55µs |  |  | 2.55µs | 3.58µs | 5 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 23.28µs |  |  | 23.28µs | 32.69µs | 5 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 113.75µs |  |  | 113.75µs | 144.11µs | 5 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 631.79µs |  |  | 631.79µs | 849.47µs | 5 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.139ms |  |  | 2.139ms | 2.823ms | 5 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 161.02µs |  |  | 161.02µs | 206.95µs | 5 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.791ms |  |  | 2.791ms | 3.780ms | 5 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 361.24µs |  |  | 361.24µs | 512.97µs | 5 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 511.93µs |  |  | 500.07µs | 724.45µs | 5 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 6.117ms |  |  | 6.117ms | 8.101ms | 5 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 759.71µs |  |  | 759.71µs | 933.78µs | 5 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 16.185ms |  |  | 15.973ms | 24.178ms | 5 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.775ms |  |  | 2.765ms | 3.745ms | 5 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.981ms |  |  | 1.943ms | 2.797ms | 5 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.509ms |  |  | 2.436ms | 3.314ms | 5 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.630ms |  |  | 2.522ms | 3.330ms | 5 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 17.799ms |  |  | 17.270ms | 21.926ms | 5 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 18.790ms |  |  | 18.052ms | 22.714ms | 5 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.145ms |  |  | 1.113ms | 1.727ms | 5 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 2.439ms |  |  | 2.257ms | 3.247ms | 5 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 9.026ms |  |  | 7.851ms | 10.984ms | 5 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.401ms |  |  | 1.401ms | 1.855ms | 5 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 2.310ms |  |  | 2.183ms | 3.046ms | 5 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 7.334ms |  |  | 6.782ms | 9.276ms | 5 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 263.35µs |  |  | 255.90µs | 328.03µs | 5 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.320ms |  |  | 2.245ms | 2.781ms | 5 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 228.728ms |  |  | 227.761ms | 309.627ms | 5 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 11.185ms |  |  | 10.870ms | 13.107ms | 5 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.91µs |  |  | 1.91µs | 2.26µs | 5 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 9.58µs |  |  | 9.21µs | 9.93µs | 5 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 38.92µs |  |  | 38.92µs | 43.63µs | 5 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 7.35µs |  |  | 6.43µs | 7.35µs | 5 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 21.54µs |  |  | 19.76µs | 21.54µs | 5 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 72.50µs |  |  | 62.59µs | 73.15µs | 5 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 239.60µs |  |  | 239.60µs | 259.81µs | 5 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.953ms |  |  | 4.953ms | 7.600ms | 5 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 34.361ms |  |  | 33.281ms | 48.650ms | 5 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 413.856ms |  |  | 413.856ms | 489.302ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 546.59µs |  |  | 451.05µs | 680.69µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 799.22µs |  |  | 727.65µs | 1.086ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.249ms |  |  | 3.249ms | 4.751ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 486.17µs |  |  | 451.83µs | 744.84µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.291ms |  |  | 1.233ms | 1.577ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 14.774ms |  |  | 10.087ms | 16.732ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 493.83µs |  |  | 474.04µs | 661.54µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 997.77µs |  |  | 897.85µs | 1.201ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 7.627ms |  |  | 6.006ms | 9.405ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 258.60µs |  |  | 250.90µs | 360.02µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 473.36µs |  |  | 417.19µs | 656.74µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 3.094ms |  |  | 2.959ms | 4.101ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 21.51µs |  |  | 21.51µs | 44.13µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 35.23µs |  |  | 34.08µs | 54.64µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 225.79µs |  |  | 222.79µs | 297.86µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 546.46µs |  |  | 546.46µs | 849.93µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 954.93µs |  |  | 954.93µs | 1.382ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 10.572ms |  |  | 7.213ms | 10.572ms | 5 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 201.94µs |  |  | 194.44µs | 259.66µs | 5 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.765ms |  |  | 1.731ms | 2.213ms | 5 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 896.47µs |  |  | 867.49µs | 1.112ms | 5 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 249.63µs |  |  | 243.20µs | 318.69µs | 5 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.189ms |  |  | 2.150ms | 2.578ms | 5 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.097ms |  |  | 1.081ms | 1.311ms | 5 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 267.15µs |  |  | 267.15µs | 347.65µs | 5 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 21.266ms |  |  | 20.904ms | 26.330ms | 5 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 488.898ms |  |  | 487.951ms | 680.811ms | 5 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 194.62µs |  |  | 191.49µs | 244.62µs | 5 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.572ms |  |  | 1.549ms | 1.865ms | 5 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 812.66µs |  |  | 791.41µs | 967.66µs | 5 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 167.90µs |  |  | 163.51µs | 209.25µs | 5 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 754.76µs |  |  | 748.19µs | 952.15µs | 5 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 184.15µs |  |  | 181.44µs | 239.93µs | 5 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 826.46µs |  |  | 791.08µs | 1.017ms | 5 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.861ms |  |  | 2.831ms | 3.598ms | 5 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.813ms |  |  | 2.800ms | 3.588ms | 5 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.752ms |  |  | 2.720ms | 3.535ms | 5 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.722ms |  |  | 2.722ms | 3.891ms | 5 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.726ms |  |  | 1.726ms | 2.248ms | 5 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.523ms |  |  | 2.523ms | 3.367ms | 5 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.530ms |  |  | 2.530ms | 3.347ms | 5 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 202.05µs |  |  | 200.35µs | 262.54µs | 5 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 109.49µs |  |  | 108.06µs | 148.78µs | 5 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.332ms |  |  | 1.332ms | 1.753ms | 5 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.431ms |  |  | 1.431ms | 2.010ms | 5 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.502ms |  |  | 1.502ms | 2.108ms | 5 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 38.44µs |  |  | 38.44µs | 54.24µs | 5 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 40.73µs |  |  | 40.73µs | 55.20µs | 5 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 54.63µs |  |  | 54.63µs | 69.39µs | 5 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.129ms |  |  | 1.129ms | 1.528ms | 5 |

informational; points come from different runners of the same class, so read trends, not single deltas.
