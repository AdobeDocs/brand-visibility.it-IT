---
title: Integrazione con Google Analytics
description: Scopri come connettere Google Analytics 4 con Adobe Brand Visibility per misurare l’individuazione basata sull’IA, il coinvolgimento sul sito e i risultati di business nella dashboard Traffico da referral.
feature: Referral Traffic
autotag-review: '2026-07-15T17:51:53.586Z'
TQID: 'https://experienceleague.adobe.com/SvWn3W6hpVsWNzfWdJFvPs94lwlKX4ufjjcXKM-6xIc'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
subfeature_v2:
  - id: f5a6cbd1-8a9a-4c79-a6db-ba46537f516e
    internal-label: Integrations
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: '1205'
ht-degree: 100%
---

# Integrazione con Google Analytics

L’integrazione Google Analytics 4 (GA4) connette Adobe Brand Visibility con i dati di GA4 della tua organizzazione per consentirti di misurare in che modo l’individuazione basata sull’IA su piattaforme quali ChatGPT, Gemini, Copilot, Claude e Perplexity si traduce in valori effettivi a livello di coinvolgimento sul sito web e risultati di business. Dopo aver connesso una proprietà di GA4, Adobe Brand Visibility recupera le metriche di traffico da referral, coinvolgimento e conversione che GA4 attribuisce a tali origini e le inserisce nella dashboard **Traffico da referral** nella scheda **Impatto sul business**.

>[!IMPORTANT]
>
>L’integrazione GA4 è inclusa nell’offerta a pagamento di Adobe Brand Visibility. I clienti che utilizzano la versione di prova gratuita non potranno connettere GA4 fino a quando non effettueranno l’aggiornamento a un’offerta a pagamento.

## Prima di iniziare {#before-you-begin}

Per completare la connessione è necessario:

* Un account Google con almeno l’accesso **Visualizzatore** alla proprietà GA4 da connettere. L’accesso a livello di proprietà viene gestito in Google Analytics in **Amministratore > Gestione dell’accesso alla proprietà**.
* L’autorizzazione per gestire la configurazione in Adobe Brand Visibility (altrimenti il pulsante Connetti è visibile ma disabilitato).
* Un browser che consente pop-up dall’origine Adobe Brand Visibility. Il passaggio di accesso a Google si apre in una nuova scheda.

**Non** devi creare un progetto Google Cloud, generare un account di servizio, caricare una chiave JSON o inserire un ID proprietà. Adobe Brand Visibility gestisce la connessione tramite la schermata di consenso OAuth standard di Google.

## Connettere GA4 alla dashboard Traffico da referral {#connect}

Il flusso di connessione inizia dalla dashboard [Traffico da referral](/help/dashboards/referral-traffic.md) come segue:

1. Apri **Traffico da referral** in Adobe Brand Visibility.

1. Seleziona la scheda **Impatto sul business**.

   ![Traffico da referral, scheda Impatto sul business con banner Connettiti per visualizzare l’impatto sul business](/help/dashboards/assets/referral-traffic-business-impact-connect.png)

1. Seleziona **Connettiti ad Analytics**, che ti indirizzerà automaticamente a **Gestione dei brand > Analytics**. Nel selettore dei fornitori di soluzioni di analisi, seleziona **Connetti Google Analytics 4**.

   ![Selettore fornitore della soluzione di analisi in Gestione dei brand, con Adobe Analytics, Google Analytics 4 e Customer Journey Analytics](/help/dashboards/assets/brands-management-analytics-provider-picker.png)

1. Seleziona **Connetti account**. Si apre una nuova scheda del browser con visualizzata la schermata di accesso di Google.

1. Accedi con l’account Google che dispone dell’accesso alla proprietà GA4 da connettere. Approva l’autorizzazione `See and download your Google Analytics data` (ambito `analytics.readonly`) quando richiesto da Google.

1. Google ti riporta a Adobe Brand Visibilityr, che elenca le proprietà di GA4 a cui il tuo account può accedere. Seleziona la proprietà da connettere e inviare.

1. Torna alla scheda Adobe Brand Visibility. La scheda Analytics rileva automaticamente la connessione completata e la scheda GA4 mostra lo stato **Connesso**.

### Dopo la connessione {#after-connect}

Una volta connesso GA4 a Adobe Brand Visibility, si verifica quanto segue:

* Adobe Brand Visibility esegue una retrocompilazione delle **ultime quattro settimane di calendario intere** e della **settimana di calendario corrente fino alla data attuale**.
* Dopo la retrocompilazione, i dati vengono aggiornati **ogni giorno** con un richiamo del **giorno precedente intero**.

>[!NOTE]
>
>Il completamento della retrocompilazione potrebbe richiedere un paio d’ore. La dashboard Impatto sul business inizia a essere popolata progressivamente con l’arrivo dei dati; durante l’esecuzione della retrocompilazione non è richiesta alcuna azione da parte tua.

Se ti riconnetti, ad esempio, per cambiare l’account Google o la proprietà GA4, viene retrocompilata solo la settimana corrente del calendario, mentre le settimane precedenti già caricate vengono mantenute.

## Come funziona {#how-it-works}

### Modello di connessione

L’integrazione utilizza il flusso standard Google OAuth 2.0 delegato dall’utente. Adobe Brand Visibility memorizza un token di aggiornamento con ambito nella proprietà di GA4 selezionata; tale token consente a Adobe Brand Visibility di chiamare l’API dei dati di GA4 per tuo conto (con accesso in sola lettura) fino a quando non lo revochi dall’account Google.

### Come viene identificato il traffico LLM

