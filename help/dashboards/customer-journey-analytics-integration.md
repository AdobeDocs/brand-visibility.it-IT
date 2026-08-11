---
title: Integrazione Customer Journey Analytics
description: Scopri come collegare Customer Journey Analytics (CJA) a Adobe Brand Visibility per misurare l’individuazione basata sull’intelligenza artificiale, il coinvolgimento sul sito e i risultati di business nel dashboard di Traffico da referral.
feature: Referral Traffic
source-git-commit: 5fbf99d1003739eb239cd7ad725c858ba5d7c853
workflow-type: tm+mt
source-wordcount: '1534'
ht-degree: 9%

---


# Integrazione Customer Journey Analytics

L’integrazione di Customer Journey Analytics (CJA) collega Adobe Brand Visibility con i dati CJA della tua organizzazione, in modo da poter misurare in che modo il rilevamento basato sull’intelligenza artificiale si traduce in un coinvolgimento reale del sito web, conversioni e risultati di business. Una volta configurata l&#39;integrazione, i dati saranno disponibili nel dashboard **Traffico da referral** nella scheda **Impatto aziendale**.

Connettendo CJA, puoi comprendere:

* Coinvolgimento sulle pagine raggiunte dalle piattaforme AI.
* Tendenze di traffico e conversione associate ai riferimenti di IA.
* Ricavi e risultati di e-commerce, quando tali campi sono disponibili nella visualizzazione dati selezionata.
* L’impatto a valle del lavoro di ottimizzazione della visibilità GEO e AI.

## Disponibilità {#availability}

L’integrazione CJA è disponibile dopo che è stata abilitata per la tua organizzazione. Se disponibile, **Customer Journey Analytics** viene visualizzato insieme ad Adobe Analytics e GA4 nel selettore del provider di analisi in **Gestione marchi > Analytics**.

L&#39;accesso a CJA è separato dall&#39;accesso a Adobe Brand Visibility. L’utente Adobe connesso deve disporre di un diritto CJA attivo e dell’accesso alla visualizzazione dati richiesta nella stessa organizzazione IMS del sito Adobe Brand Visibility selezionato.

## Prima di iniziare {#before-you-begin}

Per completare la connessione, è necessario:

* Un Adobe ID con accesso Customer Journey Analytics attivo.
* Accedere alla visualizzazione dati di CJA che si desidera connettere.
* Accedi alla stessa organizzazione IMS del sito Adobe Brand Visibility selezionato.
* Autorizzazione per gestire la configurazione in Adobe Brand Visibility (altrimenti la configurazione è visibile ma le relative azioni sono disabilitate).

**non** è necessario creare un progetto Adobe Developer Console, configurare una credenziale server-to-server, fornire un account tecnico o immettere un ID client o un segreto client. Adobe Brand Visibility utilizza l’accesso Adobe esistente per scoprire le visualizzazioni dati di CJA a cui hai già accesso; non è necessaria alcuna finestra OAuth separata né un round trip di consenso.

## Connettere Customer Journey Analytics al dashboard del Traffico da referral {#connect}

Il flusso di connessione inizia dalla dashboard [Traffico da referral](/help/dashboards/referral-traffic.md) come segue:

1. Apri **Traffico da referral** in Adobe Brand Visibility. La vista predefinita è **Insight sul traffico**.

1. Seleziona la scheda **Impatto aziendale**. Se nessun fornitore della soluzione di analisi è connesso, viene visualizzato un banner: **Connettiti per visualizzare l’impatto aziendale** con **Connetti ad Analytics**.

   ![Traffico da referral, scheda Impatto aziendale con Connessione per visualizzare il banner Impatto aziendale](/help/dashboards/assets/referral-traffic-business-impact-connect.png)

1. Seleziona **Connetti ad Analytics**, che ti indirizzerà automaticamente a **Gestione marchi > Analytics**. Nel selettore del provider Analytics, seleziona **Connetti Customer Journey Analytics**.

   ![Selettore provider di Analytics in Gestione marchi, con Adobe Analytics, Google Analytics 4 e Customer Journey Analytics](/help/dashboards/assets/brands-management-analytics-provider-picker.png)

1. Se richiesto, seleziona **Accedi** e autentica con l&#39;Adobe ID che dispone dell&#39;accesso a CJA nell&#39;organizzazione IMS del sito, quindi seleziona **Connetti**. Adobe Brand Visibility rileva le visualizzazioni dati di CJA disponibili tramite l’accesso Adobe esistente e le raggruppa per connessione CJA quando tali informazioni sono disponibili.

   ![Passaggio di connessione Customer Journey Analytics con il pulsante Connetti](/help/dashboards/assets/brands-management-cja-connect.png)

