---
title: Gestione dei brand
description: Scopri come utilizzare Gestione dei brand per creare i brand, configurare i mercati, gestire gli URL e le connessioni, e organizzare i prompt.
source-git-commit: ec33d042e340f9fceaaf10721fce2681b4fe09a5
workflow-type: ht
source-wordcount: '2907'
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

### Analisi {#analytics}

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

## Gestire i tag personalizzati {#manage-custom-tags}

>[!IMPORTANT]
>
>I tag personalizzati sono disponibili solo per i clienti con un abbonamento a pagamento per Adobe Brand Visibility.

Con i tag personalizzati puoi etichettare i prompt nella tua libreria di prompt con i termini che preferisci. In aggiunta alla categoria e alla sottocategoria già disponibili in ogni prompt, potrai quindi utilizzare i tag personalizzati per individuare, filtrare e gestire gruppi di prompt rilevanti per il tuo team.

Puoi creare e gestire i tag per ogni brand in **Gestione dei brand**. Puoi assegnarli ai prompt nella **libreria di prompt** oppure durante il tracciamento di nuovi prompt da **Panoramica sulla visibilità**, **Ricerca prompt** e **Confronto di mercato**.

### Cosa sono i tag personalizzati? {#what-are-custom-tags}

Un tag personalizzato è un’etichetta che puoi definire e associare ai prompt. Ogni prompt può avere diversi tag, e lo stesso tag può essere utilizzato per più prompt.

I tag possono avere due livelli:

* **Tag**: etichetta di livello superiore, ad esempio Linea di prodotti.
* **Tag secondario**: etichetta nidificata sotto un tag, ad esempio Linea di prodotti › Espresso e Linea di prodotti › Birra fredda.

I tag appartengono a un brand. Quando crei un tag, devi scegliere i mercati del brand (paese e lingua) in cui è disponibile.

#### Confronto tra tag personalizzat e categorie {#custom-tags-compared-with-categories}

Di seguito è riportato un breve confronto tra categorie e tag personalizzati:

|  | Categoria e sottocategoria | Tag personalizzati |
|---|---|---|
| **Scopo** | Raggruppare i prompt in base a un’area comune di interesse. | Etichettare i prompt in base alle dimensioni necessarie per il tuo team. |
| **Elemento obbligatorio** | Ogni prompt ha una categoria. La sottocategoria è facoltativa. | Facoltativo. |
| **Quanti elementi per prompt** | Una categoria e al massimo una sottocategoria. | Diversi tag per prompt. |
| **Posizione in cui puoi gestirli** | La scheda **Categorie** in Gestione dei brand. | La scheda **Tag** in Gestione dei brand. |

Utilizza i tag personalizzati per:

* Raggruppare i prompt in base alle esigenze del tuo team (indipendentemente dalla loro categoria).
* Filtrare la libreria di prompt in base ai prompt che appartengono a un gruppo specifico.
* Applicare un’etichetta a più prompt contemporaneamente o rimuoverla.
* Mantenere la terminologia della tua organizzazione quando importi o esporti i prompt come CSV.
* Etichettare i nuovi prompt mentre ne tieni traccia, in modo che siano organizzati dall’inizio.

### Funzionamento dei tag personalizzati {#how-custom-tags-work}

* Un amministratore crea tag e tag secondari per un brand in **Gestione dei brand**.
* Gli utenti assegnano tag ai prompt nella **libreria di prompt**: un prompt alla volta, in blocco o tramite importazione di CSV.
* Quando tieni traccia dei nuovi prompt da **Panoramica sulla visibilità**, **Ricerca prompt** o **Confronto di mercato**, puoi aggiungere tag nella stessa finestra di dialogo.
* Nella libreria di prompt, la colonna **Tag** mostra i tag di ogni prompt e il filtro **Tag** limita l’elenco ai prompt con i tag che hai scelto.

Quando utilizzi i tag personalizzati, tieni presente quanto segue:

* Per creare, modificare o eliminare i tag, vai a **Configurazione** > **Gestione dei brand**, apri un brand e seleziona la scheda **Tag**.
* Per assegnare i tag ai prompt e filtrare per tag, vai a **Gestione dei prompt** > **Libreria di prompt**.

