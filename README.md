## aui-perf nightly record

_4 points · 2026-12-04T14:03:38.872Z to 2026-12-07T15:36:20.503Z · latest runner: AMD EPYC 9V74 80-Core Processor · Node v26.14.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 703.17µs |  |  | 703.17µs | 849.61µs | 4 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.063ms |  |  | 1.063ms | 1.291ms | 4 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 44.64µs |  |  | 44.64µs | 54.73µs | 4 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 497.77µs |  |  | 497.77µs | 630.08µs | 4 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 7.856ms |  |  | 7.856ms | 9.792ms | 4 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 210.89µs |  |  | 210.89µs | 271.54µs | 4 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.969ms |  |  | 1.969ms | 2.447ms | 4 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 7.701ms |  |  | 7.701ms | 9.657ms | 4 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 8.32µs |  |  | 8.32µs | 9.67µs | 4 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 68.63µs |  |  | 68.63µs | 85.93µs | 4 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 271.63µs |  |  | 271.63µs | 340.41µs | 4 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 91.85µs |  |  | 91.85µs | 144.38µs | 4 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 51.52µs |  |  | 51.52µs | 96.28µs | 4 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 52.96µs |  |  | 52.96µs | 100.97µs | 4 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 258.53µs |  |  | 258.53µs | 355.68µs | 4 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 58.85µs |  |  | 58.85µs | 73.34µs | 4 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 517.80µs |  |  | 517.80µs | 837.84µs | 4 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 8.22µs |  |  | 8.22µs | 10.79µs | 4 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 68.29µs |  |  | 68.29µs | 88.83µs | 4 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 591.82µs |  |  | 591.82µs | 745.36µs | 4 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 4.986ms |  |  | 4.986ms | 5.985ms | 4 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 19.923ms |  |  | 19.923ms | 23.560ms | 4 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 2.950ms |  |  | 2.950ms | 3.929ms | 4 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 91.672ms |  |  | 91.672ms | 109.862ms | 4 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 14.113ms |  |  | 14.113ms | 18.357ms | 4 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 252.78µs |  |  | 252.78µs | 312.79µs | 4 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.460ms |  |  | 2.460ms | 2.926ms | 4 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 9.918ms |  |  | 9.918ms | 11.736ms | 4 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 224.91µs |  |  | 224.91µs | 279.97µs | 4 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.850ms |  |  | 1.850ms | 2.522ms | 4 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 55.98µs |  |  | 55.98µs | 80.79µs | 4 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 573.60µs |  |  | 573.60µs | 826.91µs | 4 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 3.027ms |  |  | 3.027ms | 4.363ms | 4 |
| external-message-conversion › core: external message tool results › 100 matches | 69.94µs |  |  | 69.94µs | 95.41µs | 4 |
| external-message-conversion › core: external message tool results › 1000 matches | 721.07µs |  |  | 721.07µs | 951.88µs | 4 |
| external-message-conversion › core: external message tool results › 5000 matches | 3.748ms |  |  | 3.748ms | 5.054ms | 4 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 31.38µs |  |  | 31.38µs | 42.48µs | 4 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 304.46µs |  |  | 304.46µs | 417.70µs | 4 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.618ms |  |  | 1.618ms | 2.177ms | 4 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.22µs |  |  | 0.22µs | 0.27µs | 4 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.37µs |  |  | 0.37µs | 0.47µs | 4 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.18µs |  |  | 2.18µs | 2.48µs | 4 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.50µs |  |  | 0.50µs | 0.66µs | 4 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.62µs |  |  | 2.62µs | 3.58µs | 4 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 23.70µs |  |  | 23.70µs | 32.69µs | 4 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 115.01µs |  |  | 115.01µs | 144.11µs | 4 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 678.09µs |  |  | 678.09µs | 849.47µs | 4 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.142ms |  |  | 2.142ms | 2.823ms | 4 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 161.12µs |  |  | 161.12µs | 206.95µs | 4 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.799ms |  |  | 2.799ms | 3.780ms | 4 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 391.36µs |  |  | 391.36µs | 512.97µs | 4 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 500.07µs |  |  | 500.07µs | 724.45µs | 4 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 6.129ms |  |  | 6.129ms | 8.101ms | 4 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 765.97µs |  |  | 765.97µs | 933.78µs | 4 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 15.973ms |  |  | 15.973ms | 24.178ms | 4 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.765ms |  |  | 2.765ms | 3.745ms | 4 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.943ms |  |  | 1.943ms | 2.797ms | 4 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.436ms |  |  | 2.436ms | 3.314ms | 4 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.522ms |  |  | 2.522ms | 3.330ms | 4 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 17.270ms |  |  | 17.270ms | 21.926ms | 4 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 18.052ms |  |  | 18.052ms | 22.714ms | 4 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.113ms |  |  | 1.113ms | 1.727ms | 4 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 2.257ms |  |  | 2.257ms | 3.247ms | 4 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 7.851ms |  |  | 7.851ms | 10.984ms | 4 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.535ms |  |  | 1.535ms | 1.855ms | 4 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 2.183ms |  |  | 2.183ms | 3.046ms | 4 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 6.782ms |  |  | 6.782ms | 9.276ms | 4 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 255.90µs |  |  | 255.90µs | 328.03µs | 4 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.245ms |  |  | 2.245ms | 2.781ms | 4 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 227.761ms |  |  | 227.761ms | 309.627ms | 4 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 10.870ms |  |  | 10.870ms | 13.107ms | 4 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.94µs |  |  | 1.94µs | 2.26µs | 4 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 9.93µs |  |  | 9.21µs | 9.93µs | 4 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 40.45µs |  |  | 40.01µs | 43.63µs | 4 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 7.09µs |  |  | 6.43µs | 7.09µs | 4 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 20.81µs |  |  | 19.76µs | 20.81µs | 4 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 73.15µs |  |  | 62.59µs | 73.15µs | 4 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 241.81µs |  |  | 241.81µs | 259.81µs | 4 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 5.270ms |  |  | 5.270ms | 7.600ms | 4 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 33.281ms |  |  | 33.281ms | 48.650ms | 4 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 431.275ms |  |  | 431.275ms | 489.302ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 451.05µs |  |  | 451.05µs | 680.69µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 727.65µs |  |  | 727.65µs | 1.086ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.334ms |  |  | 3.334ms | 4.751ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 451.83µs |  |  | 451.83µs | 744.84µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.233ms |  |  | 1.233ms | 1.577ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 10.087ms |  |  | 10.087ms | 16.732ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 474.04µs |  |  | 474.04µs | 661.54µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 897.85µs |  |  | 897.85µs | 1.201ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 6.006ms |  |  | 6.006ms | 9.405ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 250.90µs |  |  | 250.90µs | 360.02µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 417.19µs |  |  | 417.19µs | 656.74µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.959ms |  |  | 2.959ms | 4.101ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 22.60µs |  |  | 22.60µs | 44.13µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 34.08µs |  |  | 34.08µs | 54.64µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 222.79µs |  |  | 222.79µs | 297.86µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 614.15µs |  |  | 614.15µs | 849.93µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.019ms |  |  | 1.019ms | 1.382ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 7.213ms |  |  | 7.213ms | 10.342ms | 4 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 194.44µs |  |  | 194.44µs | 259.66µs | 4 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.731ms |  |  | 1.731ms | 2.213ms | 4 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 867.49µs |  |  | 867.49µs | 1.112ms | 4 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 243.20µs |  |  | 243.20µs | 318.69µs | 4 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.150ms |  |  | 2.150ms | 2.578ms | 4 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.081ms |  |  | 1.081ms | 1.311ms | 4 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 270.48µs |  |  | 270.48µs | 347.65µs | 4 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 20.904ms |  |  | 20.904ms | 26.330ms | 4 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 487.951ms |  |  | 487.951ms | 680.811ms | 4 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 191.49µs |  |  | 191.49µs | 244.62µs | 4 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.549ms |  |  | 1.549ms | 1.865ms | 4 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 791.41µs |  |  | 791.41µs | 967.66µs | 4 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 163.51µs |  |  | 163.51µs | 209.25µs | 4 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 748.19µs |  |  | 748.19µs | 952.15µs | 4 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 181.44µs |  |  | 181.44µs | 239.93µs | 4 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 791.08µs |  |  | 791.08µs | 1.017ms | 4 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.831ms |  |  | 2.831ms | 3.598ms | 4 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.800ms |  |  | 2.800ms | 3.588ms | 4 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.720ms |  |  | 2.720ms | 3.535ms | 4 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.738ms |  |  | 2.738ms | 3.891ms | 4 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.745ms |  |  | 1.745ms | 2.248ms | 4 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.583ms |  |  | 2.583ms | 3.367ms | 4 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.601ms |  |  | 2.601ms | 3.347ms | 4 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 200.35µs |  |  | 200.35µs | 262.54µs | 4 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 108.06µs |  |  | 108.06µs | 148.78µs | 4 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.365ms |  |  | 1.365ms | 1.753ms | 4 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.531ms |  |  | 1.531ms | 2.010ms | 4 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.585ms |  |  | 1.585ms | 2.108ms | 4 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 41.17µs |  |  | 41.17µs | 54.24µs | 4 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 42.54µs |  |  | 42.54µs | 55.20µs | 4 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 55.69µs |  |  | 55.69µs | 69.39µs | 4 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.198ms |  |  | 1.198ms | 1.528ms | 4 |

informational; points come from different runners of the same class, so read trends, not single deltas.
