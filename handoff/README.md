<p align="center"><img src=".claude-plugin/icon.png" width="112" alt="handoff"></p>

<h1 align="center">handoff</h1>

<p align="center"><b>86% less context after every clear. 252x smaller. No lost decisions.</b></p>

Before Claude Code's context fills up, the agent that did the work writes a handoff, the context is
cleared to it, and the agent takes off from it, in place of a generic summary.

## Benchmarks

Measured on 118 real clears of a nearly full 1M-token context:

| Median | Takeoff from a handoff | Claude Code's summary | Difference |
|---|---:|---:|---:|
| Conversation after the clear, tokens | 3,846 | 26,616 | **86% less** |
| How much smaller than before | 252x | 35x | |
| First request after the clear, tokens read | 48,818 | 81,663 | **40% less** |
| Next 20 requests, tokens read in total | 1,731,711 | 1,969,967 | **12% less** |

After a takeoff the agent asked the person a question in 0 of 8 clears. Method and limits:
https://github.com/salmanzafar949/claude-code-handoff/blob/main/BENCHMARKS.md

## Install

```
/plugin install handoff --marketplace salmanzafar949/claude-code-handoff
```

Full description, the setting and how it works:
https://github.com/salmanzafar949/claude-code-handoff
