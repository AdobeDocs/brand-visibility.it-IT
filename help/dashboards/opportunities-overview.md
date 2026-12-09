---
title: Opportunità di ottimizzazione
description: Scopri come utilizzare la dashboard Opportunità per rilevare automaticamente come migliorare il tuo sito per aumentare la visibilità del brand.
feature: Opportunities
autotag-review: '2026-07-15T18:08:26.657Z'
TQID: 'https://experienceleague.adobe.com/nEVOXJiQZIqfs2Q-tpA3DeiBNwpZAjhMSyIVuNlACdM'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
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
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: a37190f4b75d5cedb2269669429357324bbbc08c
workflow-type: tm+mt
source-wordcount: '1586'
ht-degree: 86%
---

# Opportunità di ottimizzazione

Le opportunità di ottimizzazione vengono rilevate automaticamente e forniscono insight che mostrano dove è possibile migliorare la presenza sul sito e quella esterna, per aumentare la visibilità del brand nelle ricerche IA.

Le ottimizzazioni includono correzioni nella pagina (aggiunta di contenuti strutturati, canonici o riepiloghi); adeguamenti tecnici (sblocco di crawler IA o risoluzione di errori); e influenza dei contenuti su siti autorevoli di terze parti. Intervenendo sulla base di queste opportunità di ottimizzazione, potrai assicurarti che il tuo brand sia rappresentato accuratamente e aumentare le probabilità che venga citato nelle risposte generative.

<!--![Optimization opportunities](/help/dashboards/assets/oport.png)-->

## Dashboard Opportunità

Nella dashboard, le opportunità di ottimizzazione sono ordinate per priorità in base a lacune rispetto alla concorrenza, argomenti di tendenza e dati sulle prestazioni; quindi vengono presentate sotto forma di elenco. Utilizzando il campo di ricerca puoi ricercare un’opportunità specifica. Inoltre, le opportunità sono raggruppate per tag: fai clic direttamente su un tag per mostrare tutte le opportunità raggruppate sotto tale tag.

Facendo clic su **Dettagli** si apre una finestra separata contente informazioni e indicazioni aggiuntive.

## Opportunità supportate

Di seguito è riportata una tabella delle opportunità attualmente supportate:

