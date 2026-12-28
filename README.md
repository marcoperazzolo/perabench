# PeraBench

[English](README.en.md)

Quale modello di AI conviene a chi scrive in italiano, online e in casa su una Tesla P100? 181 prove su cose di tutti i giorni: messaggi dettati, progetti lunghi, codice, viaggi da pagare il meno possibile, battute da capire. Le domande sono uguali per tutti e le corregge un programma.

**[Apri il sito coi risultati](https://marcoperazzolo.github.io/perabench/)**

## Risultati

11 modelli provati. Versione 1.2 delle domande, aggiornata il 28 dicembre 2026. Voto da 0 a 100 su 50 prove, quelle che hanno fatto tutti.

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

## Su una Tesla P100

Quali modelli aperti ci stanno, quanto vanno veloci, e quanto costa farli scrivere: la corrente di casa contro il prezzo di OpenRouter. I due voti sono sulle stesse prove: in casa il modello è più compresso, quindi può perdere qualche punto.

| Modello | File | In casa | Online | Legge, token/s | Scrive, token/s | Corrente, $ al milione | OpenRouter, $ al milione |
|---|---|--:|--:|--:|--:|--:|--:|
| Qwen4 35B A3B | UD-IQ2\_S, 14,0 GB, contesto 128k | – | 97,2 | **200** | **29** | ~0,69 | 0,15 |
| Inkling 2 Mini | UD-Q3\_K\_XL, 13,6 GB, contesto 256k | – | 96,2 | – | ~30 | ~0,66 | 0,10 |
| Gemma 4 26B A4B | UD-Q3\_K\_XL, 12,9 GB, contesto 64k | – | 71,4 | – | **28** | ~0,71 | 0,19 |
| gpt-oss-20b | MXFP4, contesto 128k | – | – | – | **24** | ~0,83 | 0,13 |
| Flint 1.1 | UD-IQ3\_XXS, 14,6 GB, contesto 93k | – | – | – | ~45 | ~0,44 | gratis |
| Qwen3.6 35B A3B | UD-Q3\_K\_S, 15,4 GB, contesto 64k | – | – | – | ~40 | ~0,50 | 0,90 |
| LFM2.5-24B-A2B | UD-Q4\_K\_XL, 14,9 GB, contesto 107k | – | – | – | ~34 | ~0,58 | 0,70 |
| Qwen3.5-35B-A3B | Q3\_K\_S, 15,3 GB, contesto 73k | – | – | – | ~34 | ~0,58 | 1,00 |
| GLM 4.7 Flash | UD-Q2\_K\_XL, 11,9 GB, contesto 75k | – | – | – | ~29 | ~0,69 | 0,40 |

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
| 2026-12-26 | Qwen4 35B A3B | UD-IQ2\_S, 150 W, driver 539.41, llama.cpp b13710, solo lettura, a scheda fresca | 547 (2,0k) | – | – | – | – |
| 2026-12-25 | Qwen4 35B A3B | UD-IQ2\_S, 150 W, driver 539.41, llama.cpp b13710 | 200 (10,8k) | **29,0** | – | – | ~0,69 |
| 2026-12-25 | Qwen4 35B A3B | UD-IQ2\_S, 150 W, driver 539.41, llama.cpp b13710, con le bozze MTP, che qui non convengono | 156 (10,8k) | 26,2 | – | – | ~0,76 |
| 2026-12-25 | Qwen3.8 35B A3B | APEX-I-MiniPlus, 150 W, driver 539.41, llama.cpp | – | 38,0 | – | – | ~0,52 |
| 2026-12-25 | gpt-oss-20b | MXFP4, 150 W, driver 539.41, llama.cpp | – | 24,0 | – | – | ~0,83 |
| 2026-12-25 | Gemma 4 26B A4B | UD-Q3\_K\_XL, 150 W, driver 539.41, llama.cpp | – | 28,0 | – | – | ~0,71 |
| 2026-12-15 | Qwen3.8 35B A3B | APEX-I-MiniPlus, 150 W, driver 582.99, llama.cpp b13046, prima di cambiare driver | 597 (6,6k) | 46,4 | – | – | ~0,43 |
| 2026-12-15 | Qwen3.8 35B A3B | APEX-I-MiniPlus, 150 W, driver 539.41, llama.cpp b13046, stessa prova, col driver che serve per i giochi | 588 (6,6k) | 36,4 | – | – | ~0,55 |
| 2026-12-08 | Qwen3.8 35B A3B | APEX-I-MiniPlus, 125 W, driver 582.99, llama.cpp b13046, scheda a 1012 MHz | 534 (512), 505 (7,9k) | 40,5 | 110 | 66 | ~0,43 |
| 2026-12-08 | Qwen3.8 35B A3B | APEX-I-MiniPlus, 150 W, driver 582.99, llama.cpp b13046, dopo dieci minuti di lavoro, rallentata dal caldo | 212 (7,9k), 134 (33,3k), 106 (65,5k) | 24,5 | 66 | 80 | ~0,52 |
| 2026-12-08 | Qwen3.8 35B A3B | APEX-I-MiniPlus, 150 W, driver 582.99, llama.cpp b13046 | 622 (512) | **50,0** | 152 | 58 | ~0,45 |
| 2026-12-07 | Qwen3.8 27B | UD-Q3\_K\_XL, 125 W, driver 582.99, llama.cpp b13046, versione ufficiale, scheda a 1012 MHz | 115 (512) | **10,1** | – | 77 | ~1,91 |
| 2026-12-07 | Qwen3.8 27B | UD-Q3\_K\_XL, 125 W, driver 582.99, llama.cpp b13046, compilato per la P100, scheda a 1012 MHz | 125 (512) | 10,0 | – | 72 | ~1,93 |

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
- [risultati/prestazioni.csv](risultati/prestazioni.csv): registro delle prestazioni.
- [dati.json](dati.json): tutti i numeri del sito.

Impronta delle domande di questa versione: `302cd5ca`. Due voti si confrontano quando l'impronta è la stessa.