Per gestire i tag o modificare i tag nei prompt devi disporre dell’autorizzazione per modificare la configurazione del brand. Gli utenti senza autorizzazione possono visualizzare i tag, ma non modificarli.

### Gestire i tag in Gestione dei brand {#manage-tags-in-brands-management}

Nella scheda **Tag** sono elencati tutti i tag del brand. Per ogni tag, la tabella mostra quanto segue:

* **Nome**: nome del tag. Espandi un tag per visualizzarne i tag secondari.
* **Prompt**: numero di prompt che utilizzano il tag. Nel caso di un tag con tag secondari, sono inclusi i prompt a cui sono stati assegnati tag e i relativi tag secondari.
* **Mercati**: mercati in cui il tag è disponibile.
* **Azioni**: modifica o eliminazione del tag.

Utilizza il campo di ricerca sopra la tabella per trovare un tag in base al nome.

![Scheda Tag in Gestione dei brand in cui sono elencati tag e tag secondari con il numero di prompt, i mercati e le azioni di modifica ed eliminazione](/help/dashboards/assets/brands-management-tags-tab.png)

#### Creare un tag {#create-a-tag}

Per creare un tag:

1. Vai a **Configurazione** > **Gestione dei brand**.
1. Seleziona l’icona di modifica sul brand.
1. Seleziona la scheda **Tag**.
1. Seleziona **Aggiungi tag**.
1. In **Nome**, inserisci il nome del tag.
1. In **Mercati**, seleziona i mercati in cui il tag deve essere disponibile. L’opzione **Tutti i mercati** è selezionata per impostazione predefinita.
1. Lascia l’opzione **Tag principale** impostata su **Nessuno (tag di livello principale)**.
1. Seleziona **Salva**.

![Finestra di dialogo Aggiungi tag con il nome Linea di prodotti, tutti i mercati selezionati e nessun tag principale](/help/dashboards/assets/brands-management-tags-add-tag.png)

#### Creare un tag secondario {#create-a-sub-tag}

Segui i passaggi per creare un tag e in **Tag principale** seleziona il tag a cui appartiene il nuovo tag secondario.

![Finestra di dialogo Aggiungi tag con il nome Espresso e l’opzione Linea di prodotti selezionata come tag principale](/help/dashboards/assets/brands-management-tags-add-sub-tag.png)

#### Regole per il nome del tag {#tag-name-rules}

Quando aggiungi il nome di un tag, tieni presente le seguenti regole:

* Un nome può contenere fino a 100 caratteri.
* I nomi possono contenere lettere, numeri, spazi e i seguenti caratteri: `. & - $ + ' # , ?`
* Qualsiasi altro carattere viene sostituito da uno spazio. Se ciò modifica il nome, la finestra di dialogo mostra come verrà salvato, ad esempio `Will be saved as "Espresso Ristretto"`.
* Alcuni nomi sono riservati alle etichette dei prompt incorporati e non possono essere utilizzati: categoria, tag, intento, origine, tipo e origine.

#### Modificare un tag {#edit-a-tag}

Per modificare un tag:

1. Nella scheda **Tag**, seleziona l’icona di modifica accanto al tag.
1. Modifica l’opzione **Nome**, **Mercati** o **Tag principale**.
1. Seleziona **Salva**.

Puoi spostare un tag secondario in un tag principale diverso o impostarlo come tag di livello principale selezionando **Nessuno (tag di livello principale)**. Un tag che dispone di tag secondari non può essere spostato sotto un altro tag.

Quando rinomini un tag, i prompt che lo utilizzano mantengono il tag e mostrano il nuovo nome.

>[!IMPORTANT]
>
>Se cancelli un mercato in **Mercati**, il tag e i relativi tag secondari verranno eliminati definitivamente in tale mercato. I prompt in tale mercato perdono il tag. Adobe Brand Visibility ti chiederà di confermare prima di eliminare il mercato.

![Finestra di dialogo Modifica tag in cui viene mostrato un nome che verrà salvato con una barra sostituita da uno spazio](/help/dashboards/assets/brands-management-tags-edit-tag.png)

#### Eliminare un tag {#delete-a-tag}

Per eliminare un tag:

1. Nella scheda **Tag**, seleziona l’icona di eliminazione accanto al tag.
1. Rivedi il messaggio di conferma. Sono elencati i mercati da cui viene eliminato il tag, eventuali tag secondari eliminati insieme a esso e il numero di prompt che lo utilizzano.
1. Seleziona **Elimina**.

L’eliminazione di un tag ne comporta la rimozione da tutti i prompt che lo utilizzano. I prompt stessi non vengono eliminati e mantengono gli altri tag. L’eliminazione di un tag comporta anche l’eliminazione di tutti i suoi tag secondari.

![Finestra di dialogo di conferma Elimina tag in cui sono elencati il mercato e il numero di prompt che utilizzano il tag](/help/dashboards/assets/brands-management-tags-delete-tag.png)

### Assegnare tag nella libreria di prompt {#assign-tags-in-the-prompt-library}

Per assegnare i tag nella libreria di prompt, vai a **Gestione dei prompt** > **Libreria di prompt** e seleziona il brand e il mercato. Nella colonna **Tag** sono mostrati i tag di ogni prompt. Quando un prompt contiene più tag di quanti ne possano essere visualizzati nella colonna, seleziona **+ altri** per visualizzarli tutti.

![Libreria di prompt con una colonna Tag, un filtro Tag e i pulsanti Assegna tag e Rimuovi tag](/help/dashboards/assets/brands-management-tags-prompt-library.png)

#### Aggiungere tag a un prompt {#add-tags-to-one-prompt}

Per aggiungere tag a un prompt specifico:

1. Nella riga del prompt, seleziona **Modifica**.
1. In **Tag**, cerca un tag e selezionalo. Ripeti l’operazione per aggiungere altri tag.
1. Per rimuovere un tag, seleziona la **x** sulla relativa etichetta.
1. Seleziona **Salva**.

Puoi anche aggiungere tag quando crei un prompt con **Aggiungi prompt**.

![Finestra di dialogo Modifica prompt con il campo Tag e due tag selezionati](/help/dashboards/assets/brands-management-tags-edit-prompt.png)

#### Creare un tag durante la modifica di un prompt {#create-a-tag-while-you-edit-a-prompt}

Se il tag che necessiti non esiste ancora, puoi crearlo senza uscire dalla finestra di dialogo:

1. In **Tag**, seleziona **Crea tag**.
1. Nel pannello **Nuovo tag**, inserisci un **Nome** e, per un tag secondario, scegli un **Tag principale**.
1. Seleziona **Crea tag**. Il nuovo tag viene aggiunto al prompt.

Un tag creato in questo modo è disponibile nel mercato corrente. Per renderlo disponibile in altri mercati, modificalo in **Gestione dei brand**.

![Finestra di dialogo Modifica tag con il pannello Nuovo tag aperto](/help/dashboards/assets/brands-management-tags-create-tag-inline.png)

#### Aggiungere tag in molti prompt o rimuoverli {#add-or-remove-tags-on-many-prompts}

Utilizza **Assegna tag** e **Rimuovi tag** per modificare i tag in molti prompt in un unico passaggio.

1. Scegli i prompt:
   * Per modificare prompt specifici, seleziona le relative caselle di controllo. I pulsanti mostrano il numero di prompt selezionati, ad esempio **Assegna tag (4)**.
   * Per modificare ogni prompt nella vista corrente, non selezionare alcuna casella di controllo. La modifica si applica a tutti i prompt che corrispondono alla tua ricerca e ai tuoi filtri correnti.
1. Seleziona **Assegna tag** o **Rimuovi tag**.
1. La finestra di dialogo conferma il numero di prompt a cui si applica la modifica. Seleziona i tag da aggiungere o rimuovere.
1. Seleziona **Assegna** o **Rimuovi**.

Al termine dell’aggiornamento, nella finestra di dialogo viene visualizzato il numero di prompt aggiornati, invariati o non riusciti, con l’indicazione del motivo. Se l’intero aggiornamento non riesce, seleziona **Riprova**.

![Finestra di dialogo Assegna tag con un tag selezionato per 4 prompt](/help/dashboards/assets/brands-management-tags-assign-tags.png)

![Finestra di dialogo Tag aggiornati in cui è mostrato il numero di prompt aggiornati, invariati e non riusciti](/help/dashboards/assets/brands-management-tags-assign-tags-result.png)

