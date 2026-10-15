---
title: Ottimizzazione nella rete edge
description: Scopri come implementare le ottimizzazioni in Adobe Brand Visibility all’edge della rete CDN senza la necessità di apportare modifiche a livello di authoring.
feature: Opportunities
autotag-review: '2026-07-15T18:10:00.249Z'
TQID: 'https://experienceleague.adobe.com/nRq5punuSnNb4XXIJzkO1NGF66tsyN1rdt-O9dd8tmU'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
  - id: ef4e63f5-cb4d-462d-bf9a-1f617edf2a3a
    internal-label: Optimize at edge
subfeature_v2:
  - id: bbfc1b77-44c5-4fe8-b65f-ec160fe0d021
    internal-label: Content optimization
  - id: a6256a78-8814-462c-9627-86699b39cee1
    internal-label: Commerce
  - id: e0ec491f-fe51-42b6-801c-1c0dfcc0e64f
    internal-label: Technical GEO
  - id: fe92ae96-fc87-4fea-96a0-adc06310d4f4
    internal-label: Offsite
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: e9001ce2-5245-4a8e-8601-dd958009072f
    internal-label: Web experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 5fccad27de627c8685a0cfe51de3ce78205ab8e2
workflow-type: tm+mt
source-wordcount: '3288'
ht-degree: 100%
---

# Ottimizzazione nella rete edge

Questa pagina fornisce una panoramica dettagliata su come applicare le ottimizzazioni al livello edge della rete CDN senza alcuna modifica all’authoring. Descrive il processo di onboarding, le opportunità di ottimizzazione disponibili e la procedura di ottimizzazione automatica nella rete edge.

## Che cos’è l’ottimizzazione nella rete edge?

L’ottimizzazione nella rete edge è una funzionalità di implementazione basata sulla rete edge in Adobe Brand Visibility che fornisce modifiche specifiche per l’IA agli agenti utente degli LLM. Nel contesto corrente, “edge” indica che l’ottimizzazione viene applicata a livello della CDN. Poiché distribuisce le ottimizzazioni a livello della CDN, non sono necessarie modifiche di authoring nel Sistema di gestione dei contenuti (CMS), lasciando invariato il CMS di origine. Questa separazione ti consente di migliorare la visibilità degli LLM senza modificare i flussi di lavoro di pubblicazione esistenti. Si rivolge solo al traffico da IA agentica e non influisce né sugli utenti né sui bot SEO. Quando Adobe Brand Visibility rileva opportunità per ottimizzare una pagina, gli utenti possono implementare correzioni direttamente all’edge della rete CDN.

L’ottimizzazione nella rete edge rappresenta un’alternativa più veloce e più snella alle correzioni tradizionali che richiedono attività tecniche complesse. Come accennato, una volta completata la configurazione una tantum, non dovrai apportare modifiche alle piattaforme né eseguire lunghi cicli di sviluppo per applicare i cambiamenti. Puoi pubblicare miglioramenti in pochi minuti senza richiedere il coinvolgimento degli sviluppatori. È una soluzione senza codice per ottimizzare il tuo sito web per gli agenti IA.

L’ottimizzazione nella rete edge è progettata per gli utenti business nei team di marketing e responsabili della SEO, dei contenuti e delle strategie digitali. Può consentite agli utenti business di completare l’intero percorso all’interno di Adobe Brand Visibility, per identificare le opportunità, comprendere i suggerimenti e implementare facilmente le correzioni. Con l’ottimizzazione nella rete edge, gli utenti possono visualizzare in anteprima le modifiche, implentarle rapidamente al livello edge della rete CDN e verificare che le ottimizzazioni siano live. Le prestazioni possono essere tracciate nell’ecosistema di Adobe Brand Visibility.

### Vantaggi principali

