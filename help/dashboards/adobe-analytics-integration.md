---
title: Integrazione di Adobe Analytics
description: Scopri come connettere Adobe Analytics con Adobe Brand Visibility per misurare l’individuazione basata sull’IA, il coinvolgimento sul sito e i risultati di business nella dashboard Traffico da referral.
feature: Referral Traffic
autotag-review: '2026-07-15T16:46:49.693Z'
TQID: 'https://experienceleague.adobe.com/H0p8HV2bf1KuKYqF1ByAF2BpGlb4YScsWDQU5mMkTRY'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
subfeature_v2:
  - id: e69d5a42-0217-4ca5-9396-a9a826a170da
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 080ca6ca28d213a151ce524f7fb4056ea0e57c9e
workflow-type: tm+mt
source-wordcount: '1175'
ht-degree: 100%
---

# Integrazione di Adobe Analytics

L’integrazione di Adobe Analytics connette Adobe Brand Visibility con i dati Adobe Analytics della tua organizzazione per consentirti di misurare in che modo l’individuazione basata sull’IA si traduce in un coinvolgimento reale sul sito web e risultati di business. Al termine del processo di integrazione, i dati saranno disponibili nella dashboard **Traffico da referral**, nella scheda **Impatto aziendale**.

Collegando i dati di analisi con gli insight sulla visibilità IA, Adobe Brand Visibility ti consente di tenere traccia di:

* Coinvolgimento dell’utente nelle pagine basate sull’intelligenza artificiale.
* Segnali di conversione associati a percorsi di individuazione IA.
* Impatto delle prestazioni delle ottimizzazioni GEO.

Questa integrazione colma il divario tra la misurazione della visibilità dell’intelligenza artificiale e l’analisi delle prestazioni aziendali. Ora i team possono vedere non solo dove compare il brand nelle risposte dell’IA, ma anche cosa succede dopo l’arrivo degli utenti.

## Disponibilità {#availability}

>[!IMPORTANT]
>
>L’integrazione di Adobe Analytics è inclusa nell’offerta di Adobe Brand Visibility a pagamento. I clienti che utilizzano la versione di prova gratuita non potranno connettere Adobe Analytics fino a quando non effettueranno l’aggiornamento a un’offerta a pagamento.

## Connettere Adobe Analytics alla dashboard Traffico da referral {#connect}

Il flusso di connessione inizia dalla dashboard [Traffico da referral](/help/dashboards/referral-traffic.md) come segue:

### Prima di iniziare {#before-you-start}

* L’integrazione di Adobe Analytics richiede l’offerta di Adobe Brand Visibility a pagamento.
* Accedi con un account Adobe con accesso ad Adobe Analytics nella stessa organizzazione IMS del sito che stai configurando.
* L’accesso al prodotto Adobe Analytics deve includere la suite di rapporti che desideri connettere.
* Per gestire la configurazione in Adobe Brand Visibility, devi disporre di un’autorizzazione.

Non devi creare un progetto Adobe Developer Console o fornire un account tecnico, un ID client o un segreto client. Adobe Brand Visibility utilizza l’accesso Adobe esistente per individuare le aziende Adobe Analytics e le suite di rapporti a cui hai già accesso.

1. Apri la dashboard [Traffico da referral](/help/dashboards/referral-traffic.md). La vista predefinita è **Insight sul traffico**.

1. Seleziona la scheda **Impatto aziendale**. Se nessun fornitore della soluzione di analisi è connesso, viene visualizzato un banner: **Connettiti per visualizzare l’impatto aziendale** con **Connetti ad Analytics**.

   ![Traffico da referral, scheda Impatto sul business con banner Connettiti per visualizzare l’impatto sul business](/help/dashboards/assets/referral-traffic-business-impact-connect.png)