#### Filtrare i prompt in base al tag {#filter-prompts-by-tag}

Per filtrare i prompt in base al tag:

1. Nella libreria di prompt apri il filtro **Tag**.
1. Seleziona uno o più tag.

Nell’elenco sono mostrati i prompt che hanno **uno qualsiasi** dei tag selezionati. Quando selezioni un tag che presenta tag secondari, l’elenco include anche i prompt a cui sono stati assegnati tali tag secondari. Per rimuovere un tag dal filtro, seleziona la **x** sulla relativa etichetta.

#### Importare ed esportare tag in formato CSV {#import-and-export-tags-with-csv}

* **Esporta CSV** include una colonna **tag** con i tag di ogni prompt.
* **Importa CSV** legge una colonna **tag** facoltativa. Le altre colonne sono **prompt** e **categoria** (obbligatoria) e **sottocategoria** (facoltativa).

Nella colonna **tag**:

* Separa i tag con un punto e virgola (`;`).
* Scrivi un tag secondario come `Tag > Sub-tag`.

Esempio: `Product line > Espresso; Campaign > Holiday 2026`

Se un tag presente nel file non esiste ancora, verrà creato durante l’importazione.

### Assegnare i tag durante il tracciamento dei prompt {#assign-tags-when-you-track-prompts}

Quando tieni traccia di un argomento da **Panoramica sulla visibilità**, **Ricerca prompt** o **Confronto di mercato**, nello stesso passaggio puoi anche assegnare dei tag ai nuovi prompt. Non è più necessario aprire la libreria di prompt in seguito per assegnare loro i tag.

1. Apri **Panoramica sulla visibilità**, **Ricerca prompt** o **Confronto di mercato**.
1. Nella riga di un argomento o di un prompt, seleziona **Traccia**.

   ![Tabella degli argomenti di confronto di mercato con un pulsante Traccia su ogni riga](/help/dashboards/assets/brands-management-tags-market-comparison-track.png)

1. Nella finestra di dialogo, seleziona i prompt da aggiungere, quindi scegli **Brand**, **Mercato**, **Lingua** e **Categoria**. Il campo **Tag** viene visualizzato dopo aver scelto il brand e il mercato.
1. Seleziona uno o più tag in **Tag**. Puoi anche selezionare **Crea tag** per creare un nuovo tag.
1. Seleziona **Aggiungi prompt**.

![Aggiungi argomento alla finestra di dialogo di configurazione con il campo Tag e un tag selezionato](/help/dashboards/assets/brands-management-tags-track-dialog.png)

Nota bene:

* I tag selezionati vengono applicati a **tutti** i prompt aggiunti in quel passaggio. Per assegnare ai prompt tag diversi, tienine traccia separatamente o modificane i tag in un secondo momento nella libreria di prompt.
* I tag sono specifici per un brand e un mercato. Se modifichi il brand o il mercato nella finestra di dialogo, i tag selezionati vengono cancellati.
* Se un prompt tracciato è già presente nella libreria di prompt, i relativi tag vengono sostituiti con i tag selezionati nella finestra di dialogo. Se non selezioni alcun tag, i tag personalizzati esistenti vengono rimossi.

### Limiti dei tag personalizzati {#custom-tag-limits}

| Limite | Valore |
|---|---|
| Lunghezza nome tag | 100 caratteri |
| Livelli di tag | Tag e un livello di tag secondario |
| Tag per prompt | 50, incluse la categoria e la sottocategoria del prompt |
| Tag in un filtro della libreria di prompt | 50 |

Per ulteriori informazioni sulla libreria di prompt, consulta [Libreria di prompt](/help/dashboards/prompt-management.md#prompt-library).

## Tenere traccia di altri brand {#track-other-brands}

Puoi configurare altri brand per fornire contesto per la tua Presenza del brand.

Per ciascun brand tracciato, specifica:

* Nome del brand
* Sito web

Il tracciamento di altri brand consente a Presenza del brand di confrontare le tue prestazioni rispetto ad altri brand nello stesso mercato.

![Scheda di tracciamento di altri brand con opzioni per caricare un CSV o aggiungere un altro brand](/help/dashboards/assets/brands-management-track-other-brands.png)