* **Distribuzione solo con IA:** fornisce HTML ottimizzato solo agli agenti IA, senza alcun impatto sui visitatori o sui bot SEO.
* **Cicli più veloci:** pubblica le modifiche in pochi minuti anziché settimane. Non sono necessarie modifiche alla piattaforma o lunghi cicli di progettazione.
* **Reversibile:** supportata da una funzionalità di rollback con un solo clic in grado di ripristinare la pagina in pochi minuti.
* **Nessun impatto sulle prestazioni:** le ottimizzazioni basate su rete edge e la memorizzazione in cache non influiscono sulla latenza del sito.
* **Indipendente da CDN e CMS:** funziona con qualsiasi configurazione CDN e front-end indipendentemente dal sistema di gestione dei contenuti.

### Quali opportunità sono supportate con l’ottimizzazione nella rete edge?

Con l’ottimizzazione nella rete edge, sono supportate le opportunità che possono migliorare l’esperienza da IA agentica sul web. Ulteriori informazioni su ciascuna opportunità sono disponibili sia nella pagina della [Dashboard Opportunità](/help/dashboards/opportunities-overview.md) che nella sezione Opportunità della pagina corrente.

## Onboarding

<!--You should reach out to either your Adobe account team or the FDE team to start the onboarding process. Your IT or CDN team is also required to complete the pre-requisites and setup process. Additionally, you can also contact `llmo-at-edge@adobe.com` for further onboarding assistance.-->

Inizia il processo di onboarding nel tuo account Adobe Brand Visibility:

1. Passa a **Gestione dei brand**.

   ![Gestione dei brand: inoltro del registro CDN](/help/assets/brand-centric-experience/brands-management-cdn.png)

1. Fai clic sull’etichetta **CDN** e completa la configurazione.
1. I clienti Fastly gestiti da AEM Cloud Service possono configurare l’indirizzamento in autonomia direttamente dall’interfaccia utente di Adobe Brand Visibility. Per i clienti che utilizzano altri provider CDN, il team IT/CDN deve completare la configurazione e i prerequisiti richiesti. Per ulteriori informazioni, consulta anche le guide CDN di esempio fornite di seguito.

>[!NOTE]
>Fai riferimento alle guide dettagliate riportate di seguito che descrivono l’intero flusso di onboarding. In caso di problemi che non possono essere risolti consultando queste guide, puoi contattare `abv-at-edge@adobe.com`.

Requisiti per il team IT/CDN:

* Aggiungi l’agente utente `*AdobeEdgeOptimize/1.0*` all’elenco Consentiti nel file robots.txt del sito o nelle regole di gestione del traffico da bot.
* Assicurati che le pagine non siano bloccate a livello di dominio o CDN.
* Aggiungere le regole di indirizzamento per l’ottimizzazione nella rete edge nella CDN.
* Se la rete CDN dispone di regole per WAF o Bot Manager, inserisci nell’elenco Consentiti l’agente utente `*AdobeEdgeOptimize/1.0*`. Se è necessaria una verifica aggiuntiva, configura l’intestazione `x-edgeoptimize-fetcher-key`. Ogni guida BYOCDN riportata di seguito include i passaggi necessari.
* Confermare l’indirizzamento dell’ottimizzazione nella rete edge nell’interfaccia di Adobe Brand Visibility.

Il diagramma seguente illustra il flusso delle richieste in una configurazione BYOCDN con ottimizzazione nella rete edge:

![Flusso di richieste BYOCDN](/help/assets/optimize-at-edge/byocdn-request-flow.png)

>[!IMPORTANT]
>L’indirizzamento deve essere configurato nella rete CDN esterna (la CDN più vicina al client). Se disponi di più CDN, l’indirizzamento può essere eseguito solo sulla CDN esterna.

Per una guida al processo di configurazione, seleziona il tuo provider CDN e segui la guida alla configurazione corrispondente. Tieni presente che questi esempi devono essere adattati alla tua configurazione live effettiva. È consigliabile applicare prima le modifiche negli ambienti inferiori.

### Guide per la configurazione della CDN

