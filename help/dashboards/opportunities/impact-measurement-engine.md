---
title: Motore di misurazione dell'impatto
description: Scopri in che modo il motore di misurazione dell’impatto convalida l’impatto reale delle ottimizzazioni implementate tramite Opportunity Workspace.
source-git-commit: d06acac997675bce05c7e314f9a5a3916343f065
workflow-type: tm+mt
source-wordcount: '769'
ht-degree: 0%

---


# Motore di misurazione dell&#39;impatto

Il motore di misurazione dell’impatto verifica se un’ottimizzazione distribuita tramite Opportunity Workspace abbia effettivamente migliorato la visibilità AI, trasformando un consiglio implementato in un risultato misurabile e verificato.

Per i tipi di opportunità supportati, ad esempio **Recupera Visibilità dei contenuti**, Impact Measurement Engine misura automaticamente le prestazioni di ottimizzazione e mette in evidenza i risultati chiave in Opportunity Workspace. Quando viene implementata un’ottimizzazione idonea, Adobe Brand Visibility:

1. Acquisisce le prestazioni della linea di base prima di distribuire l’ottimizzazione.
1. Distribuisce l’ottimizzazione negli URL selezionati.
1. Misura le prestazioni in un periodo di valutazione fisso.
1. Confronta i risultati prima e dopo l’ottimizzazione.
1. Genera un’analisi di impatto in Opportunity Workspace.

Questo flusso di lavoro offre un&#39;esperienza di ottimizzazione end-to-end, dalla fase di raccomandazione a quella di impatto quantificabile, con il minimo sforzo manuale.

![Scheda Strategia in Opportunity Workspace che mostra i risultati chiave e il processo di ottimizzazione per una strategia di Visibilità dei contenuti di ripristino completata](/help/dashboards/opportunities/assets/impact-measurement-engine-overview.png)

![Riepilogo prestazioni con valori di previsione, post-ottimizzazione e modifica insieme a un grafico Tendenza citazione](/help/dashboards/opportunities/assets/impact-measurement-engine-performance-summary.png)

![Analisi dettagliata che mostra le metriche delle Visibilità dei contenuti e il raggruppamento delle prestazioni dei prompt](/help/dashboards/opportunities/assets/impact-measurement-engine-detailed-analysis.png)

![Tabella dei migliori esecutori URL e Nuovi URL Suddivisione citata per piattaforma](/help/dashboards/opportunities/assets/impact-measurement-engine-top-url-performers.png)

## Domande frequenti

**Quanto tempo impiegano le misurazioni di ottimizzazione?**

Gli esperimenti di recupero delle Visibilità dei contenuti in genere si completano in circa due settimane. Durante questo periodo, Impact Measurement Engine valuta continuamente l&#39;ottimizzazione implementata prima di generare l&#39;impact analysis.

**Come selezionare gli URL per l&#39;ottimizzazione?**

Per risultati significativi, è consigliabile includere almeno 20 URL dal filtro *URL ad alto impatto* in ogni distribuzione. Il filtro *URL ad alto impatto* identifica le pagine che molto probabilmente trarranno beneficio dall&#39;ottimizzazione. Per Recover Visibilità dei contenuti, si tratta di pagine che gli agenti di intelligenza artificiale hanno difficoltà a leggere e che hanno un traffico agente sufficiente per una misurazione affidabile.

Un campione di dimensioni maggiori consente di tenere conto della variabilità naturale delle risposte di IA e produce risultati più affidabili. Per i clienti di prova, consigliamo di distribuire un massimo di 50 URL in una singola distribuzione, quando possibile.

**Devo utilizzare il filtro URL ad alto impatto per distribuire le ottimizzazioni?**

No. Puoi ottimizzare qualsiasi pagina. Tuttavia, le distribuzioni che includono *URL ad alto impatto* hanno più probabilità di qualificarsi per la misurazione dell&#39;impatto e produrre risultati significativi.

**Che impatto ha l&#39;ottimizzazione delle misure del motore di misurazione Impact?**

Quando distribuisci un’opportunità supportata come Recover Visibilità dei contenuti, Impact Measurement Engine genera automaticamente un set dedicato di prompt di misurazione personalizzati in base agli URL selezionati. Questi prompt misurano le prestazioni correnti delle pagine prima che vengano ottimizzate e vengono quindi eseguiti nuovamente durante il periodo di post-ottimizzazione per quantificare le modifiche nelle risposte AI.

**Dove è possibile visualizzare i prompt di misurazione? Questi vengono conteggiati nella mia quota Prompt?**

I prompt di misurazione utilizzati per l’esperimento sono disponibili nella strategia corrispondente all’interno di Opportunity Workspace. Questi prompt vengono creati specificamente per l&#39;esperimento e rimangono attivi solo durante il periodo di misurazione.

Per garantire una valutazione imparziale, questi vengono tenuti separati dalla libreria Prompt, non vengono conteggiati ai fini della quota Prompt e vengono automaticamente ritirati al termine del periodo di misurazione. In questo modo, le metriche di Presenza dei brand continuative non verranno influenzate dagli esperimenti.

**Che tipo di informazioni fornisce il motore di misurazione dell&#39;impatto?**

Per le distribuzioni di Recover Visibilità dei contenuti, Impact Measurement Engine segnala principalmente le modifiche apportate alla frequenza di citazioni e alla Visibilità dei contenuti, oltre a ulteriori informazioni quali URL con prestazioni migliori, URL appena citati e prompt che mostrano prestazioni migliorate. Queste informazioni sono disponibili nella strategia corrispondente creata in Opportunity Workspace.

**L&#39;analisi di impatto fornisce informazioni approfondite su ogni URL della distribuzione?**

No. Ogni pagina selezionata è ottimizzata, ma il motore di misurazione dell&#39;impatto può misurare solo pagine con dati sufficienti a produrre risultati affidabili. L’analisi utilizza un sottoinsieme rappresentativo degli URL distribuiti per riflettere l’impatto complessivo sull’ottimizzazione.

**La stagionalità potrebbe influire sui risultati dell&#39;analisi?**

No. Il motore di misurazione dell’impatto valuta un set fisso di prompt di misurazione prima e dopo la distribuzione, garantendo un confronto tra mele e mele. Anche se la stagionalità può influenzare metriche quali il traffico del sito web o la popolarità della pagina, non influisce sul Tasso di citazione o sui miglioramenti delle Visibilità dei contenuti riportati dall’analisi dell’impatto.

**Perché non viene visualizzata un&#39;analisi di impatto per la distribuzione?**

L’analisi di impatto viene generata solo per le distribuzioni idonee. Per essere idonea, una distribuzione deve:

* Includi almeno 20 URL dal filtro *URL ad alto impatto*
* Essere per un&#39;opportunità supportata, ad esempio Recover Visibilità dei contenuti.

Se questi criteri non sono soddisfatti, le pagine vengono comunque ottimizzate, ma potrebbe non essere generata un’analisi di impatto.

**Posso modificare le mie pagine durante il periodo di misurazione?**

È consigliabile evitare ulteriori modifiche al contenuto delle pagine incluse nella distribuzione durante il periodo di misurazione. Mantenere queste pagine invariate garantisce che qualsiasi miglioramento misurato possa essere attribuito con sicurezza all’ottimizzazione implementata.
