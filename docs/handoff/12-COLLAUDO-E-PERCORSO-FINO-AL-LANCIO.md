# Collaudo di F3 e percorso fino al lancio

Scopo: dirti cosa fare ora per chiudere F3, cosa fare in parallelo e quando arriva ogni fase fino al lancio.

Stato al 01/12/2026:
- F3 è **in corso**. Si chiude con i tuoi esiti delle prove su dispositivo.
- Il build da provare è il round 10. Viene dalla CI sul ramo `main` (run del 22/11/2026, verde). Non usare il round 9.
- F1 resta **in corso**, con solo i compiti del proprietario di [05](05-GITHUB-E-MACCHINA-LOCALE.md).
- Il Gate 0 scade il 31/01/2027.

Fonti: [00-INDICE](00-INDICE.md), [09](09-PROVE-IMPORT-E-CHIUSURA-F3.md), [10](10-CONFRONTO-VISIVO-IMPORTA.md), [11](11-PULIZIA-PC-DI-SVILUPPO.md), [08](08-COMPITI-DELLE-FASI-FUTURE.md), [05](05-GITHUB-E-MACCHINA-LOCALE.md), [04](04-GATE-0.md), [06](06-ACQUISTI-E-MATERIALI.md), [PROVE-SU-DISPOSITIVO.md](../verifiche/PROVE-SU-DISPOSITIVO.md), [CHIUSURA-F3.md](../verifiche/CHIUSURA-F3.md), [docs/FASI.md](../FASI.md) §1, §1.2 e §10.

---

## Parte A — Collaudo di F3, passo per passo

Fai i passi in quest'ordine. Le prove restano scritte nei file indicati. Non copiarle qui.

| Passo | Cosa fai | Scadenza | Cosa blocca |
|---|---|---|---|
| 1 | Pulisci la libreria di prova sul PC di sviluppo. Segui [11](11-PULIZIA-PC-DI-SVILUPPO.md). | Prima del passo 5 | Passo 5: libreria pulita |
| 2 | Scarica i due file dalla CI di `main` (vedi sotto). | Adesso. I file restano disponibili fino al 20/02/2027 | Passi 3 e 5 |
| 3 | Installa l'app sul tablet e prepara il PC (vedi sotto). | Prima del passo 5 | Passo 5 |
| 4 | Prepara i materiali: tablet, pedale, PDF e libretti. | Tablet e pedale: adesso. Libretti: entro 17/01/2027 | Passo 5 |
| 5 | Esegui le parti 1-4 di [09](09-PROVE-IMPORT-E-CHIUSURA-F3.md). Esegui in parallelo i confronti C1-C5 di [10](10-CONFRONTO-VISIVO-IMPORTA.md). | Traccia B (parte 4, libretti): 17/01/2027. Traccia A (parti 2 e 3): 24/01/2027 | Passi 7 e 8 |
| 6 | Esegui la prova extra I-T11, se il passo 5 è finito (vedi sotto). | 24/01/2027 | Riga del passo 8 |
| 7 | Compila le sezioni 3, 4 e 5 di [CHIUSURA-F3.md](../verifiche/CHIUSURA-F3.md). | 24/01/2027 | Passo 8 |
| 8 | Incolla la riga di esito nel prompt successivo (vedi Parte E). | Appena pronto. Entro 31/01/2027 | Chiusura di F3 e round 11 |

### Passo 2 — Scaricare i file della CI di `main`

1. Apri il link: https://github.com/F1-Solution/AppCanzoniere/actions/runs/44994613635
2. Accedi a GitHub, se la pagina lo chiede.
3. Scorri la pagina fino alla sezione "Artifacts".
4. Clicca `android-debug-apk`. Il file si scarica come ZIP.
5. Clicca `windows-debug-build`. Il file si scarica come ZIP.

ATTENZIONE: non usare la pull request del round 9. Usa solo il link sopra.

### Passo 3 — Installare sul tablet e preparare il PC

Segui i passi 5-9 di "Tablet" e i passi 10-16 di "PC" nella sezione "Preparazione" di [PROVE-SU-DISPOSITIVO.md](../verifiche/PROVE-SU-DISPOSITIVO.md).

1. Disinstalla la versione precedente dell'app dal tablet. Non saltare questo passo.
2. Copia l'APK sul tablet. Apri il file e installa l'app.
3. Crea una cartella nuova sul PC. Non usare una cartella già esistente.
4. Estrai `windows-debug-build` nella cartella nuova.
5. Avvia `AppCanzoniere.MAUI.exe`.