| Fornitore CDN | Tipo | Guida |
|---|---|---|
| CDN gestita da AEM Cloud Service (Fastly) | Gestito da Adobe | [Vedi guida alla configurazione](/help/dashboards/optimize-at-edge/aemcs-managed-cdn.md) |
| Fastly (BYOCDN) | CDN propria (BYOCDN) | [Vedi guida alla configurazione](/help/dashboards/optimize-at-edge/fastly-byocdn.md) |
| Akamai (BYOCDN) | CDN propria (BYOCDN) | [Vedi guida alla configurazione](/help/dashboards/optimize-at-edge/akamai-byocdn.md) |
| Cloudflare (BYOCDN) | CDN propria (BYOCDN) | [Vedi guida alla configurazione](/help/dashboards/optimize-at-edge/cloudflare-byocdn.md) |
| CloudFront (BYOCDN) | CDN propria (BYOCDN) | [Vedi guida alla configurazione](/help/dashboards/optimize-at-edge/cloudfront-byocdn.md) |
| Azure Front Door (BYOCDN) | CDN propria (BYOCDN) | [Vedi guida alla configurazione](/help/dashboards/optimize-at-edge/azure-front-door-byocdn.md) |
| Apache HTTP Server | CDN propria (BYOCDN) | [Vedi guida alla configurazione](/help/dashboards/optimize-at-edge/apache-http-server.md) |

>[!NOTE]
>
>Se il tuo provider CDN non è incluso nell’elenco, oppure se non trovi il tuo dominio o la tua e-mail nell’interfaccia di Adobe Brand Visibility, contatta `abv-at-edge@adobe.com` per ricevere assistenza sull’onboarding. Una volta completate le configurazioni, puoi implementare i suggerimenti per le opportunità di ottimizzazione nella rete edge in Adobe Brand Visibility.

Tutte le guida alla configurazione della CDN riportate qui sopra includono i passaggi dettagliati per la verifica finale, che dovrai seguire per accertarti che il traffico da IA agentica sia indirizzato correttamente e che il traffico da persone non sia interessato da alcuna modifica.

## Opportunità

Nella tabella seguente sono presentate le opportunità che possono migliorare l’esperienza web agentica e che sono supportate dall’ottimizzazione nella rete edge.