1. Rivedi la **Visualizzazione dati** suggerita. Adobe Brand Visibility preseleziona una visualizzazione dati consigliata quando possibile; puoi selezionarne una diversa.

   ![Selezione visualizzazione dati raggruppata per connessione CJA](/help/dashboards/assets/brands-management-cja-select-data-view.png)

1. Rivedi il **Mapping campi** suggerito. Gli ID dei componenti di CJA variano a seconda della visualizzazione dati, pertanto Adobe Brand Visibility mappa le dimensioni e le metriche della visualizzazione dati selezionata in base ai campi utilizzati da Business Impact. Conferma ogni mappatura richiesta:

   * Dimensioni richieste: **URL pagina**, **Dominio di riferimento**, **Paese** e **Tipo dispositivo**.
   * Metriche richieste: **Visualizzazioni pagina**, **Visite** e **Visitatori**.
   * Facoltativamente, includere campi aggiuntivi disponibili nella visualizzazione dati, ad esempio Ricavi, Ordini, Unità, Carrelli, Pagamenti, Tempo trascorso, Entrate, Uscite e Rimbalzi.

   ![Mappatura campo obbligatoria tra i campi di impatto aziendale e i componenti di CJA](/help/dashboards/assets/brands-management-cja-review-required-mapping.png)

1. Seleziona **Salva e abilita**. Dopo il salvataggio, nella configurazione viene visualizzato lo stato **Connesso**. Seleziona **Vai al dashboard del Traffico da referral** per tornare a **Traffico da referral > Impatto aziendale**.

   ![Configurazione di Adobe Brand Visibility che mostra lo stato Connesso per Customer Journey Analytics](/help/dashboards/assets/brands-management-cja-connected.png)

>[!NOTE]
>
>Le visualizzazioni dati e le mappature dei campi consigliate sono consigliate. Rivedili prima di salvarli, soprattutto quando la visualizzazione dati utilizza nomi di componenti XDM personalizzati.

### Dopo la connessione {#after-connect}

* Alla prima attivazione, Adobe Brand Visibility esegue il backfill delle **ultime quattro settimane di calendario complete** e della **settimana di calendario corrente fino al giorno precedente**.
* Dopo la retrocompilazione, i dati vengono aggiornati **ogni giorno** con un richiamo del **giorno precedente intero**.
* Quando viene aggiornata una configurazione di CJA esistente (ad esempio, per modificare la visualizzazione dati), Adobe Brand Visibility aggiorna la settimana del calendario corrente conservando le settimane storiche caricate in precedenza.

>[!NOTE]
>
>La compilazione iniziale potrebbe richiedere un paio d’ore. Il dashboard Impatto aziendale inizia a popolarsi progressivamente con l’arrivo dei dati; non è richiesta alcuna azione durante l’esecuzione della retrocompilazione.

## Come funziona {#how-it-works}

### Modello di connessione

La connessione utilizza l’accesso Adobe IMS esistente per confermare l’accesso CJA attivo nell’organizzazione IMS del sito selezionato e per individuare le visualizzazioni dati che sono idonee a utilizzare. Le credenziali gestite da Adobe eseguono le letture API CJA pianificate sul backend di Adobe Brand Visibility; non crei o invii mai le credenziali e il token di accesso Adobe non viene mantenuto nella pianificazione dell’acquisizione. La connessione non concede il nuovo accesso a CJA, ma espone solo le visualizzazioni dati già disponibili.

### Visualizzazione dati e mappatura campi

Le visualizzazioni dati di CJA possono esporre lo stesso concetto aziendale in ID di componenti XDM diversi, pertanto Adobe Brand Visibility consiglia di effettuare una mappatura dai componenti della visualizzazione dati selezionata a uno schema di impatto aziendale stabile durante la configurazione. Le mappature richieste devono essere confermate prima di poter abilitare l’integrazione.

| Campo Impatto aziendale | Componente CJA selezionato durante la configurazione |
| --- | --- |
| URL pagina | Dimension contenente l’URL della pagina o l’identificatore della pagina |
| Dominio di riferimento | Dimension contenente l’host o il dominio di riferimento |
| Paese | Dimension contenente il paese del visitatore |
| Tipo di dispositivo | Dimension contenente la categoria o il tipo di dispositivo |
| Visualizzazioni pagina | Metrica che rappresenta le visualizzazioni di pagina |
| Visite | Metrica che rappresenta visite o sessioni |
| Visitatori | Metrica che rappresenta i visitatori |

I mapping facoltativi (Ricavi, Ordini, Unità, Carrelli, Pagamenti, Tempo trascorso, Entrate, Uscite, Rimbalzi e campi simili) sono inclusi solo se attivati e disponibili nella visualizzazione dati selezionata.