1. Seleziona **Connettiti ad Analytics**, che ti indirizzerà automaticamente a **Gestione dei brand > Analytics**. Nel selettore Fornitore della soluzione di analisi, seleziona **Connetti Adobe Analytics**.

   ![Selettore fornitore della soluzione di analisi in Gestione dei brand, con Adobe Analytics, Google Analytics 4 e Customer Journey Analytics](/help/dashboards/assets/brands-management-analytics-provider-picker.png)

1. Seleziona **Connetti con Adobe Analytics**. Se richiesto, accedi con l’account Adobe con accesso all’organizzazione IMS del sito e alle suite di rapporti di Adobe Analytics.

   ![Passaggio per la connessione di Adobe Analytics con il pulsante Connettiti ad Adobe Analytics](/help/dashboards/assets/brands-management-analytics-connect.png)

1. Se, attraverso il tuo account, sono disponibili più aziende Adobe Analytics, seleziona l’azienda proprietaria della suite di rapporti desiderata, quindi seleziona **Continua**. Se è disponibile solo un’azienda idonea, Adobe Brand Visibility salta questo passaggio.

   ![Selettore azienda Adobe Analytics indicante le aziende disponibili](/help/dashboards/assets/brands-management-analytics-choose-company.png)

1. Rivedi la **suite di rapporti** e la **dimensione dell’URL della pagina** suggerite, quindi seleziona **Salva e abilita**. Nota:

   * Adobe Brand Visibility preseleziona i valori consigliati ove possibile; puoi modificare entrambe le selezioni.
   * La dimensione della **Pagina** standard è disponibile come impostazione predefinita.
   * Se scegli una suite di rapporti diversa, Adobe Brand Visibility carica le opzioni di dimensione pagina disponibili per tale suite.

   ![Schermata della revisione dimensione dell’URL della pagina con Salva e abilita](/help/dashboards/assets/brands-management-analytics-review-settings.png)

1. Dopo il salvataggio, la configurazione mostra lo stato **Connessa**. Puoi tornare alla dashboard Traffico da referral tramite **Passa alla dashboard Traffico da referral**. In **Traffico da referral** nella scheda **Impatto aziendale**, lo stato dovrebbe essere **Connesso ad Adobe Analytics**.

   ![Configurazione di Adobe Analytics che mostra lo stato Connessa, la suite di rapporti e la dimensione dell’URL della pagina](/help/dashboards/assets/brands-management-analytics-connected.png)

### Se la tua azienda o suite di rapporti non è presente {#troubleshooting}

Il flusso di connessione riflette l’accesso Adobe Analytics esistente dell’utente connesso e non assegna accessi aggiuntivi.

* Conferma di aver effettuato l’accesso con l’account Adobe e l’organizzazione IMS corretti.
* Chiedi a un amministratore di prodotto o di sistema di Adobe Analytics di verificare l’assegnazione del prodotto, le autorizzazioni per il profilo del prodotto e l’accesso alla suite di rapporti.
* Dopo le modifiche all’accesso, esci e accedi di nuovo se necessario, quindi seleziona nuovamente **Connetti con Adobe Analytics**.

### Dopo la connessione {#after-connect}

* Adobe Brand Visibility esegue la retrocompilazione delle **ultime quattro settimane di calendario complete** e della **settimana di calendario corrente fino a oggi**.
* Dopo la retrocompilazione, i dati vengono aggiornati **ogni giorno** con un richiamo del **giorno precedente intero**.

>[!NOTE]
>
>Il completamento della retrocompilazione potrebbe richiedere un paio d’ore.

## Scoprire l’impatto sul business in azione

La visibilità IA è solo una parte della storia. Per comprendere se le attività di ottimizzazione stanno generando risultati per il tuo business, devi sapere cosa accade dopo che i visitatori arrivano sul tuo sito.

Questo video presenta la vista **Impatto sul business**, che combina Adobe Brand Visibility con Adobe Analytics per mostrare come il traffico basato sull’IA si traduce in coinvolgimento, conversioni ed entrate, aiutandoti a misurare il vero valore della tua presenza IA.

