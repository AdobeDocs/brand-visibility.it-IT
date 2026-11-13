---
title: Aggiornamento contenuti
description: Scopri in che modo Adobe Brand Visibility identifica i post di blog informativi obsoleti e ti aiuta a rivedere e distribuire paragrafi di apertura aggiornati.
feature: Opportunities
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
subfeature_v2:
  - id: bbfc1b77-44c5-4fe8-b65f-ec160fe0d021
    internal-label: Content optimization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: a21d531c6f1d460368819b3f6610006208b0fbea
workflow-type: tm+mt
source-wordcount: '1443'
ht-degree: 0%
---

# Aggiornamento contenuti

I motori di ricerca e i motori di risposta AI favoriscono i contenuti correnti. Quando un post di blog informativo va avanti mesi senza un aggiornamento, può scivolare nelle classifiche di ricerca, essere citato meno spesso nelle risposte generate dall’intelligenza artificiale e inviare meno traffico da referral al tuo sito. Content Freshness trova i tuoi post di blog informativi obsoleti e offre a ciascuno un aggiornamento con miglioramenti GEO, ad esempio, che includono la parola chiave target e un collegamento di prodotto rilevante, senza modificare il significato del post. Supporta sia SEO (classificazione nella ricerca tradizionale) che GEO (ottimizzazione dei motori generativi: citati dai motori di risposta AI).

## Requisiti per l’utilizzo dell’aggiornamento dei contenuti

L&#39;aggiornamento dei contenuti è attualmente disponibile per i clienti che soddisfano **tutti e tre** dei seguenti requisiti:

- **Dimensione sito Web:** Il sito Web contiene meno di 10.000 pagine.
- **Tipo di azienda:** L&#39;azienda non opera nel commercio elettronico.
- **Contenuto blog:** il sito Web include un blog.

Questi requisiti determinano l’idoneità all’Aggiornamento dei contenuti. All’interno di un sito web idoneo, i suggerimenti si concentrano sulle pagine di blog informativi, come descritto di seguito.

>[!NOTE]
>
>La distribuzione è disponibile solo per i suggerimenti idonei sui siti configurati per la distribuzione Adobe Experience Manager as a Cloud Service. Devi disporre delle autorizzazioni necessarie per aggiornare il contenuto interessato.

## Quali sono le pagine principali

Adobe Brand Visibility classifica le pagine del sito in base all’intento di ricerca, in modo che l’impegno si adatti alla posizione con maggiore impatto. L&#39;aggiornamento dei contenuti si concentra sulle pagine di blog informativi: post scritti per rispondere a una domanda o spiegare un argomento. Si tratta delle pagine a cui le persone e i motori di risposta AI si rivolgono per ottenere informazioni, in modo da mantenerle attuali per la visibilità. Non sono incluse le pagine di prodotti, le pagine di destinazione e le pagine di utilità, come le inserzioni per autori e categorie.

## Come viene selezionata una pagina obsoleta per l’ottimizzazione

1. **Trovare l&#39;ultimo aggiornamento reale.** Adobe Brand Visibility legge più segnali &quot;ultimo aggiornamento&quot; pubblicati dal sito per determinare la data più affidabile:
   - Date sulla pagina stessa: dati strutturati (schema.org dateModified), metatag e date visibili &quot;Aggiornate il&quot; nel corpo del post. Le date nelle barre laterali, negli elenchi di post correlati e nei piè di pagina vengono ignorate.
   - Data dell’ultima modifica segnalata dal server web.
   - La data dell’ultima modifica nella mappa del sito XML.

   Adobe Brand Visibility utilizza l’origine più affidabile disponibile. Se tale origine mostra più di una data, viene utilizzata quella meno recente, in modo che una modifica minore in un’altra parte della pagina non nasconda il contenuto obsoleto. Se una pagina mostra solo la data di pubblicazione originale, viene utilizzata tale data.
