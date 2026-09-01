---
title: Gestione dei brand
description: Scopri come utilizzare Gestione dei brand per creare i brand, configurare i mercati, gestire gli URL e le connessioni, e organizzare i prompt.
source-git-commit: 298beffb28570abcd06cc760fa624826d8a6809d
workflow-type: ht
source-wordcount: '1121'
ht-degree: 100%

---


# Gestione dei brand

La funzione Gestione dei brand offre un’area centralizzata in cui configurare e gestire i brand monitorati in Adobe Brand Visibility. Da qui puoi creare i brand, configurare i mercati rispetto ai quali monitorare il tuo brand, gestire siti web e alias, organizzare i prompt e tenere traccia di altri brand nel tuo stesso mercato.

In Adobe Brand Visibility, ogni funzione di Presenza del brand, Strategia di prompt, Libreria di prompt e Opportunità è associata a un brand.

![Pagina Gestione dei brand contenente l’elenco dei brand attivi e in sospeso](/help/dashboards/assets/brands-management-overview.png)

## Creare un brand {#create-a-brand}

Un brand rappresenta il business, il prodotto o l’organizzazione che desideri monitorare nelle risposte generate dall’IA.

Durante l’esperienza della versione di prova, nella fase di onboarding creerai un singolo brand. Nelle edizioni avanzate, Gestione dei brand supporta la creazione e la gestione di più brand.

Per creare un brand:

1. Passa a **Configurazione** > **Gestione dei brand**.
1. Seleziona **Crea brand**.
1. Inserisci il nome del brand.
1. Facoltativamente, specifica una descrizione.
1. Seleziona il settore.
1. Associa il brand a un sito web.
1. Seleziona **Crea**.

Puoi anche salvare un brand come **In sospeso** prima di attivarlo, se è necessaria un’ulteriore revisione.

![Procedura guidata “Aggiungi un brand” che mostra il passaggio “Informazioni di base” con nome del brand, descrizione e settore](/help/dashboards/assets/brands-management-create-brand.png)

## Configurare i mercati {#configure-markets}

I mercati definiscono dove Adobe Brand Visibility misura la tua Presenza del brand.

Ciascun mercato comprende quanto segue:

* Paese o area geografica
* Lingua
* Sito web

Puoi configurare più mercati per ogni brand per monitorare in che modo il brand viene visualizzato nelle diverse aree geografiche e lingue.

Durante la creazione di un mercato, le edizioni avanzate ti consentono inoltre di aggiungere facoltativamente un set iniziale di prompt con tecnologia Semrush.

![Finestra di dialogo “Aggiungi mercato” con le opzioni Paese, Lingua, Sito del mercato e un’opzione per aggiungere prompt suggeriti, con tecnologia Semrush](/help/dashboards/assets/brands-management-configure-markets.png)

## Gestire gli URL del brand {#manage-brand-urls}

Utilizza la scheda degli **URL** per gestire i siti web associati al tuo brand.

Gli URL del brand determinano i siti web associati da Adobe Brand Visibility al tuo brand durante il monitoraggio della Presenza del brand e la generazione di insight.

Ciascun URL ha uno dei seguenti stati:

| Stato | Descrizione |
|---|---|
| **Onboarding completato** | Il dominio è stato registrato con Adobe Brand Visibility. Adobe Brand Visibility può analizzare i contenuti del sito, generare opportunità di ottimizzazione all’interno del sito e connettere funzionalità basate su CDN come il Traffico agente e il Traffico da referral. |
| **Sito non registrato** | L’URL è associato al brand solo per il tracciamento delle citazioni. Adobe Brand Visibility non analizza il contenuto del sito né genera opportunità all’interno del sito fino al completamento dell’onboarding del dominio. |

### Aggiungere un URL {#add-a-url}

Aggiungi un URL per associare un ulteriore sito web al tuo brand.

L’aggiunta di un URL consente ad Adobe Brand Visibility di riconoscere le citazioni e le menzioni per quel sito web come parte della Presenza del tuo brand. Tuttavia, l’aggiunta dell’URL da sola **non** determina l’onboarding del dominio ai fini dell’analisi dei contenuti.

Alcuni esempi:

* Siti web locali
* Siti web dei prodotti
* Micrositi
* Profili social
* Origini contenuto da Earned Media

### Eseguire l’onboarding di un dominio {#onboard-a-domain}

L’onboarding di un dominio ne determina la registrazione con Adobe Brand Visibility ai fini dell’analisi dei contenuti e dell’ottimizzazione.

Quando si esegue l’onboarding di un dominio, Adobe Brand Visibility può:

* Eseguire la scansione e analizzare i contenuti del tuo sito web.
* Generare opportunità di ottimizzazione all’interno del sito.
* Connettere l’inoltro del registro CDN.
* Mettere in evidenza insight su traffico da IA agentica e traffico da referral.
* Misurare l’impatto delle ottimizzazioni implementate.

Durante la **versione di prova**, hai eseguito l’onboarding di **un dominio** come parte del processo di attivazione della versione di prova e di onboarding. Questo dominio diventa il sito web principale utilizzato per l’analisi dei contenuti per tutta la durata della versione di prova.

Nella **esperienza avanzata**, puoi eseguire l’onboarding di ulteriori domini dalla scheda degli **URL**. Se un URL mostra **Sito non registrato**, dovrai eseguire l’onboarding del dominio per sbloccare le funzionalità di analisi e ottimizzazione all’interno del sito.

>[!NOTE]
>
>Un URL può essere associato a un brand senza che ne sia stato eseguito l’onboarding. In questo stato, Adobe Brand Visibility utilizza l’URL per il tracciamento delle citazioni, ma l’analisi all’interno del sito, le opportunità di ottimizzazione e le funzionalità basate su CDN non sono disponibili fino al completamento dell’onboarding del dominio.