>[!VIDEO](https://video.tv.adobe.com/v/3492511/?captions=ita&learn=on){transcript=true}

## Come funziona {#how-it-works}

### Configurazione

Durante la configurazione, puoi definire la suite di rapporti e la dimensione di pagina che Adobe Brand Visibility utilizzerà per l’acquisizione dei dati di Adobe Analytics. La dimensione pagina può essere la mappatura `variables/page` standard o una `eVar` personalizzata, a seconda della suite di rapporti.

### Come viene identificato il traffico LLM

Il traffico originato da LLM viene identificato utilizzando il [Tipo di referrer - Strumenti di IA conversazionale](https://experienceleague.adobe.com/it/docs/analytics/components/dimensions/referrer-type#conversational-ai-tools) di Adobe Analytics.

### Dati acquisiti {#data-ingested}

Adobe Brand Visibility acquisisce i dati seguenti:

**Dimensioni**

* Dominio referrer
* Tipo di referrer
* Paese
* Tipo di dispositivo
* Dimensione pagina selezionata

**Metriche**

* Visualizzazioni pagina
* Visite
* Visitatori
* Ingressi
* Uscite
* Mancati recapiti
* Visite a pagina singola
* Tempo trascorso
* Carrelli
* Aggiunte al carrello
* Rimozioni dal carrello
* Visualizzazioni carrello
* Pagamenti
* Ordini
* Ricavi
* Unità

### Utilizzo di questi dati da parte di Adobe Brand Visibility

Questo set di dati alimenta le informazioni di Adobe Brand Visibility per:

* Prestazioni del traffico LLM a livello di pagina.
* Prestazioni del referrer tra le origini LLM.
* Tendenze regionali e a livello di dispositivo.
* Risultati commerciali a valle.

## Domande frequenti {#faq}

D: L’integrazione di Adobe Analytics è disponibile nella versione di prova?

No. L’integrazione è disponibile solo per i clienti con un abbonamento a pagamento ad Adobe Brand Visibility.

D. Quali dati vengono raccolti o memorizzati?

Consulta il capitolo [Dati acquisiti](#data-ingested) qui sopra. Adobe Brand Visibility utilizza metriche aggregate provenienti dalle API di Adobe Analytics autorizzate dalla tua organizzazione, non con i dati non elaborati a livello di hit.

D. Come vengono acquisiti i dati?

La tua organizzazione autorizza Adobe Brand Visibility a eseguire query sulle API di Adobe Analytics. Il traffico da referral allineato alle origini LLM viene utilizzato tramite tali API.

D: Con quale frequenza vengono aggiornati i dati?

I dati vengono aggiornati **ogni giorno** (l’intero giorno precedente al completamento della retrocompilazione).

D: I dati non elaborati a livello di hit vengono archiviati in Adobe Brand Visibility?

No. Solo le metriche **aggregate** vengono utilizzate per comprendere i pattern e le tendenze del traffico.

D: Vengono memorizzati URL completi, stringhe di query o contenuti della pagina?

È possibile che vengano acquisiti gli URL completi utilizzati per la dimensione pagina selezionata; le stringhe di query e il contenuto della pagina non vengono acquisiti per questa integrazione.

D: Gli identificativi degli utenti (ECID, indirizzo IP, ID cookie) vengono memorizzati?

No.

D: Per quanto tempo vengono conservati i dati?

I criteri di conservazione possono cambiare. Attualmente, i dati vengono memorizzati a tempo indefinito.

D: I dati sono crittografati in transito e a riposo?

Attualmente, i dati vengono crittografati in transito e non a riposo. Questo aspetto potrebbe cambiare negli aggiornamenti futuri.

D: I dati storici vengono retrocompilati?

Sì. Dopo una configurazione corretta, vengono retrocompilate le ultime quattro settimane di calendario intere e la settimana di calendario corrente. Consulta anche [Dopo la connessione](#after-connect).