### Passo 4 — Materiali

1. Compra o prepara il tablet Android e il pedale. Segui [06](06-ACQUISTI-E-MATERIALI.md), sezione 1.
2. Accoppia il pedale al tablet e al PC. Segui i passi 17-21 di "Preparazione".
3. Prepara i quattro file PDF. Segui i passi 25-28 di "Preparazione". I file restano fuori dal progetto e fuori da GitHub.
4. Procura i dieci libretti reali per la misura. Segui [06](06-ACQUISTI-E-MATERIALI.md), sezione 2. Scadenza: 17/01/2027.

ATTENZIONE: non copiare nessun PDF nella cartella del progetto. Non caricarlo su GitHub.

### Passo 5 — Prove con la guida e il confronto visivo

Esegui queste parti di [09](09-PROVE-IMPORT-E-CHIUSURA-F3.md):
- Parte 1: preparazione.
- Parte 2: prove sul tablet (I-T1 a I-T9).
- Parte 3: prove sul PC (W1-W7, I-W1 a I-W5).
- Parte 4: misura dei libretti (I-T10 e I-W6). Traccia B.

Esegui in parallelo i confronti C1-C5 di [10](10-CONFRONTO-VISIVO-IMPORTA.md), sul tablet e sul PC.

ATTENZIONE: nella parte 2 non eseguire I-T10. Si esegue nella parte 4.

### Passo 6 — Prova extra I-T11

I-T11 non è ancora in [PROVE-SU-DISPOSITIVO.md](../verifiche/PROVE-SU-DISPOSITIVO.md). Verifica la freccia Indietro in alto nella schermata Importa. La prova I-T8 (passi 6-8) copre solo il gesto Indietro di sistema.

Preparazione: tablet in verticale. Nella cartella "Download" ci sono la scansione e il libretto con testo (passo 28 di "Preparazione").

**Parte 1 — Durante la lettura**
1. Apri Canti → + → Da PDF.
2. Scegli la scansione. Aspetta che compaia la lettura in corso.
3. Tocca la freccia Indietro in alto a sinistra.
4. Controlla che l'app torni a Canti senza domande.
5. Controlla che l'elenco Canti non abbia canti nuovi.
6. Lascia il tablet fermo per il tempo di spegnimento dello schermo. Controlla che lo schermo si spenga.

**Parte 2 — Dopo la lettura, con canti non salvati**
7. Apri Canti → + → Da PDF. Scegli il libretto con testo.
8. Aspetta la fine della lettura. Non salvare nessun canto.
9. Tocca la freccia Indietro in alto a sinistra.
10. Controlla che compaia "Uscire dall'import?" con il numero dei canti non salvati.
11. Annulla. Controlla che i canti letti siano ancora visibili.
12. Tocca di nuovo la freccia Indietro. Scegli "Esci".
13. Controlla che l'app torni a Canti senza canti nuovi.

**Risultato atteso:** durante la lettura, Indietro annulla la lettura senza chiedere. Dopo la lettura, Indietro chiede conferma prima di perdere i canti non salvati.

**Cosa annotare:** OK o KO. Per KO, scrivi il numero del passo.

Se I-T11 è KO, scrivilo nella riga del passo 8. Non fermarti: il collaudo continua.

### Passo 7 — Scheda di chiusura

Apri [CHIUSURA-F3.md](../verifiche/CHIUSURA-F3.md).

1. Compila la sezione 3: tabelle della traccia A, dei libretti e del riepilogo.
2. Decidi i punti della sezione 4. Scrivi "confermato" o "cambiato, [la tua scelta]".
3. Compila la riga della sezione 5. Non scrivere nomi di libretti, cori o persone.

ATTENZIONE: tieni la scheda compilata fuori dal repository.

### Passo 8 — Esito nel prompt successivo

Usa il modello della Parte E. Copia la riga della sezione 5 di CHIUSURA-F3.md. Aggiungi I-T11 e il confronto visivo.

---

## Parte B — Compiti in parallelo adesso

Questi compiti non bloccano il collaudo di F3. Puoi farli mentre fai la Parte A.