| Opportunità | Tipo | Problemi identificati | Suggerimenti per la correzione |
|---------|----------|----------|----------|
| [Aggiungi riepiloghi ottimizzati per LLM](/help/dashboards/opportunities/add-llm-friendly-summaries.md) | Contenuto (nel sito) | Identifica le pagine con traffico elevato ma prive di riepiloghi concisi e punti chiave strutturati a livello di pagina o di sezione, ossia quelle che gli agenti IA hanno più difficoltà a scansionare e a interpretarne le affermazioni del brand. Mostra gli URL interessati e dove è consigliato aggiungere un riepilogo. | Rivedi i riepiloghi e i punti chiave generati dall’IA sulla base dei contenuti esistenti, quindi implementali al livello edge della rete CDN con l’ottimizzazione nella rete edge, per fornire agli agenti un contesto più chiaro e di facile lettura. |
| [Aggiungi domande frequenti pertinenti](/help/dashboards/opportunities/add-relevant-faqs.md) | Contenuto (nel sito) | Identifica le pagine con traffico elevato ma prive di contenuti strutturati per Domande e risposte allineati al set di prompt, ossia quelle che gli agenti IA hanno più difficoltà ad associare alle domande degli utenti. Mostra gli URL interessati e dove sono consigliate le domande frequenti. | Rivedi i contenuti delle domande frequenti generate dall’IA, allineati all’intento e basati sui materiale esistenti della pagina, quindi implementali al livello edge della rete CDN con l’ottimizzazione nella rete edge in modo che gli agenti ricevano un contesto più chiaro per domande e risposte. |
| [Aggiungi riepiloghi delle trascrizioni multimediali](/help/dashboards/opportunities/add-multimedia-transcript-summaries.md) | Contenuto (nel sito) | Identifica le pagine in cui le informazioni chiave sono incorporate in video o altri file multimediali senza trascrizioni o riepiloghi leggibili automaticamente, rendendo difficile l’utilizzo di tali contenuti per gli agenti IA. Mostra gli URL interessati e il testo consigliato. | Rivedi i riepiloghi delle trascrizioni generati dall’IA basati sui file multimediali e sulla pagina, quindi implementali al livello edge della rete CDN con l’ottimizzazione nella rete edge, in modo che gli agenti ricevano testo che possano leggere (ad esempio, vicino al relativo video). |
| [Traffico bloccato da robots.txt](/help/dashboards/opportunities/traffic-blocked-by-robots.md) | GEO tecnica | Analizza il file robots.txt per individuare le regole che bloccano selettivamente per gli agenti IA contenuti altrimenti accessibili pubblicamente. Segnala gli URL interessati e gli agenti bloccati. | Se necessario, aggiorna il file robots.txt per consentire l’accesso ai crawler IA supportati. |
| [Errori del traffico da IA agentica](/help/dashboards/opportunities/agentic-traffic-errors.md) | GEO tecnica | Monitora i registri CDN per le risposte di errori 404, 403 e 5xx restituite agli agenti IA. Segnala gli URL interessati e gli hit totali persi. | Correggi i collegamenti interrotti, aggiorna le autorizzazioni e risolvi i problemi lato server in modo che il contenuto chiave restituisca 200 risposte. |
| [Semplifica contenuti complessi](/help/dashboards/opportunities/simplify-complex-content.md) | Contenuto (nel sito) | Identifica le pagine con traffico elevato in cui il testo denso o complesso è al di sotto delle soglie di leggibilità, ossia quelle che in cui gli agenti IA hanno più difficoltà a interpretare le informazioni chiave. Mostra gli URL interessati e dove è consigliato l’uso di testo semplificato. | Rivedi il testo migliorato generato dall’IA basato sul contenuto esistente della pagina, quindi implementalo al livello edge della rete CDN con l’ottimizzazione nella rete edge in modo che gli agenti ricevano passaggi più chiari e facili da scansionare. |
| [Recuperare la visibilità dei contenuti](/help/dashboards/opportunities/recover-content-visibility.md) | GEO tecnica | Contrassegna le pagine in cui il contenuto critico è nascosto dagli agenti IA. Mostra gli URL interessati e i contenuti previsti che possono essere recuperati. | Esegui il pre-rendering delle pagine al livello CDN utilizzando l’ottimizzazione nella rete edge per rendere disponibili agli agenti IA più contenuti senza l’esecuzione di codici JavaScript. |
| [Aggiungi sommario](/help/dashboards/opportunities/add-table-of-contents.md) | GEO tecnica | Rileva le pagine prive di una chiara organizzazione strutturale o di intestazioni di navigazione, ossia quelle che gli agenti IA hanno difficoltà ad analizzare per associarne i contenuti alle domande degli utenti. Mostra gli URL interessati e dove è consigliato un sommario strutturato. | Rivedi il sommario strutturato suggerito con titoli collegati a un ancoraggio che corrispondono alle sezioni principali della pagina, quindi implementalo al livello edge della rete CDN con l’ottimizzazione nella rete edge, in modo da inserire un sommario nell’HTML, migliorando così la struttura della pagina e consentendo ai modelli di estrarre, mappare e citare più facilmente le sezioni pertinenti. |
| [Analisi Wikipedia](/help/dashboards/opportunities/wikipedia-analysis.md) | Siti esterni | Analizza la pagina Wikipedia della tua azienda rispetto ai concorrenti del settore in termini di riferimenti, sezioni, lunghezza dei contenuti, immagini e completezza dell’Infobox. Identifica lacune specifiche quando la pagina è inferiore ai benchmark di settore. | Rivedi i consigli strategici generati dall’IA per migliorare la presenza su Wikipedia, tra cui l’aggiunta di riferimenti, l’arricchimento dell’infobox, l’espansione delle sezioni e il miglioramento della qualità degli articoli. |
| [Dashboard Analisi della visibilità e della reputazione su YouTube citate](/help/dashboards/opportunities/youtube-sentiment-analysis.md) | Siti esterni, social e community | Analizza i video YouTube citati dai motori IA per il set di prompt di Presenza del brand. Questa opportunità misura il modo in cui il tuo brand viene menzionato, rappresentato e confrontato rispetto ad altri brand sul mercato, in termini di menzioni dei brand, sentiment, share of voice e argomenti ricorrenti. Viene visualizzata solo quando i video di YouTube sono rilevati come citazioni. | Rivedi i consigli con priorità per rafforzare la visualizzazione del brand nei video citati dall’IA, con le azioni suggerite e i team responsabili. |
| [Analisi della visibilità e della reputazione su Reddit citate](/help/dashboards/opportunities/reddit-sentiment-analysis.md) | Siti esterni, social e community | Analizza i thread Reddit citati dai motori di IA per il set di prompt di Presenza del brand. Questa opportunità misura il modo in cui il tuo brand viene menzionato, rappresentato e confrontato rispetto ad altri brand sul mercato, in termini di menzioni dei brand, sentiment, share of voice e argomenti ricorrenti. Viene visualizzata solo quando i thread Reddit sono rilevati come citazioni. | Rivedi i consigli con priorità per rafforzare la visualizzazione del brand nei thread citati dall’IA, con le azioni suggerite e i team responsabili. |
| [Analisi di visibilità e reputazione LinkedIn citata](/help/dashboards/opportunities/linkedin-sentiment-analysis.md) | Siti esterni, social e community | Analizza i post e gli articoli LinkedIn citati dai motori di intelligenza artificiale per il set di prompt di Presenza dei brand. Questa opportunità misura il modo in cui il tuo brand viene menzionato, rappresentato e confrontato rispetto ad altri brand sul mercato, in termini di menzioni dei brand, sentiment, share of voice e argomenti ricorrenti. Viene visualizzato solo quando i post o gli articoli di LinkedIn vengono rilevati come citazioni. | Rivedi i consigli con priorità per rafforzare la visualizzazione del brand nei post citati dall’intelligenza artificiale, con le azioni suggerite e i team responsabili. |
| [Analisi della visibilità e della reputazione delle origini web citate](/help/dashboards/opportunities/cited-sentiment-analysis.md) | Siti esterni, social e community | Analizza le pagine web più citate dai motori IA per il set di prompt di Presenza del brand. Verifica se tali pagine rappresentano il tuo brand in modo completo e favorevole e dove puoi correggere, rafforzare o guadagnare citazioni. Rivedi le menzioni del brand, share of voice e temi ricorrenti nelle pagine citate con la massima autorità. | Rivedi i consigli con priorità per rafforzare la visualizzazione del brand sulle pagine citate dall’IA, con le azioni suggerite e i team responsabili. |
| [Arricchisci catalogo prodotti](/help/dashboards/opportunities/enrich-product-catalog.md) | Contenuto (nel sito), Adobe Commerce | Identifica i prodotti del catalogo Commerce i cui nomi o descrizioni sono troppo generici, tecnicamente densi o ambigui per consentire l’interpretazione da parte degli LLM. Mostra PDP valutati, contesto del traffico da IA agentica e arricchimenti narrativi generati dall’IA. | Rivedi e modifica i nomi e le descrizioni dei prodotti proposti, quindi implementa le ottimizzazioni per pubblicare gli aggiornamenti direttamente nel catalogo Adobe Commerce (con rollback da Suggerimenti risolti). |
| [Arricchisci pagine dettagli prodotto](/help/dashboards/opportunities/enrich-product-detail-pages.md) | GEO tecnica, Adobe Commerce | Per le vetrine Adobe Commerce, confronta i dati completi del catalogo con quelli a cui gli agenti IA possono accedere in ciascuna pagina dei dettagli del prodotto; mette in evidenza le PDP in cui varianti, specifiche, attributi e campi catalogo correlati non sono presenti nell’HTML visibile dall’agente, con priorità per il traffico da IA agentica. | Evidenzia le informazioni del catalogo recuperabili che non sono visibili agli agenti e il motivo per cui sono importanti per l’individuazione dei prodotti basata su LLM; implementale con l’ottimizzazione nella rete edge per fornire al traffico da IA agentica un’istantanea HTML con pre-rendering completo e ottimizzata per l’IA al livello edge della rete CDN, in modo che gli agenti ricevano dal catalogo un contesto avanzato sui prodotti senza che sia necessario apportare modifiche al CMS o al catalogo. |
| [H1 e tag Meta](/help/dashboards/opportunities/h1-meta-tags.md) | Contenuto (nel sito) | Identifica le pagine con il maggior margine di miglioramento in relazione alla loro intestazione H1. Questa funzione controlla diversi aspetti, tra cui: titolo della pagina, meta description, tag mancanti, tag troppo lunghi o troppo brevi, mancanza di una parola chiave primaria o pagine che includono più H1. Mostra gli URL interessati, le classificazioni correnti e il traffico agente. | Rivedi e modifica H1 generato dall’intelligenza artificiale, il titolo e la metadescrizione vengono riscritti e quindi distribuiti alla sorgente su AEM as a Cloud Service o Edge Delivery Services. |
| [Aggiornamento contenuto](/help/dashboards/opportunities/content-freshness.md) | Contenuto (nel sito) | Identifica post di blog informativi obsoleti il cui ultimo aggiornamento effettivo risale a più di 90 giorni fa, il che può ridurre le classificazioni di ricerca e la frequenza con cui i motori di risposta di IA li citano. Mostra gli URL interessati, le parole chiave primarie e le classificazioni correnti. | Rivedi e modifica gli aggiornamenti generati dall’intelligenza artificiale del paragrafo di apertura, inclusa la parola chiave primaria e un collegamento di prodotto rilevante, quindi distribuiscili alla sorgente su AEM as a Cloud Service. |