| Opportunità | Tipo | Identificazione automatica | Suggerimento automatico | Ottimizzazione automatica |
|---------|----------|----------|----------|----------|
| [Recuperare la visibilità dei contenuti](/help/dashboards/opportunities/recover-content-visibility.md) | GEO tecnica | Rileva le pagine in cui i contenuti critici sono nascosti dagli agenti IA. Mostra gli URL interessati e i contenuti previsti che possono essere recuperati. | Evidenzia i contenuti che possono essere resi disponibili per gli agenti IA e consiglia di abilitare il pre-rendering per le pagine. | Fornisce al traffico da IA agentica un’istantanea HTML completamente sottoposta a rendering e ottimizzata per l’IA che recupera i contenuti precedentemente nascosti. |
| [Arricchisci pagine dettagli prodotto](/help/dashboards/opportunities/enrich-product-detail-pages.md) | GEO tecnica | Per le vetrine Adobe Commerce, confronta i dati completi del catalogo con quelli a cui gli agenti IA possono accedere in ciascuna pagina dei dettagli del prodotto; mette in evidenza le PDP in cui varianti, specifiche, attributi e campi catalogo correlati non sono presenti nell’HTML visibile dall’agente, con priorità per il traffico da IA agentica. | Evidenzia le informazioni del catalogo che possono essere recuperate ma a cui gli agenti IA non possono accedere, e perché sono importanti per l’individuazione dei prodotti basata su LLM. | Fornisce al traffico da IA agentica un’istantanea HTML con pre-rendering e ottimizzata per l’IA al livello edge della rete CDN. Gli agenti IA ricevono così informazioni complete sul contesto dei prodotti, dal catalogo stesso e senza apportare alcuna modifica al sistema CMS o al catalogo. |
| [Aggiungi riepiloghi ottimizzati per LLM](/help/dashboards/opportunities/add-llm-friendly-summaries.md) | Ottimizzazione dei contenuti | Identifica le pagine con traffico elevato ma prive di un riepilogo conciso e di punti chiave strutturati a livello di pagina o di sezione, ossia quelle che gli agenti IA hanno più difficoltà a scansionare e a interpretare. | Consiglia brevi riepiloghi generati dall’IA e punti chiave sulla base dei contenuti esistenti. | Inserisce i riepiloghi e i punti chiave nelle sezioni HTML pertinenti, per migliorare il modo in cui i modelli interpretano e descrivono i contenuti della pagina. |
| [Aggiungi domande frequenti pertinenti](/help/dashboards/opportunities/add-relevant-faqs.md) | Ottimizzazione dei contenuti | Identifica le pagine con traffico elevato ma prive di contenuti strutturati per Domande e risposte allineati al set di prompt, ossia quelle che gli agenti IA hanno più difficoltà ad associare alle domande degli utenti. | Suggerisce contenuti per le domande frequenti generati dall’IA in linea con l’intento utente e gli argomenti della pagina esistenti. | Inserisce i contenuti delle domande frequenti nell’HTML, rendendo le pagine più individuabili e pertinenti nelle risposte basate sull’IA. |
| [Semplifica contenuti complessi](/help/dashboards/opportunities/simplify-complex-content.md) | Ottimizzazione dei contenuti | Contrassegna le pagine con testi complessi che possono ostacolare la comprensione da parte dell’IA. | Fornisce versioni semplificate generate dall’IA di testi complessi mantenendone il significato originale. | Riscrive sezioni complesse della pagina, migliorando la leggibilità per l’IA. |
| [Aggiungi sommario](/help/dashboards/opportunities/add-table-of-contents.md) | GEO tecnica | Rileva le pagine prive di una chiara organizzazione strutturale o di intestazioni di navigazione, ossia quelle che gli agenti IA hanno difficoltà ad analizzare per associarne i contenuti alle domande degli utenti. | Suggerisce un sommario strutturato con intestazioni collegate tramite ancoraggio che riflettono le sezioni principali della pagina. | Inserisce un sommario nell’HTML, migliorando la struttura della pagina in modo che i modelli IA possano estrarre, mappare e citare più facilmente le sezioni pertinenti. |
| [Aggiungi riepiloghi delle trascrizioni multimediali](/help/dashboards/opportunities/add-multimedia-transcript-summaries.md) | Ottimizzazione dei contenuti | Identifica le pagine in cui le informazioni chiave sono incorporate in video o altri file multimediali senza trascrizioni o riepiloghi leggibili automaticamente, rendendo difficile l’utilizzo di tali contenuti per gli agenti IA. Mostra gli URL interessati e il testo consigliato. | Raccomanda riepiloghi delle trascrizioni generati dall’IA basati sui file multimediali e sulla pagina. | Inserisce i riepiloghi delle trascrizioni nell’HTML in modo che il traffico da IA agentica riceva testo leggibile automaticamente, ad esempio, vicino al video pertinente. |

### Strumenti aggiuntivi