## Gestire le connessioni {#manage-connections}

Dopo aver eseguito l’onboarding di un dominio, puoi configurare connessioni aggiuntive per tale URL.

Per gestire le connessioni:

1. Passa a **Configurazione** > **Gestione dei brand**.
1. Seleziona un brand.
1. Apri la scheda degli **URL**.
1. Seleziona un URL con onboarding.
1. Fai clic su **Gestisci connessioni**.

Le connessioni disponibili dipendono dall’URL selezionato.

![Riga dell’URL con onboarding con in evidenza il pulsante Gestisci connessioni](/help/dashboards/assets/brands-management-manage-connections-button.png)

![Finestra di dialogo Gestisci connessioni con le schede Configurazione CDN, Google Search Console e Analytics](/help/dashboards/assets/brands-management-manage-connections-modal.png)

### Configurazione CDN {#cdn-configuration}

Configura la tua CDN per abilitare le funzionalità di analisi del sito web e il traffico IA.

Dalla scheda Configurazione CDN puoi:

* Verificare che Adobe Brand Visibility possa accedere alle tue pagine pubbliche.
* Configurare l’inoltro del registro CDN per abilitare gli insight sul traffico da IA agentica e sul traffico da referral.
* Configura l’indirizzamento per supportare le implementazioni dell’ottimizzazione basate su edge. Per ulteriori dettagli, consulta [Ottimizzazione nella rete edge](/help/dashboards/optimize-at-edge/overview.md).

Per ogni funzionalità vengono visualizzati lo stato della connessione e l’avanzamento della configurazione. Per ulteriori dettagli, consulta [Inoltro dei registri BYOCDN](/help/overview/log-forwarding/log-forwarding-overview.md).

### Google Search Console {#google-search-console}

Connetti Google Search Console per arricchire Adobe Brand Visibility con i dati sulle prestazioni di ricerca.

Dopo aver collegato l’account, Adobe Brand Visibility può utilizzare le metriche di Google Search Console per fornire ulteriore contesto a fini di opportunità di ottimizzazione e prestazioni di ricerca. Per ulteriori dettagli, consulta [Google Search Console](/help/dashboards/customer-configuration.md#google-console).

### Analytics {#analytics}

Connetti il tuo fornitore della soluzione di analisi per misurare l’impatto sul business del traffico basato sull’IA.

I fornitori supportati includono:

* [Adobe Analytics](/help/dashboards/adobe-analytics-integration.md)
* [Google Analytics 4](/help/dashboards/google-analytics-integration.md)

Le integrazioni di Analytics consentono la generazione di rapporti su traffico da referral, coinvolgimento, conversioni ed entrate attribuiti al traffico generato dall’IA.

## Gestire alias {#manage-aliases}

Gli alias rappresentano nomi alternativi del tuo brand che potrebbero essere visualizzati nelle risposte generate dall’IA.

Ad esempio, puoi configurare abbreviazioni, nomi di prodotti o varianti di brand di uso comune come alias. Le menzioni di questi alias vengono attribuite al brand principale durante il calcolo della Presenza del brand.

![Scheda degli Alias del brand che mostra come non sia stato configurato nessun alias del brand](/help/dashboards/assets/brands-management-aliases.png)

## Gestire le categorie {#manage-categories}

Le categorie organizzano i prompt di un brand nei propri mercati. Offrono un modo coerente di organizzare, filtrare e creare rapporti su prompt correlati, indipendentemente dal mercato in cui vengono tracciati.

Ogni categoria contiene una raccolta di prompt raggruppati secondo un tema comune.

* Nell’**esperienza della versione di prova**, i prompt sono organizzati in **Argomenti**.
* Nell’**esperienza avanzata**, gli **Argomenti** sono rinominati **Sottocategorie**, offrendo una struttura organizzativa più flessibile e mantenendo la stessa relazione con le categorie.

Utilizza la scheda **Categorie** per:

* Creare e gestire le categorie.
* Creare e gestisre gli argomenti (versione di prova) o le sottocategorie (esperienza avanzata).
* Visualizzare il numero di prompt assegnati a ciascuna categoria.
* Visualizzare i mercati in cui vengono tracciati i prompt nella categoria.

### Creare una categoria {#create-a-category}

Per creare una categoria:

1. Passa a **Configurazione** > **Gestione dei brand**.
1. Seleziona il brand che desideri gestire.
1. Apri la scheda **Categorie**.
1. Seleziona **Aggiungi categoria**.
1. Inserisci un nome per la categoria.
1. Salva le modifiche.

>[!NOTE]
>
>Le categorie sono disponibili sia nella versione di prova che nelle esperienze avanzate. Nell’esperienza avanzata, gli **Argomenti** sono rinominati **Sottocategorie**. Gli argomenti esistenti vengono mantenuti e visualizzati come sottocategorie all’interno della categoria corrispondente dopo l’aggiornamento.

![Scheda Gestisci le categorie con un elenco di categorie, conteggi dei prompt e mercati](/help/dashboards/assets/brands-management-categories.png)

## Tenere traccia di altri brand {#track-other-brands}

Puoi configurare altri brand per fornire contesto per la tua Presenza del brand.

Per ciascun brand tracciato, specifica:

* Nome del brand
* Sito web

Il tracciamento di altri brand consente a Presenza del brand di confrontare le tue prestazioni rispetto ad altri brand nello stesso mercato.

![Scheda di tracciamento di altri brand con opzioni per caricare un CSV o aggiungere un altro brand](/help/dashboards/assets/brands-management-track-other-brands.png)
