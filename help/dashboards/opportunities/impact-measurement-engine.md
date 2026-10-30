---
title: Motore di misurazione dell’impatto
description: Scopri in che modo il Motore di misurazione dell’impatto convalida l’impatto reale delle ottimizzazioni implementate tramite l’area di lavoro Opportunità.
source-git-commit: a3f5600ea4cd3644b6210c9594eb0fa25c512f9e
workflow-type: tm+mt
source-wordcount: '813'
ht-degree: 69%
---

# Motore di misurazione dell’impatto

Il Motore di misurazione dell’impatto convalida se un’ottimizzazione implementata tramite l’area di lavoro Opportunità abbia effettivamente migliorato la tua visibilità IA, trasformando un consiglio implementato in un risultato misurabile e verificato.

Per i tipi di opportunità supportati, ad esempio **Recupera Visibilità dei contenuti, Aggiungi sommario e Aggiungi riepiloghi compatibili con LLM,** il motore di misurazione dell&#39;impatto misura automaticamente le prestazioni di ottimizzazione e mette in evidenza i risultati chiave in Opportunity Workspace. Quando viene implementata un’ottimizzazione idonea, Adobe Brand Visibility:

1. Acquisisce le prestazioni della linea di base prima di implementare l’ottimizzazione.
1. Implementa l’ottimizzazione negli URL selezionati.
1. Misura le prestazioni nel corso di un periodo di valutazione prefissato.
1. Confronta i risultati prima e dopo l’ottimizzazione.
1. Genera un’analisi di impatto nell’area di lavoro Opportunità.