L’estensione del browser per la [Verifica della visibilità dei contenuti IA](https://chromewebstore.google.com/detail/ai-content-visibility-che/jbjngahjjdgonbeinjlepfamjdmdcbcc) mostra la quantità di contenuti della tua pagina web a cui gli LLM possono accedere e ciò che invece rimane nascosto. Progettata come strumento diagnostico indipendente e gratuito, non richiede alcuna licenza né configurazione del prodotto.

Con un solo clic, puoi valutare la leggibilità automatica di qualsiasi sito. Puoi visualizzare un confronto affiancato tra ciò che vedono gli agenti IA rispetto a ciò che vedono gli utenti e stimare la quantità di contenuti potrebbe essere recuperata utilizzando Adobe Brand Visibility. Consulta la pagina [L’IA può leggere il tuo sito web?](https://business.adobe.com/blog/introducing-the-llm-optimizer-chrome-extension) per ulteriori informazioni.

## Opportunità dettagliate

Nelle sezioni seguenti, puoi visualizzare ulteriori dettagli per ogni opportunità supportata dall’ottimizzazione nella rete edge.

### Recupera visibilità dei contenuti

Questa opportunità segnala le pagine in cui il contenuto chiave risulta nascosto per gli agenti IA a causa del rendering lato client. Per ogni pagina identificata, vengono mostrati mostri esattamente i contenuti che l’agente IA non può “vedere”, evidenzia le lacune di visibilità e consente di applicare direttamente le modifiche necessarie per recuperare i contenuti nascosti. Quando implementi questa opportunità con Ottimizzazione nella rete edge, agli agenti utente LLM viene presentata una versione della pagina pre-renderizzata e ottimizzata per l’IA, affinché possano accedere all’intero contesto senza eseguire alcun codice JavacSript.
In questo modo la pagina sarà completamente visibile agli agenti IA. Ulteriori miglioramenti vengono poi applicati all’HTML pre-renderizzato.

>[!IMPORTANT]
>Questa funzionalità di pre-rendering si applica in automatico a tutte le opportunità presentate di seguito quando vengono implementate con la funzione di ottimizzazione nella rete edge, affinché la pagina sia completamente visibile agli agenti IA.

Per una procedura dettagliata, i passaggi di implementazione e le domande frequenti relative alla dashboard, consulta [Recuperare la visibilità dei contenuti](/help/dashboards/opportunities/recover-content-visibility.md).

### Arricchire le pagine dettagli prodotto

Questa opportunità è rivolta alle pagine dei dettagli prodotto di Adobe Commerce in cui gli acquirenti vedono il contesto completo del prodotto attraverso esperienze di vetrina interattive, ma gli agenti IA ricevono solo un’istantanea HTML superficiale. Catalog Agent confronta il catalogo Commerce autorevole con la PDP visibile all’agente, elenca ogni lacuna significativa, ad esempio varianti o specifiche che non vengono mai visualizzate nell’HTML statico, e consente di implementare una risposta nella rete edge per soli bot che ripristina la parità per i crawler LLM senza modificare i record del catalogo o l’interfaccia utente umana.

Per una procedura dettagliata, i passaggi di implementazione e le domande frequenti relative alla dashboard, consulta [Arricchire le pagine dettagli prodotto](/help/dashboards/opportunities/enrich-product-detail-pages.md).

### Aggiungi riepiloghi ottimizzati per gli LLM

Questa opportunità identifica pagine con traffico elevato che possono trarre vantaggio da riepiloghi concisi e punti chiave strutturati in modo che gli LLM possano comprendere rapidamente le affermazioni sulla pagina. Per ciascuna pagina, rileva dove è più necessario un riepilogo e propone riepiloghi generati dall’IA (e punti chiave, se pertinenti) a livello di pagina o di sezione, basati sul contenuto esistente. Quando esegui l’implementazione con l’ottimizzazione nella rete edge, tale contenuto viene inserito nell’HTML che gli agenti IA recuperano, migliorando la precisione con cui il tuo brand viene rappresentato nelle risposte IA.

Per ulteriori dettagli su questa opportunità, consulta [Aggiungere riepiloghi ottimizzati per LLM](/help/dashboards/opportunities/add-llm-friendly-summaries.md).

### Aggiungi domande frequenti pertinenti

Questa opportunità segnala le pagine con traffico elevato in cui i contenuti aggiuntivi per Domande e risposte potrebbero rispondere meglio all’intento utente e ai prompt nell’individuazione basata sull’IA. Per ciascuna pagina, propone blocchi di domande frequenti generati dall’IA associati al set di prompt e al contenuto della pagina. Con l’ottimizzazione nella rete edge le domande frequenti vengono inserite nell’HTML, in modo da rendere la pagina più ottimizzata per l’IA e aumentare la probabilità che le risposte fornite dall’IA riflettano direttamente le tue indicazioni.

Per una procedura dettagliata, i passaggi di implementazione e le domande frequenti relative alla dashboard, consulta [Aggiungere domande e riposte pertinenti](/help/dashboards/opportunities/add-relevant-faqs.md).

### Semplificare contenuti complessi

Questa opportunità trova le pagine con paragrafi lunghi e complessi che potrebbero non essere compresi correttamente dall’IA. Per ogni pagina che supera le soglie di leggibilità, vengono creati contenuti generati dall’IA più semplici e facili da analizzare, mantenendo il significato originale. Quando viene implementata sulla rete edge, il contenuto semplificato viene presentato al traffico da IA agentica e consente agli LLM di interpretare e riepilogare i contenuti in modo più fedele.

Per una procedura dettagliata, i passaggi di implementazione e le domande frequenti relative alla dashboard, consulta [Semplificare contenuti complessi](/help/dashboards/opportunities/simplify-complex-content.md).

### Aggiungere un sommario

Questa opportunità rileva pagine difficili da navigare per gli agenti IA perché le intestazioni e la struttura della sezione non sono chiare o mancanti. Per ciascuna pagina interessata, propone un sommario strutturato con voci collegate tramite ancoraggio in linea con le sezioni principali. Quando esegui l’implementazione con l’ottimizzazione nella rete edge, tale sommario viene inserito nell’HTML, cosicché i modelli possano far corrispondere in modo più affidabile le domande degli utenti alle parti pertinenti della pagina e citare queste ultime.

Per una procedura dettagliata, i passaggi di implementazione e le istruzioni per l’accesso anticipato, consulta [Aggiungere un sommario](/help/dashboards/opportunities/add-table-of-contents.md).

### Aggiungere riepiloghi delle trascrizioni multimediali

Questa opportunità esegue il targeting delle pagine in cui le informazioni importanti sono contenute esclusivamente all’interno della riproduzione video, senza trascrizioni o riepiloghi di testo che gli agenti IA possono leggere. Per ciascuna pagina, consiglia le trascrizioni generate dall’IA e brevi riepiloghi dei punti chiave del file multimediale. Con l’ottimizzazione nella rete edge, i riepiloghi vengono aggiunti all’HTML come testo che possa essere letto dall’IA, in modo che gli agenti possano utilizzare le stesse informazioni che le persone ottengono guardando il video.

Per una procedura dettagliata, i passaggi di implementazione e le domande frequenti relative alla dashboard, consulta [Aggiungere riepiloghi delle trascrizioni multimediali](/help/dashboards/opportunities/add-multimedia-transcript-summaries.md).

## Ottimizzazione automatica nella rete edge

Per ogni opportunità, puoi visualizzare in anteprima e live, modificare e implementare, le ottimizzazioni nella rete edge, nonché ripristinare la versione precedente.

>[!VIDEO](https://video.tv.adobe.com/v/3477992/?captions=ita&learn=on&enablevpops)

### Anteprima

**Anteprima** consente di visualizzare l’impatto di un suggerimento prima che venga pubblicato. Presenta in modalità affiancata le differenze tra la pagina corrente e la versione risultante dall’ottimizzazione IA, una volta applicato il suggerimento. Questa vista si basa sulla stessa logica utilizzata dall’ottimizzazione nella rete edge per il traffico live, ma applicata in modalità di anteprima isolata. Non influisce sul traffico live, in quanto si tratta di una simulazione di sola lettura a scopo di revisione.

![Anteprima](/help/assets/optimize-at-edge/preview.png)

### Modifica

**Modifica** consente di perfezionare o riscrivere completamente il suggerimento generato in automatico prima di implementarlo. Invece di accettare il suggerimento, puoi mantenere il controllo completo tramite il flusso di lavoro di modifica. Questa vista mostra le modifiche proposte in un editor strutturato, dove puoi modificare il testo per soddisfare meglio l’intento originale. Una volta implementata, la versione modificata verrà quindi trasmessa agli agenti IA.

![Modifica](/help/assets/optimize-at-edge/edit.png)

### Implementa

**Implementa** pubblica i suggerimenti selezionati in modo che le esperienze ottimizzate possano essere trasmesse dalla rete edge agli agenti IA. Se la CDN è completamente indirizzata, in genere tutte le pagine del dominio vengono pubblicate con le nuove modifiche in pochi minuti. Se l’indirizzamento è stato configurato solo per alcuni percorsi, solo le pagine inserite nell’elenco consentiti vengono pubblicate con le ottimizzazioni.

![Implementazione](/help/assets/optimize-at-edge/deploy.png)

### Visualizza live

**Visualizza live** ti consente di verificare che l’ottimizzazione sia live e funzioni come previsto per il traffico da IA agentica, offrendo una visualizzazione a cui altrimenti sarebbe difficile accedere. Puoi visualizzare la pagina live in Suggerimenti risolti, che esegue il rendering della pagina come mostrato agli agenti IA.

![Visualizza live](/help/assets/optimize-at-edge/view-live.png)

### Rollback

Il rollback ripristina in modo sicuro un’ottimizzazione implementata in precedenza. In genere, la versione della pagina solo per l’IA viene ripristinata allo stato precedente in pochi minuti, rendendo sicuro testare diverse ottimizzazioni in caso di necessità.

![Rollback](/help/assets/optimize-at-edge/rollback.png)

## Risorse aggiuntive

Per ulteriori dettagli sulla funzionalità di ottimizzazione nella rete edge, consulta la seguente playlist [Adobe Brand Visibility - Ottimizzazione nella rete edge](https://www.youtube.com/playlist?list=PLzbVcr6JHocVSMWBCaCw4xxjQ_VFVvFh0).

## Domande frequenti

D: I clienti che usano la versione di prova possono provare l’ottimizzazione nella rete edge?

Sì, i clienti di prova possono accedere a un’opportunità di ottimizzazione e implementarla per un massimo di 10 pagine. Per impostazione predefinita, l’opportunità è Recuperare la visibilità dei contenuti, che consente agli agenti di intelligenza artificiale di accedere alla versione completa del contenuto della pagina.

D. Quali piattaforme IA hai intenzione di raggiungere con l’ottimizzazione nella rete edge?

L’ottimizzazione nella rete edge offre opportunità supportate per ChatGPT, Perplexity e Claude, coprendo la quota maggiore e di maggiore impatto del traffico LLM. Con l’evoluzione dell’ecosistema dell’IA, continueremo a valutare il supporto per ulteriori piattaforme laddove offrano un valore concreto per i clienti.

<!--
Q. What does "Edge" in Optimize at Edge mean?

In our context, "Edge" means that the optimization is applied at the CDN layer and not inside your CMS.

Q. Why does this optimization require a CDN?

The CDN is where the optimized version of the page is assembled and delivered to AI agents. We leverage the CDN to ensure your origin CMS remains unchanged. This separation lets you improve LLM visibility without altering your existing publishing workflows.
-->

D. Cosa succede se non ho ancora effettuato l’onboarding della funzionalità di otttimizzazione nella rete edge?

Se fai clic su **Implementa ottimizzazioni** prima aver completato la configurazione richiesta, non verrà applicata alcuna modifica al tuo sito. Viene invece visualizzata una finestra di dialogo a comparsa in cui ti verrà richiesto di contattare il nostro team all’indirizzo `abv-at-edge@adobe.com` per ricevere assistenza sull’onboarding. Fino a quando l’onboarding non è completato, puoi ancora esplorare le opportunità e i suggerimenti rilevati, ma il flusso di lavoro di implementazione con un solo clic rimarrà inattivo.

D. Cosa succede quando i contenuti vengono aggiornati all’origine?

La versione ottimizzata della pagina viene fornita dalla cache, a meno che la pagina di origine sottostante non sia cambiata. Tuttavia, quando l’origine cambia per **Recupera visibilità dei contenuti**, il sistema si aggiorna automaticamente in modo che gli agenti IA ricevano sempre i contenuti più aggiornati. Questo perché vengono utilizzate impostazioni TTL (Time To Live) ridotte per la cache, nell’ordine di pochi minuti, in modo che ogni aggiornamento dei contenuti sul tuo sito attivi una nuova ottimizzazione all’interno di tale intervallo. Per opportunità sui contenuti come **Aggiungi riepiloghi ottimizzati per LLM**, Adobe Brand Visibility monitora le modifiche apportate alla pagina di origine. Se viene rilevata una modifica, l’ottimizzazione viene sospesa e segnalata la necessità di revisione manuale, così da evitare divergenze dei contenuti tra la pagina visibile agli agenti e quella visibile alle persone. Per rilevare gli aggiornamenti, Adobe Brand Visibility si basa sull’intestazione della risposta HTTP `Last-Modified` della pagina di origine. Ogni volta che viene trasmessa un’ottimizzazione per una pagina, questa intestazione viene controllata per determinare se il contenuto di origine è stato modificato dopo l’implementazione del suggerimento. Se l’intestazione `Last-Modified` è assente, l’ottimizzazione viene ignorata, poiché non vi è alcun segnale affidabile per rilevare che la pagina è stata aggiornata.
<!--As there is no universal TTL that fits every site, we can configure this TTL based on your cache invalidation rules to ensure both systems stay in sync.-->

D. Devo eliminare la cache CDN per consentire le ottimizzazioni?

In generale, no. L’eliminazione è necessaria solo se un criterio di cache a livello di CDN impone la trasmissione di contenuto non aggiornato, ignorando il servizio di ottimizzazione nella rete Edge. In tal caso, una volta implementato il suggerimento, elimina la cache CDN solo per il traffico LLM.

D. L’ottimizzazione nella rete edge è valida solo per i siti che utilizzano il servizio Adobe Edge Delivery (EDS)?

No. L’ottimizzazione nella rete edge è indipendente dalla CDN e funziona con qualsiasi architettura front-end, non solo quelle implementate sullo Stack EDS di Adobe.

D. In che modo il pre-rendering dell’ottimizzazione nella rete edge è diverso dal rendering lato server tradizionale (SSR)?

Entrambi risolvono problemi diversi e possono essere utilizzati insieme. Il rendering SSR tradizionale esegue il rendering dei contenuti lato server, ma non include i contenuti caricati successivamente nel browser. Il pre-rendering dell’ottimizzazione nella rete edge acquisisce la pagina dopo il caricamento di JavaScript e dei dati lato client, generando la versione completamente assemblata al livello edge della rete CDN. Il rendering SSR si concentra sul miglioramento dell’esperienza utente, mentre l’ottimizzazione nella rete edge migliora l’esperienza web per gli LLM.

D. Recupera visibilità dei contenuti (ovvero il pre-rendering) applica il cloaking? Sembra che agli agenti IA venga fornita una versione diversa della pagina.

No. Il pre-rendering assicura che gli agenti IA possano visualizzare gli stessi contenuti già visualizzati dai visitatori umani e dai bot SEO. Molti siti caricano contenuti significativi con JavaScript, che i tipici agenti IA non eseguono, per cui gli agenti possono perdere gran parte della pagina. Il pre-rendering produce un’istantanea statica che acquisisce il testo completo, in modo che gli agenti ricevano le stesse informazioni delle persone e dei motori di ricerca. **Ripristina** la parità di contenuto per gli LLM; non aggiunge né modifica il contenuto fattuale.

D. Per quanto riguarda altre opportunità di contenuto, come l’aggiunta di riepiloghi ottimizzati per LLM, dove viene visualizzato il nuovo testo nella pagina fornita agli agenti? Si tratta di cloaking?

No. L’ottimizzazione nella rete edge non introduce informazioni a cui le persone e i crawler SEO non possono accedere. Il servizio riorganizza o riepiloga i contenuti già esistenti nella pagina in modo che gli agenti IA possano interpretarli più facilmente. Quando qualcuno fa clic su un collegamento in una risposta dell’IA e accede al tuo sito, può comunque trovare le stesse informazioni sottostanti sulla pagina live.

D. Cosa succede se vengono implementate ottimizzazioni per alcuni URL nel dominio ma non per tutti?

Vengono modificati solo gli URL esplicitamente ottimizzati. Per gli URL per i quali sono state implementate le opportunità, gli agenti IA ricevono la versione ottimizzata. Per gli URL per i quali non sono state implementate opportunità, il servizio effettua semplicemente il proxy della pagina originale così com’è, senza applicare modifiche o senza memorizzarla nel livello della cache di ottimizzazione. In questo modo puoi implementare selettivamente specifiche ottimizzazioni senza alcun impatto sul resto del sito.
