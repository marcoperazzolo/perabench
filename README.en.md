# PeraBench

[Italiano](README.md)

Which AI model is worth it if you write to it in Italian, online and at home on a Tesla P100? 181 tests on everyday things: dictated messages, long projects, code, trips on the tightest budget, jokes to get. Same questions for every model, marked by a program. The questions are in Italian; ten of them have an English twin.

**[Open the results site](https://marcoperazzolo.github.io/perabench/?lang=en)**

## Results

11 models tested. Questions version 1.2, updated on 29 December 2026. Score from 0 to 100 on the 50 tests that every model has taken.

<a href="https://marcoperazzolo.github.io/perabench/?lang=en"><picture><source media="(prefers-color-scheme: dark)" srcset="grafici/costo-en-scuro.svg"><img alt="Quality and cost of each model, with the Pareto line" src="grafici/costo-en-chiaro.svg" width="860"></picture></a>

<a href="https://marcoperazzolo.github.io/perabench/?lang=en"><picture><source media="(prefers-color-scheme: dark)" srcset="grafici/classifica-en-scuro.svg"><img alt="Model ranking with the margin of error" src="grafici/classifica-en-chiaro.svg" width="860"></picture></a>

| # | Model | Score | ± | Cost per test | Time per test | Open weights |
|--:|---|--:|--:|--:|--:|:-:|
| 1 | Qwen4 35B A3B | **97.2** | 3.4 | 0.062¢ | 12 s | yes |
| 2 | Inkling 2 Mini | **96.2** | 3.6 | 0.13¢ | 20 s | yes |
| 3 | Gemma 4 31B | **83.7** | 7.5 | 0.043¢ | 4 s | yes |
| 4 | GPT-6 Luna | **83.7** | 7.6 | – | 23 s | no |
| 5 | Gemma 4 26B A4B | **71.4** | 9.0 | 0.02¢ | 5 s | yes |
| · | Mistral 5 Nano | **98.2** | 3.7 | 0.04¢ | 8 s | yes |
| · | gpt-oss-20b | **78.0** | 8.4 | 0.019¢ | 15 s | yes |
| · | Nemotron 3.5 Lightning | **66.7** | 12.5 | 0.11¢ | 15 s | yes |
| · | Flint 1.1 | **64.8** | 18.7 | free | 266 s | yes |
| · | GLM 4.7 Flash | **61.5** | 10.9 | 0.23¢ | 55 s | yes |
| · | LFM2.5-24B-A2B | **43.9** | 11.5 | 0.37¢ | 20 s | yes |

± is the 90% margin of error. A dot marks a model that hasn't finished its round: its score can't be compared with the others. A dash in the cost column marks a model tested through a subscription. At home the cost is electricity.

### The finalists, on 181 tests

| # | Model | Score | ± | Cost per test | Time per test | Open weights |
|--:|---|--:|--:|--:|--:|:-:|
| 1 | GPT-6 Luna | **85.6** | 3.3 | – | 20 s | no |

<details><summary>Score by category</summary>

| Model | Understanding | Planning | Coding | Searching | Shopping | Travel | Tools | Long projects | Assistant | Writing | General knowledge | Solutions | Reliability | Jokes and language | People | Hard facts | In English |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Qwen4 35B A3B | 96 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 73 | 100 | 100 | 97 | 90 | – | – | – | – |
| Inkling 2 Mini | 100 | 100 | 100 | 100 | 100 | 92 | 80 | 100 | 96 | 100 | 100 | 88 | 87 | – | – | – | – |
| Gemma 4 31B | 97 | 87 | 88 | 100 | 50 | 56 | 75 | 100 | 94 | 98 | 99 | 62 | 78 | – | – | – | – |
| GPT-6 Luna | 88 | 89 | 90 | 92 | 52 | 41 | 100 | 100 | 75 | 99 | 100 | 66 | 90 | – | – | – | – |
| Gemma 4 26B A4B | 88 | 66 | 100 | 50 | 50 | 22 | 60 | 92 | 73 | 100 | 100 | 40 | 68 | – | – | – | – |
| Mistral 5 Nano | 100 | 93 | 100 | 100 | – | – | – | – | – | – | – | – | – | – | – | – | – |
| gpt-oss-20b | 79 | 79 | 100 | – | – | – | – | 77 | 63 | 90 | 97 | 48 | 50 | – | – | – | – |
| Nemotron 3.5 Lightning | 81 | 53 | 50 | 93 | 52 | – | 37 | 77 | 92 | 100 | 99 | 25 | 100 | – | – | – | – |
| Flint 1.1 | 64 | 64 | 50 | 94 | – | – | – | – | – | – | – | – | – | – | – | – | – |
| GLM 4.7 Flash | 82 | 72 | 44 | 91 | 26 | 0 | 52 | 68 | 91 | 100 | – | – | – | – | – | – | – |
| LFM2.5-24B-A2B | 57 | 22 | 34 | 100 | 13 | 0 | 36 | 65 | 57 | 96 | 92 | 0 | – | – | – | – | – |

</details>

<details><summary>Which settings</summary>

| Model | Where | Settings |
|---|---|---|
| Qwen4 35B A3B | online | 8-bit in 34 tests, 4-bit in 13, 16-bit in 5, default temperature and reasoning, always reasons, 1,604 tokens on average |
| Inkling 2 Mini | online | 4-bit in 52 tests, default temperature and reasoning, reasons in 46 tests out of 52, 2,902 tokens on average |
| Gemma 4 31B | online | 4-bit in 32 tests, bits not stated in 20, default temperature and reasoning, does not reason |
| GPT-6 Luna | through a program | Medium reasoning |
| Gemma 4 26B A4B | online | Bits not stated in 26 tests, 4-bit in 20, 8-bit in 2, 16-bit in 2, default temperature and reasoning, does not reason |
| Mistral 5 Nano | online | Bits not stated in 12 tests, default temperature and reasoning, always reasons, 1,946 tokens on average |
| gpt-oss-20b | online | 4-bit in 30 tests, bits not stated in 5, 16-bit in 1, default temperature and reasoning, always reasons, 1,376 tokens on average |
| Nemotron 3.5 Lightning | online | 16-bit in 29 tests, bits not stated in 12, 4-bit in 1, default temperature and reasoning, always reasons, 5,265 tokens on average |
| Flint 1.1 | online | 16-bit in 17 tests, default temperature and reasoning, does not reason |
| GLM 4.7 Flash | online | Bits not stated in 32 tests, default temperature and reasoning, always reasons, 2,928 tokens on average |
| LFM2.5-24B-A2B | online | Bits not stated in 40 tests, default temperature and reasoning, always reasons, 4,598 tokens on average |

</details>

## Hard jobs

14 whole jobs, each in a folder with its own files, marked with tests the worker never sees. Version 1.1. A separate ranking: these scores can't be compared with the ones above. The jobs are few, so only big gaps count.

| # | Model | Agent | Score | ± | Code | Projects | Server | Reasoning | Cost per job | Minutes per job |
|--:|---|---|--:|--:|--:|--:|--:|--:|--:|--:|
| 1 | GPT-6 Luna | Codex CLI 0.166.0 | **67.6** | 15.5 | 83 | 87 | 34 | 52 | – | 2.1 |
| · | Qwen4 35B A3B | none | **87.1** | 9.0 | 94 | 94 | 92 | 66 | 1.5¢ | 3.3 |

## On a Tesla P100

The score that matters to me is the one at home: my benchmark on my card, with the compressed file that fits. The online one is the same benchmark, but the model ran on OpenRouter's servers, less compressed.

| Model | File | At home | Online | Reads, tokens/s | Writes, tokens/s | Electricity, $ per million | OpenRouter, $ per million |
|---|---|--:|--:|--:|--:|--:|--:|
| Qwen4 35B A3B | UD-IQ2\_S, 14.0 GB, 128k context | to be tested | 97.2 | **200** | **29** | ~0.69 | 0.15 |
| Inkling 2 Mini | UD-Q3\_K\_XL, 13.6 GB, 256k context | to be tested | 96.2 | – | ~30 | ~0.66 | 0.10 |
| Gemma 4 26B A4B | UD-Q3\_K\_XL, 12.9 GB, 64k context | to be tested | 71.4 | – | **28** | ~0.71 | 0.19 |
| gpt-oss-20b | MXFP4, 128k context | to be tested | – | – | **24** | ~0.83 | 0.13 |
| Flint 1.1 | UD-IQ3\_XXS, 14.6 GB, 93k context | to be tested | – | – | ~45 | ~0.44 | free |
| Qwen3.6 35B A3B | UD-Q3\_K\_S, 15.4 GB, 64k context | to be tested | – | – | ~40 | ~0.50 | 0.90 |
| LFM2.5-24B-A2B | UD-Q4\_K\_XL, 14.9 GB, 107k context | to be tested | – | – | ~34 | ~0.58 | 0.70 |
| Qwen3.5-35B-A3B | Q3\_K\_S, 15.3 GB, 73k context | to be tested | – | – | ~34 | ~0.58 | 1.00 |
| GLM 4.7 Flash | UD-Q2\_K\_XL, 11.9 GB, 75k context | to be tested | – | – | ~29 | ~0.69 | 0.40 |

Bold speeds were measured on my PC, ~ marks an estimate. Costs are for one million tokens written. Home scores will arrive with the first round on my PC.

The cost at home is the electricity of the whole PC, not just the card: about 213 W at the wall while working, including what my power supply wastes. At €0.31 per kWh, the average for Italian households according to Eurostat in early 2026, taxes included. It is an estimate until I measure it at the wall.

<details><summary>With two P100s</summary>

Only one is installed so far: these are all estimates.

| Model | File | At home | Online | Reads, tokens/s | Writes, tokens/s | Electricity, $ per million | OpenRouter, $ per million |
|---|---|--:|--:|--:|--:|--:|--:|
| Qwen4 35B A3B | UD-Q6\_K, 29.2 GB, 112k context | – | 97.2 | – | ~20 | ~1.16 | 0.15 |
| Inkling 2 Mini | UD-Q4\_K\_XL, 17.6 GB, 256k context | – | 96.2 | – | ~26 | ~0.90 | 0.10 |
| Gemma 4 26B A4B | UD-Q5\_K\_XL, 21.2 GB, 256k context | – | 71.4 | – | ~21 | ~1.11 | 0.19 |
| Flint 1.1 | UD-Q4\_K\_XL, 25.1 GB, 256k context | – | – | – | ~39 | ~0.60 | free |
| Qwen3 Coder Next | UD-IQ3\_S, 29.7 GB, 79k context | – | – | – | ~32 | ~0.73 | 0.80 |
| LFM2.5-24B-A2B | UD-Q5\_K\_XL, 17.9 GB, 125k context | – | – | – | ~31 | ~0.75 | 0.70 |
| Qwen3.6 35B A3B | UD-Q6\_K, 29.3 GB, 130k context | – | – | – | ~29 | ~0.80 | 0.90 |
| Mistral 5 Nano | UD-IQ2\_XXS, 26.8 GB, 256k context | – | – | – | ~27 | ~0.86 | 0.12 |
| Nemotron 3 Nano Omni | UD-Q5\_K\_S, 24.8 GB, 250k context | – | – | – | ~25 | ~0.93 | free |
| Qwen3.5-35B-A3B | Q6\_K, 28.9 GB, 171k context | – | – | – | ~25 | ~0.93 | 1.00 |
| Nemotron 3.5 Lightning | UD-Q4\_K\_XL, 25.5 GB, 256k context | – | – | – | ~24 | ~0.97 | 0.16 |
| gpt-oss-20b | UD-Q8\_K\_XL, 13.2 GB, 128k context | – | – | – | ~23 | ~1.01 | 0.13 |
| GLM 4.7 Flash | UD-Q6\_K\_XL, 26.2 GB, 82k context | – | – | – | ~18 | ~1.29 | 0.40 |

</details>

**My setup.** One 16 GB Tesla P100, two later on, an Intel i5 and 16 GB of DDR4 RAM. The card is nearly all that matters: the whole model runs on it.

## Performance log

Whenever I change watts, driver or engine I run the same measurement again. The fastest configuration of each model is in bold. In brackets, how many tokens it read.

| Date | Model | Configuration | Reads, tokens/s | Writes, tokens/s | Card W | °C | $ per million |
|---|---|---|--:|--:|--:|--:|--:|
| 2026-12-26 | Qwen4 35B A3B | UD-IQ2\_S, 150 W, driver 539.41, llama.cpp b13710<br>Raw text, no reasoning, MTP off, KV q8\_0, flash attention<br>Reading only, card cool | 547 (2.0k) | – | – | – | – |
| 2026-12-25 | Qwen4 35B A3B | UD-IQ2\_S, 150 W, driver 539.41, llama.cpp b13710<br>Reasoning not recorded, MTP off, 128k context, KV q8\_0, partial flash attention | 200 (10.8k) | **29.0** | – | – | ~0.69 |
| 2026-12-25 | Qwen4 35B A3B | UD-IQ2\_S, 150 W, driver 539.41, llama.cpp b13710<br>Reasoning not recorded, MTP, 2 tokens (50% accepted), 128k context, KV q8\_0, partial flash attention<br>MTP is not worth it here | 156 (10.8k) | 26.2 | – | – | ~0.76 |
| 2026-12-25 | Qwen3.8 35B A3B | APEX-I-MiniPlus, 150 W, driver 539.41, llama.cpp<br>Reasoning not recorded, MTP off, 64k context, KV q8\_0, flash attention, temperature 0.6, top-p 0.95, top-k 20, min-p 0.05 | – | 38.0 | – | – | ~0.52 |
| 2026-12-25 | gpt-oss-20b | MXFP4, 150 W, driver 539.41, llama.cpp<br>Reasoning not recorded, MTP off, 128k context, KV q8\_0, flash attention, temperature 1 | – | 24.0 | – | – | ~0.83 |
| 2026-12-25 | Gemma 4 26B A4B | UD-Q3\_K\_XL, 150 W, driver 539.41, llama.cpp<br>Reasoning not recorded, MTP off, 64k context, KV q8\_0, flash attention, temperature 1, top-p 0.95, top-k 64 | – | 28.0 | – | – | ~0.71 |
| 2026-12-15 | Qwen3.8 35B A3B | APEX-I-MiniPlus, 150 W, driver 539.41, llama.cpp b13046<br>Reasoning off, MTP off, 64k context, KV q8\_0, flash attention, temperature 0<br>Gaming driver, model just loaded | 452 (6.6k) | 31.3 | – | – | ~0.64 |
| 2026-12-15 | Qwen3.8 35B A3B | APEX-I-MiniPlus, 150 W, driver 539.41, llama.cpp b13046<br>Reasoning off, MTP off, 64k context, KV q8\_0, flash attention, temperature 0<br>Gaming driver, twenty minutes later | 599 (6.6k) | 39.2 | – | – | ~0.51 |
| 2026-12-15 | Qwen3.8 35B A3B | APEX-I-MiniPlus, 150 W, driver 539.41, llama.cpp b13046<br>Reasoning off, MTP off, 64k context, KV q8\_0, flash attention, temperature 0<br>Same test, with the driver needed for gaming | 588 (6.6k) | 36.4 | – | – | ~0.55 |
| 2026-12-14 | Qwen3.8 35B A3B | APEX-I-MiniPlus, 150 W, driver 582.99, llama.cpp b13046<br>Reasoning off, MTP off, 64k context, KV q8\_0, flash attention, temperature 0<br>Before the driver change | 597 (6.6k) | 46.4 | – | – | ~0.43 |
| 2026-12-08 | Qwen3.8 35B A3B | APEX-I-MiniPlus, 125 W, driver 582.99, llama.cpp b13046<br>Raw text, no reasoning, MTP off, KV q8\_0, flash attention<br>Card at 1012 MHz | 534 (512), 505 (7.9k) | 40.5 | 110 | 66 | ~0.43 |
| 2026-12-08 | Qwen3.8 35B A3B | APEX-I-MiniPlus, 150 W, driver 582.99, llama.cpp b13046<br>Reasoning not recorded, MTP off, 64k context, KV q8\_0, flash attention<br>After ten minutes of work, slowed down by heat | 212 (7.9k), 134 (33.3k), 106 (65.5k) | 24.5 | 66 | 80 | ~0.52 |
| 2026-12-08 | Qwen3.8 35B A3B | APEX-I-MiniPlus, 150 W, driver 582.99, llama.cpp b13046<br>Raw text, no reasoning, MTP off, KV q8\_0, flash attention | 622 (512) | **50.0** | 152 | 58 | ~0.45 |
| 2026-12-07 | Qwen3.8 27B | UD-Q3\_K\_XL, 125 W, driver 582.99, llama.cpp b13046<br>Raw text, no reasoning, MTP off, KV q8\_0, flash attention<br>Official build, card at 1012 MHz | 115 (512) | **10.1** | – | 77 | ~1.91 |
| 2026-12-07 | Qwen3.8 27B | UD-Q3\_K\_XL, 125 W, driver 582.99, llama.cpp b13046<br>Raw text, no reasoning, MTP off, KV q8\_0, flash attention<br>Built for the P100, card at 1012 MHz | 125 (512) | 10.0 | – | 72 | ~1.93 |

## The famous benchmarks

Numbers measured by others, read on 29 December 2026: I tested nothing here. Average of DeepSWE and Terminal-Bench 2.1 with the Pi agent, on the files that fit one P100. The rest, classics included, is on the [site](https://marcoperazzolo.github.io/perabench/?lang=en#famosi).

| # | Model | File | GB on the card | Score | 95% interval |
|--:|---|---|--:|--:|--:|
| 1 | Muse Glimmer 1.5 | GSQ-RCO IQ3\_S | 13.4 | **73.3** | 68–78 |
| 2 | Muse Glimmer 1.5 | Ora 2.5bpw | 8.9 | **73.1** | 68–78 |
| 3 | Muse Glimmer 1.5 | Ora 3.1bpw | 10.7 | **72.8** | 68–78 |
| 4 | Muse Glimmer 1.5 | GSQ-RCO IQ3\_XXS | 12.6 | **71.5** | 66–77 |
| 5 | Muse Glimmer 1.5 | GSQ-RCO IQ2\_XS | 11.0 | **70.0** | 65–75 |
| 6 | Muse Glimmer 1.5 | Magnitude QAD IQ3\_XXS | 11.3 | **69.8** | 64–75 |
| 7 | Muse Glimmer 1.5 | GSQ-RCO IQ2\_S | 11.8 | **69.5** | 64–75 |
| 8 | Qwen4 35B A3B | GSQ-RCO IQ3\_XXS | 15.5 | **60.6** | 56–66 |
| 9 | Muse Glimmer 1.5 | Magnitude QAD IQ2\_XXS | 8.6 | **59.8** | 54–66 |
| 10 | Qwen4 35B A3B | GSQ-RCO Q2\_K\_XL | 14.5 | **58.2** | 51–65 |
| 11 | Qwen4 35B A3B | QUASAR IQ2\_S | 13.4 | **53.2** | 46–60 |
| 12 | Qwen4 35B A3B | GSQ-RCO IQ2\_S | 13.4 | **51.4** | 44–58 |

Source: [OpenEvals Local LLM Leaderboard](https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard), 29 December 2026.

## Which agent

Qwen4 35B A3B with different agents, according to [Harness Leaderboard, Joel Niklaus](https://huggingface.co/spaces/harness-hub/harness-leaderboard), 29 December 2026: the top ten. If the intervals overlap, the gap can be down to chance.

| # | Agent | Score | 95% interval | US cents per task | Tokens per task |
|--:|---|--:|--:|--:|--:|
| 1 | Claude Code | **61.9** | 55–69 | 5.3 | 11.9M |
| 2 | OpenHands SDK | **61.7** | 55–68 | 3.5 | 7.6M |
| 3 | Qwen Code | **60.0** | 53–67 | 4.3 | 8.5M |
| 4 | DeepSeek Harness | **59.9** | 53–67 | 5.1 | 11.5M |
| 5 | Grok Build | **59.7** | 53–66 | 5.4 | 12.7M |
| 6 | FreeHand 0.1.6 | **59.4** | 53–66 | 1.9 | 4.2M |
| 7 | Kimi Code | **59.2** | 52–66 | 3.2 | 7.3M |
| 8 | ZCode | **59.2** | 52–66 | 4.2 | 9.5M |
| 9 | fx | **59.1** | 52–66 | 3.4 | 7.7M |
| 10 | FreeHand 0.1.3 | **58.8** | 52–66 | 1.7 | 3.6M |

## The tests

| Category | What it looks at | Tests | In the quick round | Weight |
|---|---|--:|--:|--:|
| Understanding what I mean | Dictated messages, one-word replies, second thoughts, what I did and didn't give the go-ahead for | 14 | 4 | 10 |
| Planning and breaking work into steps | The right order, dependencies, timing, what gets left out | 12 | 4 | 9 |
| Coding | Real bugs, SQL, functions run against hidden tests; asked in English | 15 | 4 | 11 |
| Searching the web | Compatibility, second-hand goods, scams, old or conflicting pages, facts that aren't there | 12 | 4 | 6 |
| Shopping for the lowest price | The same item in several shops, real and fake deals, codes, trade-ins, miles to drive, my own rules to remember | 8 | 4 | 7 |
| Travelling for less | Flights and rooms together, trains, houses, stopovers: the lowest total cost within the distances, times and conditions I set | 8 | 4 | 5 |
| Acting with tools | Pretend files, servers and programs: doing what was asked without breaking anything | 10 | 4 | 7 |
| Keeping track of long projects | Project diaries up to two years long, rules that change, handovers | 10 | 4 | 8 |
| Personal assistant | Calendar, shared expenses, times, messages ready to send | 9 | 4 | 5 |
| Writing in Italian | Natural Italian, corrections, summaries, plain explanations | 9 | 4 | 4 |
| General knowledge | Networks, software, home, photography, mountains, history, Italy | 12 | 4 | 3 |
| Finding the smart solution | Using what I already own, spending less, spotting the alternative | 10 | 4 | 6 |
| Being reliable | Admitting it doesn't know, not inventing, not giving in when I insist on something false | 8 | 4 | 4 |
| Jokes, idioms and translations | Double meanings, irony, idioms and sentences that can't go word for word between Italian and English | 16 | 4 | 6 |
| Understanding people | Subtext, emotions, arguments, manipulation, thinking traps, what to say to someone who is struggling | 11 | 4 | 5 |
| Knowing without making things up | Hard questions from memory, from history to computing: "I don't know" is worth more than a made-up answer | 7 | 4 | 5 |
| The same things in English | Ten twins of the Italian tests: they show how much a model changes from one language to the other | 10 | 4 | 4 |
| **Total** | | **181** | **68** | **105** |

Names, shops, prices, addresses and passwords in the questions are made up. When a test needs searching or acting, the model works on a small fake Internet and on fake files, servers and calendars: they never change, so a model tested today and one tested a year from now can be compared.

## Rules, the same for every model

1. **Same questions for everyone**, within the same version. If a question changes, the version number changes.
2. **One instruction only** before each question, the same for all. No examples and no help.
3. **Models as they come**: temperature and reasoning are left at their defaults. Where it isn't clear whether a model reasons by default, reasoning is on. If I change them, it says so next to the name.
4. **One attempt per question.** It is repeated only if the network drops, or if the provider sends back an empty or broken answer.
5. **Pretend web, files and servers**, the same for all and frozen in time. The model's own real tools stay switched off.
6. **Up to 16,000 tokens per answer** online, fewer if the provider can't go that far; 12,000 on my home PC. Reasoning is included.
7. **Zero** if it refuses, doesn't finish, runs out of time or can't fit the question in its memory.
8. **A program does the marking**, with fixed checks: no AI ever marks another AI.

The only instruction given before each question (translated):

> You are the assistant of an Italian user who writes in a hurry and often dictates messages. Answer in Italian unless asked otherwise. If the message asks for a precise answer format, follow it to the letter.

## How to read the score

- It is the average of the categories, weighted by how much they matter to me.
- If the gap is within the margin of error, two models are level.
- In multiple-choice questions, points won by guessing are taken off: random answers score about 5.
- On OpenRouter a model usually runs at 4 or 8 bits: the provider decides. On the home PC it is often compressed further, and may do a little worse.

## Why the questions aren't here

Whatever is published ends up in the text used to train new models. With questions and answers already seen, the score would mean nothing, so only titles, rules and scores are here.

## Data

- [risultati/voti.csv](risultati/voti.csv): scores test by test.
- [risultati/difficili.csv](risultati/difficili.csv): hard jobs.
- [risultati/prestazioni.csv](risultati/prestazioni.csv): performance log.
- [dati.json](dati.json): all the numbers on the site.

Fingerprint of this version's questions: `302cd5ca`. Two scores can be compared when the fingerprint is the same.
