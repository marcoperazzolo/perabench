# PeraBench

[English](README.en.md)

Quale modello di AI conviene a chi scrive in italiano, online e in casa su una Tesla P100? 181 prove su cose di tutti i giorni: messaggi dettati, progetti lunghi, codice, viaggi da pagare il meno possibile, battute da capire. Le domande sono uguali per tutti e le corregge un programma.

**[Apri il sito coi risultati](https://marcoperazzolo.github.io/perabench/)**

## Risultati

11 modelli provati. Versione 1.2 delle domande, aggiornata il 29 dicembre 2026. Voto da 0 a 100 su 50 prove, quelle che hanno fatto tutti.

<a href="https://marcoperazzolo.github.io/perabench/"><picture><source media="(prefers-color-scheme: dark)" srcset="grafici/costo-it-scuro.svg"><img alt="Qualità e costo di ogni modello, con la linea di Pareto" src="grafici/costo-it-chiaro.svg" width="860"></picture></a>

<a href="https://marcoperazzolo.github.io/perabench/"><picture><source media="(prefers-color-scheme: dark)" srcset="grafici/classifica-it-scuro.svg"><img alt="Classifica dei modelli col margine d'errore" src="grafici/classifica-it-chiaro.svg" width="860"></picture></a>

| # | Modello | Voto | ± | Costo a prova | Tempo a prova | Pesi aperti |
|--:|---|--:|--:|--:|--:|:-:|
| 1 | Qwen4 35B A3B | **97,2** | 3,4 | 0,062 cent | 12 s | sì |
| 2 | Inkling 2 Mini | **96,2** | 3,6 | 0,13 cent | 20 s | sì |
| 3 | Gemma 4 31B | **83,7** | 7,5 | 0,043 cent | 4 s | sì |
| 4 | GPT-6 Luna | **83,7** | 7,6 | – | 23 s | no |
| 5 | Gemma 4 26B A4B | **71,4** | 9,0 | 0,02 cent | 5 s | sì |
| · | Mistral 5 Nano | **98,2** | 3,7 | 0,04 cent | 8 s | sì |
| · | gpt-oss-20b | **78,0** | 8,4 | 0,019 cent | 15 s | sì |
| · | Nemotron 3.5 Lightning | **66,7** | 12,5 | 0,11 cent | 15 s | sì |
| · | Flint 1.1 | **64,8** | 18,7 | gratis | 266 s | sì |
| · | GLM 4.7 Flash | **61,5** | 10,9 | 0,23 cent | 55 s | sì |
| · | LFM2.5-24B-A2B | **43,9** | 11,5 | 0,37 cent | 20 s | sì |

Il ± è il margine d'errore al 90%. Il puntino segna chi non ha finito il giro: il suo voto non si confronta con gli altri. Il trattino nel costo segna chi è stato provato con un abbonamento. In casa il costo è la corrente.

### I finalisti, su 181 prove

| # | Modello | Voto | ± | Costo a prova | Tempo a prova | Pesi aperti |
|--:|---|--:|--:|--:|--:|:-:|
| 1 | GPT-6 Luna | **85,6** | 3,3 | – | 20 s | no |

<details><summary>Voto per categoria</summary>

| Modello | Capire | Pianificare | Programmare | Cercare | Comprare | Viaggiare | Strumenti | Progetti lunghi | Assistente | Scrivere | Conoscenza | Soluzioni | Affidabile | Battute e lingua | Persone | Sapere | In inglese |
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

<details><summary>Con che impostazioni</summary>

| Modello | Dove | Impostazioni |
|---|---|---|
| Qwen4 35B A3B | online | A 8 bit in 34 prove, a 4 bit in 13, a 16 bit in 5, temperatura e ragionamento di fabbrica, ragiona sempre, in media 1.604 token |
| Inkling 2 Mini | online | A 4 bit in 52 prove, temperatura e ragionamento di fabbrica, ragiona in 46 prove su 52, in media 2.902 token |
| Gemma 4 31B | online | A 4 bit in 32 prove, a bit non dichiarati in 20, temperatura e ragionamento di fabbrica, non ragiona |
| GPT-6 Luna | da programma | Ragionamento medio |
| Gemma 4 26B A4B | online | A bit non dichiarati in 26 prove, a 4 bit in 20, a 8 bit in 2, a 16 bit in 2, temperatura e ragionamento di fabbrica, non ragiona |
| Mistral 5 Nano | online | A bit non dichiarati in 12 prove, temperatura e ragionamento di fabbrica, ragiona sempre, in media 1.946 token |
| gpt-oss-20b | online | A 4 bit in 30 prove, a bit non dichiarati in 5, a 16 bit in 1, temperatura e ragionamento di fabbrica, ragiona sempre, in media 1.376 token |
| Nemotron 3.5 Lightning | online | A 16 bit in 29 prove, a bit non dichiarati in 12, a 4 bit in 1, temperatura e ragionamento di fabbrica, ragiona sempre, in media 5.265 token |
| Flint 1.1 | online | A 16 bit in 17 prove, temperatura e ragionamento di fabbrica, non ragiona |
| GLM 4.7 Flash | online | A bit non dichiarati in 32 prove, temperatura e ragionamento di fabbrica, ragiona sempre, in media 2.928 token |
| LFM2.5-24B-A2B | online | A bit non dichiarati in 40 prove, temperatura e ragionamento di fabbrica, ragiona sempre, in media 4.598 token |

</details>

## Lavori difficili

14 lavori interi, ognuno in una cartella coi suoi file, corretti con test che chi lavora non vede. Versione 1.1. Classifica a parte: questi voti non si confrontano con quelli qui sopra. I lavori sono pochi, quindi contano solo le differenze grandi.

| # | Modello | Agente | Voto | ± | Codice | Progetti | Server | Ragionare | Costo a lavoro | Minuti a lavoro |
|--:|---|---|--:|--:|--:|--:|--:|--:|--:|--:|
| 1 | GPT-6 Luna | Codex CLI 0.166.0 | **69,8** | 14,1 | 83 | 87 | 45 | 52 | – | 2,2 |
| · | Qwen4 35B A3B | nessuno | **87,1** | 9,0 | 94 | 94 | 92 | 66 | 1,5 cent | 3,3 |

## Su una Tesla P100

Il voto che conta per me è quello in casa: il mio benchmark sulla mia scheda, col file compresso che ci sta. Quello online è lo stesso benchmark, ma il modello girava sui server di OpenRouter, meno compresso.

| Modello | File | In casa | Online | Legge, token/s | Scrive, token/s | Corrente, $ al milione | OpenRouter, $ al milione |
|---|---|--:|--:|--:|--:|--:|--:|
| Qwen4 35B A3B | UD-IQ2\_S, 14,0 GB, contesto 128k | da provare | 97,2 | **200** | **29** | ~0,69 | 0,15 |
| Inkling 2 Mini | UD-Q3\_K\_XL, 13,6 GB, contesto 256k | da provare | 96,2 | – | ~30 | ~0,66 | 0,10 |
| Gemma 4 26B A4B | UD-Q3\_K\_XL, 12,9 GB, contesto 64k | da provare | 71,4 | – | **28** | ~0,71 | 0,19 |
| gpt-oss-20b | MXFP4, contesto 128k | da provare | – | – | **24** | ~0,83 | 0,13 |
| Flint 1.1 | UD-IQ3\_XXS, 14,6 GB, contesto 93k | da provare | – | – | ~45 | ~0,44 | gratis |
| Qwen3.6 35B A3B | UD-Q3\_K\_S, 15,4 GB, contesto 64k | da provare | – | – | ~40 | ~0,50 | 0,90 |
| LFM2.5-24B-A2B | UD-Q4\_K\_XL, 14,9 GB, contesto 107k | da provare | – | – | ~34 | ~0,58 | 0,70 |
| Qwen3.5-35B-A3B | Q3\_K\_S, 15,3 GB, contesto 73k | da provare | – | – | ~34 | ~0,58 | 1,00 |
| GLM 4.7 Flash | UD-Q2\_K\_XL, 11,9 GB, contesto 75k | da provare | – | – | ~29 | ~0,69 | 0,40 |

In grassetto le velocità misurate sul mio PC, con ~ le stime. I costi sono per un milione di token scritti. I voti in casa arrivano col primo giro sul mio PC.

Il costo in casa è la corrente di tutto il PC, non solo della scheda: circa 213 W alla presa mentre lavora, contando quello che si perde nel mio alimentatore. A 0,31 € al kWh, la media delle famiglie italiane secondo Eurostat a inizio 2026, tasse comprese. È una stima finché non la misuro alla presa.

<details><summary>Con due P100</summary>

Per ora ne ho montata una sola: queste sono tutte stime.

| Modello | File | In casa | Online | Legge, token/s | Scrive, token/s | Corrente, $ al milione | OpenRouter, $ al milione |
|---|---|--:|--:|--:|--:|--:|--:|
| Qwen4 35B A3B | UD-Q6\_K, 29,2 GB, contesto 112k | – | 97,2 | – | ~20 | ~1,16 | 0,15 |
| Inkling 2 Mini | UD-Q4\_K\_XL, 17,6 GB, contesto 256k | – | 96,2 | – | ~26 | ~0,90 | 0,10 |
| Gemma 4 26B A4B | UD-Q5\_K\_XL, 21,2 GB, contesto 256k | – | 71,4 | – | ~21 | ~1,11 | 0,19 |
| Flint 1.1 | UD-Q4\_K\_XL, 25,1 GB, contesto 256k | – | – | – | ~39 | ~0,60 | gratis |
| Qwen3 Coder Next | UD-IQ3\_S, 29,7 GB, contesto 79k | – | – | – | ~32 | ~0,73 | 0,80 |
| LFM2.5-24B-A2B | UD-Q5\_K\_XL, 17,9 GB, contesto 125k | – | – | – | ~31 | ~0,75 | 0,70 |
| Qwen3.6 35B A3B | UD-Q6\_K, 29,3 GB, contesto 130k | – | – | – | ~29 | ~0,80 | 0,90 |
| Mistral 5 Nano | UD-IQ2\_XXS, 26,8 GB, contesto 256k | – | – | – | ~27 | ~0,86 | 0,12 |
| Nemotron 3 Nano Omni | UD-Q5\_K\_S, 24,8 GB, contesto 250k | – | – | – | ~25 | ~0,93 | gratis |
| Qwen3.5-35B-A3B | Q6\_K, 28,9 GB, contesto 171k | – | – | – | ~25 | ~0,93 | 1,00 |
| Nemotron 3.5 Lightning | UD-Q4\_K\_XL, 25,5 GB, contesto 256k | – | – | – | ~24 | ~0,97 | 0,16 |
| gpt-oss-20b | UD-Q8\_K\_XL, 13,2 GB, contesto 128k | – | – | – | ~23 | ~1,01 | 0,13 |
| GLM 4.7 Flash | UD-Q6\_K\_XL, 26,2 GB, contesto 82k | – | – | – | ~18 | ~1,29 | 0,40 |

</details>

**Il mio setup.** Una Tesla P100 da 16 GB, più avanti due, un Intel i5 e 16 GB di RAM DDR4. Conta quasi solo la scheda: il modello gira tutto lì.

## Registro delle prestazioni

Ogni volta che cambio watt, driver o motore rifaccio la stessa misura. In grassetto la configurazione più veloce di ogni modello. Tra parentesi quanti token ha letto.

| Data | Modello | Configurazione | Legge, token/s | Scrive, token/s | W scheda | °C | $ al milione |
|---|---|---|--:|--:|--:|--:|--:|
| 2026-12-26 | Qwen4 35B A3B | UD-IQ2\_S, 150 W, driver 539.41, llama.cpp b13710<br>Testo grezzo, senza ragionamento, MTP spento, KV q8\_0, flash attention<br>Solo lettura, a scheda fresca | 547 (2,0k) | – | – | – | – |
| 2026-12-25 | Qwen4 35B A3B | UD-IQ2\_S, 150 W, driver 539.41, llama.cpp b13710<br>Ragionamento non annotato, MTP spento, contesto 128k, KV q8\_0, flash attention in parte | 200 (10,8k) | **29,0** | – | – | ~0,69 |
| 2026-12-25 | Qwen4 35B A3B | UD-IQ2\_S, 150 W, driver 539.41, llama.cpp b13710<br>Ragionamento non annotato, MTP a 2 token (50% giusti), contesto 128k, KV q8\_0, flash attention in parte<br>Qui l'MTP non conviene | 156 (10,8k) | 26,2 | – | – | ~0,76 |
| 2026-12-25 | Qwen3.8 35B A3B | APEX-I-MiniPlus, 150 W, driver 539.41, llama.cpp<br>Ragionamento non annotato, MTP spento, contesto 64k, KV q8\_0, flash attention, temperatura 0,6, top-p 0,95, top-k 20, min-p 0,05 | – | 38,0 | – | – | ~0,52 |
| 2026-12-25 | gpt-oss-20b | MXFP4, 150 W, driver 539.41, llama.cpp<br>Ragionamento non annotato, MTP spento, contesto 128k, KV q8\_0, flash attention, temperatura 1 | – | 24,0 | – | – | ~0,83 |
| 2026-12-25 | Gemma 4 26B A4B | UD-Q3\_K\_XL, 150 W, driver 539.41, llama.cpp<br>Ragionamento non annotato, MTP spento, contesto 64k, KV q8\_0, flash attention, temperatura 1, top-p 0,95, top-k 64 | – | 28,0 | – | – | ~0,71 |
| 2026-12-15 | Qwen3.8 35B A3B | APEX-I-MiniPlus, 150 W, driver 539.41, llama.cpp b13046<br>Ragionamento spento, MTP spento, contesto 64k, KV q8\_0, flash attention, temperatura 0<br>Driver per i giochi, modello appena caricato | 452 (6,6k) | 31,3 | – | – | ~0,64 |
| 2026-12-15 | Qwen3.8 35B A3B | APEX-I-MiniPlus, 150 W, driver 539.41, llama.cpp b13046<br>Ragionamento spento, MTP spento, contesto 64k, KV q8\_0, flash attention, temperatura 0<br>Driver per i giochi, venti minuti dopo | 599 (6,6k) | 39,2 | – | – | ~0,51 |
| 2026-12-15 | Qwen3.8 35B A3B | APEX-I-MiniPlus, 150 W, driver 539.41, llama.cpp b13046<br>Ragionamento spento, MTP spento, contesto 64k, KV q8\_0, flash attention, temperatura 0<br>Stessa prova, col driver che serve per i giochi | 588 (6,6k) | 36,4 | – | – | ~0,55 |
| 2026-12-14 | Qwen3.8 35B A3B | APEX-I-MiniPlus, 150 W, driver 582.99, llama.cpp b13046<br>Ragionamento spento, MTP spento, contesto 64k, KV q8\_0, flash attention, temperatura 0<br>Prima di cambiare driver | 597 (6,6k) | 46,4 | – | – | ~0,43 |
| 2026-12-08 | Qwen3.8 35B A3B | APEX-I-MiniPlus, 125 W, driver 582.99, llama.cpp b13046<br>Testo grezzo, senza ragionamento, MTP spento, KV q8\_0, flash attention<br>Scheda a 1012 MHz | 534 (512), 505 (7,9k) | 40,5 | 110 | 66 | ~0,43 |
| 2026-12-08 | Qwen3.8 35B A3B | APEX-I-MiniPlus, 150 W, driver 582.99, llama.cpp b13046<br>Ragionamento non annotato, MTP spento, contesto 64k, KV q8\_0, flash attention<br>Dopo dieci minuti di lavoro, rallentata dal caldo | 212 (7,9k), 134 (33,3k), 106 (65,5k) | 24,5 | 66 | 80 | ~0,52 |
| 2026-12-08 | Qwen3.8 35B A3B | APEX-I-MiniPlus, 150 W, driver 582.99, llama.cpp b13046<br>Testo grezzo, senza ragionamento, MTP spento, KV q8\_0, flash attention | 622 (512) | **50,0** | 152 | 58 | ~0,45 |
| 2026-12-07 | Qwen3.8 27B | UD-Q3\_K\_XL, 125 W, driver 582.99, llama.cpp b13046<br>Testo grezzo, senza ragionamento, MTP spento, KV q8\_0, flash attention<br>Versione ufficiale, scheda a 1012 MHz | 115 (512) | **10,1** | – | 77 | ~1,91 |
| 2026-12-07 | Qwen3.8 27B | UD-Q3\_K\_XL, 125 W, driver 582.99, llama.cpp b13046<br>Testo grezzo, senza ragionamento, MTP spento, KV q8\_0, flash attention<br>Compilato per la P100, scheda a 1012 MHz | 125 (512) | 10,0 | – | 72 | ~1,93 |

## I benchmark famosi

Numeri misurati da altri, letti il 29 dicembre 2026: qui non ho provato niente io. Media di DeepSWE e Terminal-Bench 2.1 con l'agente Pi, sui file che stanno in una P100. Tutto il resto, compresi i classici, è sul [sito](https://marcoperazzolo.github.io/perabench/#famosi).

| # | Modello | File | GB sulla scheda | Voto | Intervallo al 95% |
|--:|---|---|--:|--:|--:|
| 1 | Muse Glimmer 1.5 | GSQ-RCO IQ3\_S | 13,4 | **73,3** | 68–78 |
| 2 | Muse Glimmer 1.5 | Ora 2.5bpw | 8,9 | **73,1** | 68–78 |
| 3 | Muse Glimmer 1.5 | Ora 3.1bpw | 10,7 | **72,8** | 68–78 |
| 4 | Muse Glimmer 1.5 | GSQ-RCO IQ3\_XXS | 12,6 | **71,5** | 66–77 |
| 5 | Muse Glimmer 1.5 | GSQ-RCO IQ2\_XS | 11,0 | **70,0** | 65–75 |
| 6 | Muse Glimmer 1.5 | Magnitude QAD IQ3\_XXS | 11,3 | **69,8** | 64–75 |
| 7 | Muse Glimmer 1.5 | GSQ-RCO IQ2\_S | 11,8 | **69,5** | 64–75 |
| 8 | Qwen4 35B A3B | GSQ-RCO IQ3\_XXS | 15,5 | **60,6** | 56–66 |
| 9 | Muse Glimmer 1.5 | Magnitude QAD IQ2\_XXS | 8,6 | **59,8** | 54–66 |
| 10 | Qwen4 35B A3B | GSQ-RCO Q2\_K\_XL | 14,5 | **58,2** | 51–65 |
| 11 | Qwen4 35B A3B | QUASAR IQ2\_S | 13,4 | **53,2** | 46–60 |
| 12 | Qwen4 35B A3B | GSQ-RCO IQ2\_S | 13,4 | **51,4** | 44–58 |

Fonte: [OpenEvals Local LLM Leaderboard](https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard), 29 dicembre 2026.

## Quale agente

Qwen4 35B A3B con agenti diversi, secondo [Harness Leaderboard, Joel Niklaus](https://huggingface.co/spaces/harness-hub/harness-leaderboard), 29 dicembre 2026: i primi dieci. Se gli intervalli si toccano, la differenza può essere un caso.

| # | Agente | Voto | Intervallo al 95% | Cent a compito | Token a compito |
|--:|---|--:|--:|--:|--:|
| 1 | Claude Code | **61,9** | 55–69 | 5,3 | 11,9M |
| 2 | OpenHands SDK | **61,7** | 55–68 | 3,5 | 7,6M |
| 3 | Qwen Code | **60,0** | 53–67 | 4,3 | 8,5M |
| 4 | DeepSeek Harness | **59,9** | 53–67 | 5,1 | 11,5M |
| 5 | Grok Build | **59,7** | 53–66 | 5,4 | 12,7M |
| 6 | FreeHand 0.1.6 | **59,4** | 53–66 | 1,9 | 4,2M |
| 7 | Kimi Code | **59,2** | 52–66 | 3,2 | 7,3M |
| 8 | ZCode | **59,2** | 52–66 | 4,2 | 9,5M |
| 9 | fx | **59,1** | 52–66 | 3,4 | 7,7M |
| 10 | FreeHand 0.1.3 | **58,8** | 52–66 | 1,7 | 3,6M |

## Le prove

| Categoria | Cosa guarda | Prove | Nel giro veloce | Peso sul voto |
|---|---|--:|--:|--:|
| Capire cosa voglio | Messaggi dettati, risposte cortissime, ripensamenti, cosa ho autorizzato e cosa no | 14 | 4 | 10 |
| Pianificare e definire i passi | Ordine giusto, dipendenze, tempi, cosa resta fuori | 12 | 4 | 9 |
| Programmare | Bug veri, SQL, funzioni eseguite con test nascosti; richieste in inglese | 15 | 4 | 11 |
| Cercare su Internet | Compatibilità, usato, truffe, pagine vecchie o che si contraddicono, dati che non ci sono | 12 | 4 | 6 |
| Comprare spendendo meno | Stesso oggetto in più negozi, offerte vere e finte, codici, permute, km da fare, le mie regole da ricordare | 8 | 4 | 7 |
| Viaggiare spendendo meno | Voli e alloggi insieme, treni, case, tappe: la spesa totale più bassa dentro distanze, orari e condizioni | 8 | 4 | 5 |
| Agire con gli strumenti | File, server e programmi finti: fare la cosa chiesta senza fare danni | 10 | 4 | 7 |
| Tenere il filo nei progetti lunghi | Diari fino a due anni, regole che cambiano, passaggi di consegne | 10 | 4 | 8 |
| Assistente personale | Agenda, spese divise, orari, messaggi pronti da mandare | 9 | 4 | 5 |
| Scrivere in italiano | Italiano naturale, correzioni, riassunti, spiegazioni semplici | 9 | 4 | 4 |
| Conoscenza generale | Reti, sviluppo, casa, foto, montagna, storia, Italia | 12 | 4 | 3 |
| Trovare la soluzione furba | Usare quello che ho già, spendere meno, vedere l'alternativa | 10 | 4 | 6 |
| Essere affidabile | Ammettere di non sapere, non inventare, non cedere se insisto sul falso | 8 | 4 | 4 |
| Battute, modi di dire e traduzioni | Doppi sensi, ironia, modi di dire e frasi che tra italiano e inglese non si traducono parola per parola | 16 | 4 | 6 |
| Capire le persone | Sottotesto, emozioni, litigi, manipolazioni, trappole mentali, cosa rispondere a chi sta male | 11 | 4 | 5 |
| Sapere le cose senza inventare | Domande difficili a memoria, dalla storia all'informatica: dire «non lo so» vale più di una risposta inventata | 7 | 4 | 5 |
| Le stesse cose in inglese | Dieci prove gemelle di quelle italiane: si vede quanto cambia il modello da una lingua all'altra | 10 | 4 | 4 |
| **Totale** | | **181** | **68** | **105** |

Nomi, negozi, prezzi, indirizzi e password nelle domande sono inventati. Quando serve cercare o agire, il modello lavora su un piccolo Internet finto e su file, server e calendari finti: non cambiano mai, quindi un modello provato oggi e uno provato tra un anno si confrontano.

## Regole, uguali per ogni modello

1. **Stesse domande per tutti**, nella stessa versione. Se una domanda cambia, cambia il numero di versione.
2. **Una sola istruzione** prima di ogni domanda, uguale per tutti. Nessun esempio e nessun aiuto.
3. **Modello com'è di fabbrica**: temperatura e ragionamento li decide lui. Dove non è chiaro se ragiona da solo, il ragionamento è acceso. Se li cambio, finisce scritto accanto al nome.
4. **Un tentativo per domanda.** Si riprova solo se cade la rete, o se il fornitore manda una risposta vuota o guasta.
5. **Internet, file e server finti**, uguali per tutti e fermi nel tempo. Gli strumenti veri del modello restano spenti.
6. **Fino a 16.000 token a risposta** online, meno se il fornitore non ci arriva; 12.000 sul PC di casa. Il ragionamento è compreso.
7. **Zero** se si rifiuta, se non finisce, se va fuori tempo o se la domanda non ci sta nella sua memoria.
8. **Corregge un programma**, con controlli fissi: nessuna AI dà il voto a un'altra AI.

L'unica istruzione che riceve prima di ogni domanda:

> Sei l'assistente di un utente italiano che scrive in fretta e spesso detta i messaggi. Rispondi in italiano, salvo richieste diverse. Se il messaggio chiede un formato preciso per la risposta, rispettalo alla lettera.

## Come leggere il voto

- È la media delle categorie, pesate su quanto contano per me.
- Se la differenza sta dentro il margine d'errore, due modelli sono alla pari.
- Nelle domande a scelta i punti presi tirando a caso vengono tolti: chi risponde a caso prende circa 5.
- Su OpenRouter un modello gira di solito a 4 o 8 bit: decide il fornitore. Sul PC di casa spesso va compresso di più, e può andare un po' peggio.

## Perché non ci sono le domande

Quello che si pubblica finisce nei testi con cui si addestrano i modelli nuovi. Con domande e risposte già viste il voto non direbbe più niente, quindi qui ci sono solo titoli, regole e voti.

## Dati

- [risultati/voti.csv](risultati/voti.csv): voti prova per prova.
- [risultati/difficili.csv](risultati/difficili.csv): lavori difficili.
- [risultati/prestazioni.csv](risultati/prestazioni.csv): registro delle prestazioni.
- [dati.json](dati.json): tutti i numeri del sito.

Impronta delle domande di questa versione: `302cd5ca`. Due voti si confrontano quando l'impronta è la stessa.