### Come viene identificato il traffico LLM

Adobe Brand Visibility utilizza la dimensione **Dominio di riferimento** mappato per identificare il traffico dalle piattaforme AI supportate. A differenza dell’integrazione di Adobe Analytics, questo flusso non dipende dalla classificazione del tipo Referrer di Adobe Analytics. L’elenco dei domini di riferimento supportati è gestito da Adobe e può espandersi nel tempo.

### Dati acquisiti {#data-ingested}

Ogni pull pianificato recupera i dati dei rapporti CJA aggregati per la mappatura dei campi configurata.

**Dimensioni richieste**

* Dimensione URL pagina selezionata
* Dominio di riferimento
* Paese
* Tipo di dispositivo

**Metriche richieste**

* Visualizzazioni pagina
* Visite
* Visitatori

**Metriche facoltative, se mappate e abilitate**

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

La disponibilità del campo dipende dalla visualizzazione dati di CJA selezionata. Un campo facoltativo non mappato non viene mai richiesto da CJA.

### Utilizzo dei dati in Adobe Brand Visibility

Questo set di dati fornisce approfondimenti sull’impatto aziendale per:

* Prestazioni di riferimento LLM a livello di pagina.
* Prestazioni del referente tra origini AI.
* Tendenze relative a paese e dispositivo.
* Risultati di coinvolgimento e commerce, quando questi campi sono mappati.
* Tendenze del traffico giornaliero e settimanale.

## Domande frequenti {#faq}

D: È necessario un account tecnico, un ID client o un segreto client?

No. Utilizza l’accesso Adobe esistente. Adobe Brand Visibility gestisce le credenziali utilizzate per le letture API pianificate di CJA.

D: La connessione apre una finestra OAuth separata?

No. L’onboarding di CJA utilizza la sessione Adobe già attiva in Adobe Brand Visibility.

D: Perché Customer Journey Analytics non è presente nel selettore dei fornitori?

L’integrazione deve essere abilitata per la tua organizzazione. Se dovesse essere disponibile ma non viene visualizzato, contatta il rappresentante Adobe o il team di supporto.

D: Perché manca la visualizzazione dati?

Verifica che l’Adobe ID con accesso abbia accesso attivo a CJA, che la visualizzazione dati appartenga alla stessa organizzazione IMS del sito Adobe Brand Visibility selezionato e che tu possa accedere a tale visualizzazione dati direttamente in CJA. Dopo le modifiche di accesso, disconnettiti e accedi di nuovo se necessario, quindi seleziona di nuovo **Connetti**.

D: Perché Save &amp; Enable è disabilitato?

Ogni dimensione e metrica richiesta deve disporre di una mappatura e devi disporre dell’autorizzazione per gestire la configurazione in Adobe Brand Visibility.

D: Posso cambiare la mappatura dei campi suggerita?

Sì. I suggerimenti sono precompilati per comodità: seleziona un componente CJA compatibile diverso per qualsiasi campo prima di salvarlo. I campi obbligatori non possono essere omessi; i campi facoltativi possono essere abilitati o disabilitati.

D. Quali dati vengono raccolti o memorizzati?

Vedi [Dati acquisiti](#data-ingested) sopra. Adobe Brand Visibility recupera i risultati dei rapporti aggregati di CJA per le dimensioni e le metriche selezionate durante l’installazione, ma non richiede righe non elaborate a livello di evento tramite questa integrazione.

D: Gli identificatori utente sono acquisiti?

No. Adobe Brand Visibility non richiede l’ECID, l’indirizzo IP, l’ID cookie o l’ID dispositivo tramite questa integrazione.

D: vengono acquisiti URL completi, stringhe di query o contenuto di pagina?

Il valore restituito per la dimensione URL pagina selezionata dipende dalla configurazione della visualizzazione dati di CJA e può contenere un URL completo, un percorso, un nome pagina o un altro identificatore pagina. Il contenuto della pagina stesso non viene mai acquisito.

D: Con quale frequenza vengono aggiornati i dati?

I dati vengono aggiornati **ogni giorno** (l’intero giorno precedente al completamento della retrocompilazione).

D: I dati storici vengono retrocompilati?

Sì. La prima impostazione esegue il backfill delle ultime quattro settimane di calendario complete e della settimana di calendario corrente fino al giorno precedente. Consulta anche [Dopo la connessione](#after-connect).

D: Posso cambiare la visualizzazione dati in un secondo momento?

Sì. Seleziona **Riconfigura** dal riepilogo connesso, scegli una visualizzazione dati diversa, rivedi la mappatura dei campi e salva di nuovo.