Questo flusso di lavoro offre un’esperienza di ottimizzazione end-to-end, dalla fase del consiglio a quella dell’impatto quantificabile, con il minimo sforzo manuale. [Visualizza la procedura dettagliata della demo](https://experienceleague.adobe.com/en/docs/brand-visibility-learn/tutorials/measurement/how-does-the-impact-measurement-engine-work).

![Scheda Strategia nell’area di lavoro Opportunità dei risultati chiave e del processo di ottimizzazione di una strategia Recupera visibilità dei contenuti completata](/help/dashboards/opportunities/assets/impact-measurement-engine-overview.png)

![Riepilogo delle prestazioni illustrante i valori per linea di base, post-ottimizzazione e cambiamento insieme a un grafico della Tendenza del tasso di citazioni](/help/dashboards/opportunities/assets/impact-measurement-engine-performance-summary.png)

![Analisi dettagliata che mostra le metriche di visibilità dei contenuti e il raggruppamento delle prestazioni dei prompt](/help/dashboards/opportunities/assets/impact-measurement-engine-detailed-analysis.png)

![Tabella degli URL dalle prestazioni migliori, e raggruppamento dei Nuovi URL citati per piattaforma](/help/dashboards/opportunities/assets/impact-measurement-engine-top-url-performers.png)

## Domande frequenti

**Quanto tempo richiedono le misurazioni di ottimizzazione?**

Gli esperimenti “Recupera visibilità dei contenuti” richiedono solitamente circa due settimane. Durante questo periodo, il Motore di misurazione dell’impatto valuta continuamente l’ottimizzazione implementata prima di generare l’analisi dell’impatto.

**Come selezionare gli URL da sottoporre all’ottimizzazione?**

Per ottenere risultati significativi, è consigliabile includere almeno 20 URL dal filtro *URL ad alto potenziale* in ogni distribuzione. Il filtro *URL ad alto potenziale* identifica le pagine che molto probabilmente trarranno beneficio dall&#39;ottimizzazione. Nel caso di “Recupera visibilità dei contenuti”, si tratta di pagine che gli agenti IA hanno difficoltà a leggere e che presentano un traffico da IA agentica sufficiente ai fini di una misurazione affidabile.

Un campione di dimensioni maggiori consente di tenere conto della variabilità naturale delle risposte IA e produce risultati più affidabili. Per i clienti della versione di prova consigliamo, ove possibile, di implementare un massimo di 50 URL in una singola implementazione.

**Devo utilizzare il filtro URL ad alto impatto per implementare le ottimizzazioni?**

No. Puoi ottimizzare qualsiasi pagina. Tuttavia, le distribuzioni che includono *URL con un potenziale elevato* hanno più probabilità di qualificarsi per la misurazione dell&#39;impatto e produrre risultati significativi.

**In che modo il Motore di misurazione dell’impatto misura l’impatto dell’ottimizzazione?**

Quando implementi un’opportunità supportata come “Recupera visibilità dei contenuti”, il Motore di misurazione dell’impatto genera automaticamente un set dedicato di prompt di misurazione personalizzati in base agli URL selezionati. Questi prompt misurano le prestazioni correnti delle pagine prima che vengano ottimizzate e vengono quindi eseguiti nuovamente durante il periodo di post-ottimizzazione per quantificare le modifiche nelle risposte AI.

**Dove posso visualizzare i prompt di misurazione? Vengono conteggiati nella mia quota di prompt?**

I prompt di misurazione utilizzati per l’esperimento sono disponibili nella Strategia corrispondente all’interno dell’area di lavoro Opportunità. Questi prompt sono creati appositamente per l’esperimento e rimangono attivi solo durante il periodo di misurazione.

Per garantire una valutazione imparziale, questi vengono tenuti separati dalla libreria Prompt, non vengono conteggiati ai fini della quota Prompt e vengono automaticamente ritirati al termine del periodo di misurazione. In questo modo, le metriche di Presenza del brand in corso non verranno influenzate dagli esperimenti.

**Che tipo di informazioni fornisce il Motore di misurazione dell’impatto?**

Per le opportunità supportate, il motore di misurazione dell’impatto segnala principalmente le modifiche nella frequenza di citazioni, insieme a informazioni aggiuntive quali URL con prestazioni migliori, URL appena citati e prompt che mostrano prestazioni migliorate. Questi insight sono disponibili nella Strategia corrispondente creata nell’area di lavoro Opportunità.

**L’analisi dell’impatto fornisce insight su ogni URL dell’implentazione?**

No. Ogni pagina selezionata è ottimizzata, ma il Motore di misurazione dell’impatto può misurare solo pagine aventi dati sufficienti per produrre risultati affidabili. L’analisi utilizza un sottoinsieme rappresentativo degli URL implementati per riflettere l’impatto complessivo sull’ottimizzazione.

**La stagionalità potrebbe influire sui risultati dell’analisi?**

No. Il Motore di misurazione dell’impatto valuta un set fisso di prompt di misurazione prima e dopo l’implementazione, garantendo un confronto alla pari. Anche se la stagionalità può influenzare metriche quali il traffico sul sito web o la popolarità della pagina, non influisce sul tasso di citazione o sui miglioramenti della visibilità dei contenuti riportati dall’analisi dell’impatto.

**Perché non visualizzo un’analisi dell’impatto per la mia implementazione?**

L’analisi dell’impatto viene generata solo per le implementazioni idonee. Per essere idonea, un’implementazione deve:

* Includi almeno 20 URL dal filtro *URL ad alto potenziale* in una singola distribuzione.
* Essere per un&#39;opportunità supportata, ad esempio Recover Visibilità dei contenuti, Add Table of Contents e Add LLM-friendly Summary.

Se questi criteri non sono soddisfatti, le pagine verranno comunque ottimizzate, ma la strategia con analisi di impatto corrispondente potrebbe non essere generata in Opportunity Workspace.

**Posso modificare le mie pagine durante il periodo di misurazione?**

Consigliamo di evitare ulteriori modifiche ai contenuti delle pagine incluse nell’implementazione durante il periodo di misurazione. Mantenere queste pagine invariate garantisce che qualsiasi miglioramento misurato possa essere attribuito con sicurezza all’ottimizzazione implementata.