2. **Ignora le ripubblicazioni a livello di sito.** Quando la maggior parte del sito sembra essere stata aggiornata contemporaneamente (almeno il 70% delle pagine nella mappa del sito nella stessa finestra di 30 giorni), in genere si tratta di una ripubblicazione o migrazione di CMS, anziché di aggiornamenti di contenuti reali. In tal caso, le date del server e della sitemap vengono messe da parte, pertanto una ripubblicazione in blocco non può aggiornare l’aspetto delle pagine obsolete.
3. **Contrassegna pagine non aggiornate.** Una pagina viene considerata obsoleta quando il suo ultimo aggiornamento effettivo risale a più di 90 giorni prima. Le pagine senza data non vengono contrassegnate a meno che una ripubblicazione a livello di sito non ne cancelli le date. Queste pagine sono ancora contrassegnate in modo che vengano riviste.
4. **Scegliere l&#39;elemento da aggiornare.** Adobe Brand Visibility aggiorna il paragrafo di apertura del post, che imposta il contesto per i lettori, i motori di ricerca e i motori di risposta AI.

## Che forma ha ogni aggiornamento

- **Parola chiave primaria:** Adobe Brand Visibility raggruppa le pagine in cluster di argomenti in base alle ricerche da esse eseguite. Il cluster a cui appartiene un post fornisce la sua parola chiave primaria, pertanto l’aggiornamento rafforza l’argomento per il quale la pagina è già rilevante. I nomi dei marchi (tuoi o di quelli dei tuoi concorrenti) e i termini di bassa qualità vengono filtrati. Se un post non appartiene a un cluster di argomenti, viene ignorato anziché ricevere una parola chiave intuita.
- **Intento di ricerca:** nelle pagine di conversione, ad esempio il prodotto e le pagine di destinazione, un paragrafo di apertura aggiornato non è ciò che sposta l&#39;ago, pertanto tali pagine non vengono aggiornate. L’aggiornamento dei contenuti si concentra invece sulle pagine di blog informativi. Lì, il contenuto corrente corrisponde a quello che i ricercatori e i motori di risposta di IA si aspettano e il collegamento di prodotto aggiunto guida i lettori verso le pagine che convertono.
- **Collegamento prodotto interno:** Adobe Brand Visibility aggiunge un collegamento dal paragrafo aggiornato a una delle pagine di prodotto o servizio pertinenti, collegando il contenuto informativo alle pagine da convertire. Seleziona il collegamento in base all’argomento adatta per primo, quindi al valore aziendale e alla domanda di ricerca, quindi alla naturalezza con cui il collegamento si legge nella frase. Se il paragrafo è già collegato a una pagina di prodotto appropriata, il collegamento viene mantenuto. Ogni collegamento è etichettato come pertinente o necessita di revisione.

## Consegna

Un paragrafo di apertura aggiornato che mantiene frasi, voce, lunghezza, fatti e collegamenti esistenti e aggiunge solo la parola chiave primaria e il collegamento del prodotto. Segue le linee guida del tuo marchio quando vengono fornite e il linguaggio che utilizzi già non viene mai trattato come un problema.

Ogni aggiornamento viene rivisto automaticamente prima che venga visualizzato. Deve essere sicuro, coerente con i fatti nell&#39;originale, sull&#39;argomento e mantenere tutti i tuoi collegamenti originali. È anche segnato sull&#39;uso delle parole chiave, la qualità di scrittura, la fedeltà all&#39;originale e l&#39;adattamento del collegamento. Un aggiornamento insufficiente ottiene un ulteriore tentativo. Ogni suggerimento mostra:

- Un livello di qualità: **Pronto per Autofix** (pronto per la distribuzione) o **Da rivedere** (da controllare prima della distribuzione). Gli aggiornamenti che non soddisfano la barra di qualità non vengono mai visualizzati. Un suggerimento è &quot;Autofix-ready&quot; (Pronto per Autofix) solo quando il suo collegamento di prodotto è rilevante e viene valutato in alto su ogni misura. Un suggerimento senza un collegamento di prodotto può raggiungere al massimo la &quot;revisione necessaria&quot;.
- Il collegamento del prodotto e la relativa etichetta (pertinente o da rivedere).
- La parola chiave primaria e la classificazione di ricerca corrente della pagina.