| Compito | Cosa fai | Scadenza | Cosa sblocca o chiude |
|---|---|---|---|
| Proteggi `main` | Fai i passi del file [05](05-GITHUB-E-MACCHINA-LOCALE.md), sezione a). Il repository è pubblico e `main` non è protetto (verificato il 01/12/2026). | Adesso | Chiude F1. Blocca le unioni con CI rossa. |
| Gate 0 | Fai le attività del file [04](04-GATE-0.md). | 31/01/2027 (decisione scritta) | Decisione "procedo" o "mi fermo". Sblocca il resto del piano. |
| Acquisti | Compra tablet e pedale. Procura libretti, canti e calendari. Segui [06](06-ACQUISTI-E-MATERIALI.md). | Tablet e pedale: adesso. Libretti: 17/01/2027. Calendari: febbraio 2027 | Prove di F3, F6, F8, F9. |
| D10 e account | Scegli il tipo di account Play. Apri l'account Partner Center. Il nome "Accordiamo" e l'`ApplicationId` `it.accordiamo.app` sono già scelti. Aspetta l'esito del controllo dei marchi (sessione PORTFOLIO, dicembre 2026). | 28/02/2027 | F11-F15. Blocca F13. |

Scadenze del Gate 0 vicine (da [04](04-GATE-0.md), sezione 2):
- 13/12/2026: conta le ore per 4 settimane.
- 15/12/2026: installa i due concorrenti e invia la domanda neutra all'editore.
- 27/12/2026: osserva 5 Messe.
- 10/01/2027: censimento dei dispositivi.
- 17/01/2027: prova dell'import su 10 libretti.
- 20/01/2027: incontro con il commercialista.
- 24/01/2027: interviste e prova del Palco.
- 31/01/2027: decisione scritta.

---

## Parte C — Tutte le fasi fino alla fine

Dati da [docs/FASI.md](../FASI.md) §1, §1.2 e §10, calcolati il 01/12/2026 con 10 ore a settimana. Le date delle fasi sono stime [IPOTESI].