Adobe Brand Visibility richiede a GA4 solo le sessioni che la stessa GA4 attribuisce a una piattaforma LLM. Ad oggi, si tratta di sessioni il cui `sessionSourceMedium` corrisponde a uno tra `chatgpt`, `gemini.google.com`, `copilot.microsoft.com`, `claude` o `perplexity`. L’elenco delle origini LLM supportate è gestito da Adobe e può espandersi nel tempo.

### Dati acquisiti {#data-ingested}

Ciascun richiamo giornaliero recupera un rapporto aggregato contenente quanto segue:

**Dimensioni**

| Dimensione GA4 | Cosa rappresenta |
| --- | --- |
| `date` | Il giorno in cui si è verificata la sessione. |
| `landingPage` | La prima pagina che il visitatore ha visto sul tuo sito. |
| `countryId` | Il paese del visitatore, come determinato dalla geolocalizzazione IP di GA4. |
| `deviceCategory` | Dispositivo mobile/desktop/tablet. |
| `sessionSourceMedium` | L’origine/supporto LLM attribuito da GA4. |

**Metriche**

| Metrica GA4 | Cosa rappresenta |
| --- | --- |
| `sessions` | Numero di sessioni nel bucket. |
| `screenPageViews` | Visualizzazioni pagina nel bucket. |
| `bounceRate` | Frazione di sessioni non recapitate. |
| `totalPurchasers` | Acquirenti distinti (se l’e-commerce è configurato in GA4). |
| `transactions` | Numero di transazioni (se è configurato l’e-commerce). |
| `purchaseRevenue` | Ricavi da acquisti (USD). |
| `totalRevenue` | Ricavi totali (USD). |

### Utilizzo di questi dati da parte di Adobe Brand Visibility

Adobe Brand Visibility utilizza questi dati per popolare le prestazioni a livello di pagina della dashboard Impatto sul business, i raggruppamenti delle origini, le suddivisioni per Paese e dispositivo e le tendenze temporali. Nessun dato viene utilizzato per addestrare modelli o condiviso al di fuori del tenant.

### Cosa non viene acquisito

Nessun identificativo utente (ID client Google, indirizzo IP, ID dispositivo), nessuna riga a livello di sessione, nessuna riga a livello di evento, nessuna dimensione o metrica personalizzata oltre a quelle elencate in precedenza e nessuna definizione di pubblico o segmento GA4.

## Domande frequenti {#faq}

D. L’integrazione di GA4 è disponibile nella versione di prova?

No. L’integrazione è disponibile solo per i clienti con un abbonamento a pagamento ad Adobe Brand Visibility.

D. È necessario creare un account di progetto o di servizio su Google Cloud?

No. La connessione è un accesso standard a Google. Adobe Brand Visibility gestisce il client Google OAuth sul lato Adobe; è sufficiente un account Google con accesso Visualizzatore sulla proprietà di GA4.

D. Quali dati vengono raccolti o memorizzati?

Adobe Brand Visibility utilizza metriche aggregate provenienti dalle API dei dati di GA4 autorizzate dalla tua organizzazione, e non dati non elaborati a livello di evento.

D. Come vengono acquisiti i dati?

La tua organizzazione autorizza Adobe Brand Visibility a eseguire query sull’API dei dati di GA4 per la proprietà selezionata. Tramite tali API viene utilizzato il traffico da referral allineato alle origini LLM.

D: Con quale frequenza vengono aggiornati i dati?

I dati vengono aggiornati **ogni giorno** (l’intero giorno precedente al completamento della retrocompilazione).

D: I dati non elaborati a livello di evento vengono memorizzati in Adobe Brand Visibility?

No. Solo le metriche **aggregate** vengono utilizzate per comprendere i pattern e le tendenze del traffico.

D: Vengono memorizzati URL completi, stringhe di query o contenuti della pagina?

I percorsi delle pagine di destinazione vengono acquisiti come parte del rapporto standard; le stringhe di query e il contenuto della pagina non vengono acquisiti per questa integrazione.

D. Gli identificativi degli utente (ID client Google, indirizzo IP, ID dispositivo) vengono memorizzati?

No.

D: Per quanto tempo vengono conservati i dati?

Attualmente, i dati vengono memorizzati a tempo indefinito.

D: I dati sono crittografati in transito e a riposo?

Attualmente, i dati vengono crittografati in transito e non a riposo. Questo aspetto potrebbe cambiare negli aggiornamenti futuri.

D: I dati storici vengono retrocompilati?

Sì. Dopo una configurazione corretta, vengono retrocompilate le ultime quattro settimane di calendario intere e la settimana di calendario corrente. Consulta anche [Dopo la connessione](#after-connect).

D. Posso disconnettere o revocare l’accesso?

Sì, in qualsiasi momento. Puoi riconnetterti a un account o a una proprietà diversa dalla scheda GA4 in Adobe Brand Visibility oppure revocare completamente l’accesso a Adobe Brand Visibility dall’account Google all’indirizzo [https://myaccount.google.com/permissions](https://myaccount.google.com/permissions). La revoca dell’accesso interrompe il recupero di nuovi dati; i dati aggregati precedentemente acquisiti rimangono all’interno di Adobe Brand Visibility.

D. La mia proprietà GA4 è connessa ma l’impatto sul business è vuoto. Perché?

Adobe Brand Visibility richiama solo le sessioni che lo stesso GA4 attribuisce a un’origine/mezzo LLM supportato (ad oggi: ChatGPT, Gemini, Copilot, Claude, Perplexity). Se la proprietà GA4 non ha ancora registrato le sessioni di referral da nessuna di queste origini nella finestra temporale mostrata, la dashboard risulterà vuota anche se la connessione è integra.