La priorità dei suggerimenti dipende dalla domanda di ricerca per l’argomento (la prima più elevata), quindi dal momento in cui viene eseguito l’ultimo aggiornamento (la prima più vecchia), in modo che le opportunità più grandi vengano visualizzate nella parte superiore.

## Revisione e implementazione

Per ogni suggerimento è possibile:

- **Modifica prima della distribuzione:** è possibile modificare il paragrafo aggiornato prima della distribuzione. La modifica viene salvata insieme al suggerimento originale. Per proteggere il sito, una modifica può contenere solo testo e i collegamenti suggeriti. La distribuzione rimane disabilitata per una modifica che non può essere applicata in modo sicuro, ad esempio se è troppo lunga, contiene altra formattazione o se il suggerimento è stato rigenerato dopo aver apportato la modifica.
- **Distribuzione in AEM as a Cloud Service:** è possibile distribuire sia suggerimenti &quot;Pronti per correzione automatica&quot; che suggerimenti &quot;Da rivedere&quot;. Adobe Brand Visibility apporta la modifica più piccola possibile in AEM, la sottopone a test su una copia del sito e conferma che il testo aggiornato venga visualizzato nella pagina sottoposta a rendering prima di applicarlo al sito live.

## Implementazione dell’ottimizzazione

L’aggiornamento dei contenuti applica gli aggiornamenti approvati direttamente al contenuto della pagina in Adobe Experience Manager. Aggiorna il campo del contenuto che contiene il paragrafo di apertura, in modo che l’aggiornamento diventi parte del contenuto creato anziché una versione separata trasmessa al server Edge di.

La distribuzione è disponibile solo per i suggerimenti idonei sui siti configurati per la distribuzione Adobe Experience Manager as a Cloud Service. Devi disporre delle autorizzazioni necessarie per aggiornare il contenuto interessato.

1. Seleziona i suggerimenti da applicare.
2. Selezionare **Distribuisci ottimizzazioni**.
3. Rivedi gli aggiornamenti selezionati nella finestra di dialogo di revisione della distribuzione.
4. Selezionare **Distribuisci all&#39;origine** per inviare gli aggiornamenti.

>[!NOTE]
>
>La distribuzione di un’ottimizzazione dell’aggiornamento dei contenuti aggiorna l’ambiente di authoring di AEM. Non pubblica automaticamente le modifiche sul sito live.

### Revisione delle modifiche in AEM

Verifica il risultato della distribuzione per ogni suggerimento selezionato. Se non è stato possibile applicare un suggerimento, controlla il motivo segnalato prima di riprovare. La selezione di più suggerimenti non significa che ogni aggiornamento sia stato distribuito correttamente.

Dopo una distribuzione corretta, apri la pagina interessata in AEM Author. Rivedi il paragrafo di apertura aggiornato nel contesto della pagina intera, inclusa la sua formulazione, l’utilizzo delle parole chiave e qualsiasi collegamento di prodotto o servizio.

### Pubblicazione del contenuto aggiornato

Se l’aggiornamento è soddisfacente, segui il flusso di lavoro abituale di revisione, approvazione e pubblicazione di AEM.

Fino a quando il contenuto aggiornato non viene pubblicato, l’aggiornamento rimane nell’ambiente di authoring. Una volta pubblicata, diventa parte della pagina pubblica. Gli aggiornamenti dei contenuti Source sono disponibili sia per le persone che per gli agenti di intelligenza artificiale, anziché essere limitati agli agenti di intelligenza artificiale.

Apri la pagina pubblica per confermare che il paragrafo aggiornato è visibile. I motori di ricerca e i motori di risposta AI potrebbero impiegare del tempo per scoprire l’aggiornamento pubblicato.

### Ripristino di un aggiornamento

Se si ripristina un aggiornamento, viene ripristinato il contenuto precedente in AEM Author. Rivedi il paragrafo ripristinato prima di pubblicarlo.

Se l’aggiornamento è già stato pubblicato, pubblica il contenuto ripristinato tramite il flusso di lavoro AEM abituale in modo che la modifica venga riportata anche sul sito live. Il solo ripristino del contenuto nell’ambiente di authoring non aggiorna la pagina pubblicata.