| ID | Titolo | Stato | Round restanti | Periodo o data | Cosa fai tu | Cosa blocca |
|---|---|---|---|---|---|---|
| G0 | Validazione commerciale e d'uso (Gate 0) | in corso (≈ 65 h da fare) | — | Entro 31/01/2027 | Interviste, censimento, prove import e Palco, decisione scritta | Decisione "procedo" o "mi fermo" |
| F0 | Ricognizione | completata | 0 | — | Nulla | — |
| F1 | Risanamento del repository e CI verde | in corso | 0 | Adesso | Proteggi `main`; controlla i minuti Actions; ripara la build locale | Chiusura di F1; costi CI per F5 e F13 |
| F2 | Nucleo musicale | completata | 0 | — | Nulla | — |
| F3 | Prove tecniche del Gate 0 | in corso | 1 | Traccia B 17/01/2027; traccia A 24/01/2027; chiusura 31/01/2027 | Parte A di questo file | Esiti delle prove; 10 libretti reali |
| F4 | Sistema di token, cinque temi e componenti | da iniziare | 5 | Gennaio – marzo 2027 | Scegli le icone (Phosphor o Lucide). Conferma lo stile del ritornello per tema. Prova il catalogo | Scelta delle icone |
| F5 | Prove visive automatiche in CI | da iniziare | 3 | Febbraio – marzo 2027 | Verifica minuti e runner. Apri una PR di prova che fa fallire la CI | V-09 |
| F6 | Fondamenta: persistenza, impostazioni, tre modalità, libreria | da iniziare | 6 | Febbraio – aprile 2027 | Raccogli 20-30 canti propri. Prova l'aggiornamento su tablet e PC | Temi di F4 per la UI |
| F7 | Leggio e import su Android e Windows (T1) | da iniziare | 6 | Aprile – maggio 2027. T1 entro 16/05/2027 | Prova in chiesa con poca luce. Cronometra 5 canti per piattaforma. Video del T1 | Esito della prova import (G0) |
| F8 | Scalette, repertori, condivisione, backup ed export | da iniziare | 6 | Maggio – giugno 2027 | Due dispositivi Android e il PC. Prova in parrocchia | Secondo dispositivo Android |
| F9 | Calendario liturgico | da iniziare | 6 | Giugno – luglio 2027 | Procurati il calendario ufficiale 2026-2028. Controllo di 30 giorni | Calendari ufficiali; V-11 |
| F10 | Modalità Liturgia | da iniziare | 4 | Luglio 2027 | Elenco dei momenti della Messa. Due domeniche in parrocchia | Nulla oltre le dipendenze |
| F11 | Pubblicità e consenso | da iniziare | 3 | Agosto – ottobre 2027 | Account AdMob. Prova del consenso su tablet | Account AdMob; V-01, V-02, V-06, V-07 |
| F12 | Acquisti in app: Pro e donazioni | da iniziare | 4 | Settembre – ottobre 2027 | Profili di pagamento. Acquisto di prova su Google Play | V-03, V-04, V-05 |
| F13 | Canali di rilascio: Google Play; Windows | da iniziare | 5 | Parte 1 a giugno 2027. Parte 2 da luglio a dicembre 2027 | D10. Account Play. Segreti. Almeno 12 tester per il test chiuso (luglio 2027) | D10; V-04, V-08, V-10 |
| F14 | Anteprima ai cori e pilota | da iniziare | 6 | Anteprima 12/09 – 24/10/2027. Pilota 09/01 – 20/02/2028 | Almeno 3 cori con tablet Android. Referente. Note settimanali. Parere legale | Cori e 12 tester (G0); D11; V-05 |
| F15 | Lancio: Google Play, Microsoft Store, sito | da iniziare | 3 | Gennaio – marzo 2028. Lancio entro 26/03/2028 | Testi delle schede. Dominio e pagina di donazione. Posizione fiscale. Corsi diocesani | Gate Pilota (27/02/2028); D12; V-03 |
| Riserva | Correzioni dall'anteprima, invio di prova allo store, schermate legali | — | 8 | Novembre – dicembre 2027 | Secondo le necessità delle fasi F13-F14 | Nulla. È margine |
| F16 | iPad e iOS | condizionata | 5-6 | Dopo Gate 1 (30/11/2028) | Account Apple (99 $ all'anno). Runner macOS | Gate 1; censimento con più del 40% di iPad |
| F17 | Piano Coro e licenza diocesana | condizionata | 8-10 | Dopo Gate 2 (30/04/2029) | Hosting in UE. Secondo parere legale (≈ 800 €). Contratti | Gate 2; D13; D14 |
| F18 | Nuove funzioni a pagamento | condizionata | 4-6 | Dopo F17 | Decidi il prezzo. Raccogli richieste scritte di almeno 3 cori | D15; richieste dei cori |
| F19 | Estensioni di contenuto | condizionata | 3-10 | Dopo Gate 1 | Fonti per il calendario ambrosiano, se richiesto. Scegli le estensioni | Gate 1; richieste esplicite |

Totale: 58 round restanti al 01/12/2026, più 8 di riserva. Capacità stimata: circa 70 round fino al lancio.

### Tappe

| Tappa | Data | Cosa si misura |
|---|---|---|
| Gate 0 | 31/01/2027 | Decisione scritta: procedo, o mi fermo |
| T1 (F7) | 16/05/2027 | Un canto dal PDF al leggio, su tablet e PC, con video |
| Test chiuso Play | Luglio 2027 | Almeno 12 tester per almeno 14 giorni |
| Gate Anteprima | 24/10/2027 | Anteprima ai cori dal 12/09/2027 |
| Gate Pilota | 27/02/2028 | Pilota completo dal 09/01 al 20/02/2028 |
| Lancio | Entro 26/03/2028 | Produzione su Play. Microsoft Store |
| Gate 1 | 30/11/2028 | Soglie d'uso e autofinanziamento |
| Gate 2 | 30/04/2029 | Opzione diocesana; apre F17 |
| Ripiego del lancio | Entro 24/09/2028 | Se il Gate Pilota manca soglie, o i round costano circa 6 h |

---

## Parte D — Regole che non cambiano

- Non fare commit diretti su `main`.
- Le prove su tablet e PC restano a te. L'agente non le può fare.
- Non scrivere nei documenti nomi di libretti, cori o persone. Usa codici.

---

## Parte E — Cosa scrivere nel prompt successivo

Copia questo modello. Sostituisci i valori tra parentesi.

```
Esiti delle prove di F3: [riga della sezione 5 di CHIUSURA-F3.md]. I-T11: [OK/KO]. Confronto visivo C1-C5: [OK / note]. GitHub: protezione di main [sì/no]. Avvia il round 11: chiudi F3 e prepara il piano di F4.
```

Se una prova non è stata fatta, scrivi "non fatto" al suo posto.