## Area di lavoro opportunità

Quando decidi di agire su un’opportunità,
nell’[area di lavoro opportunità](/help/dashboards/opportunities/opportunity-workspace.md) puoi pianificare, eseguire e tenere traccia dell’iniziativa di ottimizzazione risultante. Raggruppa le opportunità correlate per consentirti di assegnare la proprietà, monitorare l’avanzamento e misurare i risultati con il Motore di misurazione dell’impatto.

## Ottimizzazione automatica {#auto-optimization}

L’ottimizzazione automatica consente la distribuzione con un solo clic delle ottimizzazioni consigliate, riducendo le attività manuali e il TTV (Time-To-Value). Puoi applicare le ottimizzazioni all’origine del contenuto o al livello edge della rete CDN. L’ottimizzazione automatica basata su rete edge è attualmente disponibile in Accesso anticipato per alcune opportunità. Per ulteriori dettagli, consulta la pagina [Ottimizzazione nella rete edge](/help/dashboards/optimize-at-edge/overview.md).

<!--
### Recover Content Visibility Opportunity {#recover-contet}

As stated above, the content visibility opportunity, flags pages where key content is lost for AI agents due to client-side rendering. For each identified page, it shows you exactly which content is missing from the AI agent view, helping you pinpoint visibility gaps. It's also supported by an edge-based pre-rendering capability that can serve more HTML content to agentic traffic without requiring Content Management System (CMS) changes. This functionality is currently in Early Access and requires setup from the Adobe Brand Visibility team. Please contact `llmo-at-edge@adobe.com` to activate the content visibility opportunity.
-->

### Strumenti aggiuntivi

[LLM Visibility Checker](https://chromewebstore.google.com/detail/is-your-webpage-citable/jbjngahjjdgonbeinjlepfamjdmdcbcc)
è un’estensione di Chrome che consente di visualizzare esattamente la quantità di contenuto della pagina web a cui gli LLM possono accedere e ciò che rimane nascosto. Progettato come strumento diagnostico indipendente e gratuito, non richiede alcuna licenza o configurazione del prodotto. Con un solo clic, gli utenti possono valutare la leggibilità automatica di qualsiasi sito, visualizzando un confronto affiancato tra ciò che gli agenti IA visualizzano e ciò che gli utenti vedono. Inoltre, stima la quantità di contenuti che potrebbe essere recuperata utilizzando Adobe Brand Visibility.

<!--
| Detect Missing Hreflang | Content (Onsite)| Flags pages missing hreflang attributes. Provides affected URLs and expected coverage by language/region.| Implement hreflang tags to indicate correct localized versions. |
| Detect Missing Canonicals | Content (Onsite) | Scans for pages without canonical tags or with conflicting tags. Lists affected URLs and duplicates. | Add canonical tags pointing to the preferred version of each page. Ensure consistent usage across variants. |
-->
