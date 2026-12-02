---
title: Integrazione di Adobe Commerce
description: Scopri come collegare Adobe Commerce Cloud o on-premise, [!DNL Adobe Commerce as a Cloud Service], Adobe Commerce Optimizer o un catalogo di terze parti a [!DNL Adobe Brand Visibility].
role: Admin, User
recommendations: noCatalog
source-git-commit: d30d8e3a0003dfea811590b3e56868a2b3f1a6cb
workflow-type: tm+mt
source-wordcount: '952'
ht-degree: 2%
---

# Connetti il catalogo Commerce a [!DNL Adobe Brand Visibility]

Connetti un catalogo commerciale a [!DNL Adobe Brand Visibility] per esaminare le opportunità del catalogo e gestire le ottimizzazioni approvate. I passaggi di connessione dipendono dalla posizione in cui viene gestito il catalogo.

## Scegli un percorso di connessione

Utilizza l’attività che corrisponde all’origine del catalogo:

[!DNL Adobe Commerce] sull&#39;infrastruttura cloud o sul catalogo locale, un catalogo [!DNL Adobe Commerce Optimizer] o un catalogo di terze parti acquisito in [!DNL Adobe Commerce Optimizer]

- [[!DNL Adobe Commerce Cloud] o una distribuzione locale oppure  [!DNL Adobe Commerce as a Cloud Service]](#connect-your-adobe-commerce-cloud-or-on-premises-catalog)
- [[!DNL Adobe Commerce Optimizer]](#connect-your-adobe-commerce-optimizer-or-third-party-commerce-catalog)
- [Piattaforma commerce di terze parti](https://experienceleague.adobe.com/en/docs/commerce/abv-integration/third-party-commerce/third-party-commerce)

## Prerequisiti comuni

Prima di connettere un catalogo, verifica quanto segue:

- L&#39;organizzazione dispone del provisioning per [!DNL Adobe Brand Visibility].
- Sai a quale marchio e visualizzazione store connetterti, incluso l’URL della vetrina.
- I dati del catalogo e della vetrina sono accessibili tramite l’architettura commerce selezionata.
- È possibile sapere se si sta configurando un ambiente sandbox o di produzione e il catalogo e [!DNL Adobe Brand Visibility] utilizzano l&#39;ambiente previsto.
- Un amministratore Commerce può fornire dettagli di accesso specifici per l’architettura. Per [!DNL Adobe Commerce Optimizer], coordinati con il tuo Technical Account Manager per completare la connessione tenant.

## Connetti il tuo catalogo Adobe Commerce Cloud o on-premise o [!DNL Adobe Commerce as a Cloud Service] {#connect-your-adobe-commerce-cloud-or-on-premises-catalog}

Configura una connessione per la visualizzazione archivio in modo che [!DNL Adobe Brand Visibility] possa accedere al catalogo [!DNL Adobe Commerce]. Prepara l’URL per la visualizzazione store, l’ID ambiente, il codice del sito web, il codice store e il codice per la visualizzazione store.

1. In [!DNL Adobe Brand Visibility], nella barra a sinistra, vai a **[!UICONTROL Configurazione]** > **[!UICONTROL Gestione marchi]**.
1. Trova il brand da configurare, quindi fai clic sulla relativa icona a forma di matita.

   ![Scheda marchio nella gestione Marchi con l&#39;icona di modifica della matita evidenziata](assets/brand-management-edit-icon.png)

1. Fai clic su **[!UICONTROL Gestisci connessioni]**.
1. Select la scheda **[!UICONTROL Commerce]**, quindi fai clic su **[!UICONTROL Aggiungi visualizzazione store]**.

   ![Modulo di configurazione Commerce con i campi obbligatori URL visualizzazione archivio, ID ambiente, Codice sito Web, Codice archivio e Codice visualizzazione archivio](assets/abv-commerce-paas-config.png)

1. Immetti l&#39;**[!UICONTROL URL visualizzazione archivio]** richiesto.

   Utilizza l’URL per la visualizzazione store. Includere qualsiasi prefisso di percorso o lingua, ad esempio `https://brand.example.com/fr/`.

1. Immettere l&#39;**[!UICONTROL ID ambiente]** richiesto, che identifica l&#39;ambiente [!DNL Adobe Commerce] a cui [!DNL Adobe Brand Visibility] si connette.

1. Immetti il **[!UICONTROL Codice sito Web]**, **[!UICONTROL Codice archivio]** e **[!UICONTROL Codice visualizzazione archivio]** richiesti.

   Utilizzare i codici per la visualizzazione del sito Web, dello store e dello store che si desidera connettere.

1. Se necessario, immetti il **[!UICONTROL Nome host]** per l&#39;istanza [!DNL Adobe Commerce].

1. Se necessario, immetti l&#39;**[!UICONTROL endpoint Adobe Commerce]**, che è l&#39;URL dell&#39;istanza [!DNL Adobe Commerce].

1. Immetti la **[!UICONTROL chiave API]** utilizzata per autenticare le richieste alle API [!DNL Adobe Commerce].

   Per copiare la chiave, fare clic su **[!UICONTROL Copia]**.

1. Fai clic su **[!UICONTROL Salva]**.

### Descrizioni dei campi {#commerce-connection-fields}

| Campo | Descrizione |
| --- | --- |
| [!UICONTROL URL visualizzazione archivio] | Obbligatorio. URL corrispondente alla visualizzazione archivio, compresi eventuali prefissi delle impostazioni locali o del percorso. |
| [!UICONTROL ID ambiente] | Obbligatorio. Identificatore univoco dell&#39;ambiente [!DNL Adobe Commerce] a cui la connessione accede. |
| [!UICONTROL Codice sito Web] | Obbligatorio. Codice per il sito Web [!DNL Adobe Commerce]. |
| [!UICONTROL Codice archivio] | Obbligatorio. Codice per l&#39;archivio [!DNL Adobe Commerce]. |
| [!UICONTROL Codice visualizzazione store] | Obbligatorio. Codice per la visualizzazione archivio [!DNL Adobe Commerce]. |
| [!UICONTROL Nome host] | Nome host dell&#39;istanza [!DNL Adobe Commerce]. |
| [!UICONTROL Endpoint Adobe Commerce] | URL dell&#39;istanza [!DNL Adobe Commerce]. |
| [!UICONTROL Chiave API] | Chiave di autenticazione utilizzata per accedere alle API [!DNL Adobe Commerce]. |

Per rimuovere una configurazione di visualizzazione archivio, aprirne la voce e fare clic su **[!UICONTROL Elimina]**.

### Conferma preparazione tenant e ambiente

- Verificare che i progetti **sandbox** connessi non siano combinati con i dati di Commerce **production**, a meno che ciò non sia intenzionale.
- Allinea **i ruoli utente** in Experience Cloud e Commerce in modo che le persone che approvano le azioni di distribuzione dispongano delle autorizzazioni appropriate per entrambi i lati.

Gli arricchimenti del catalogo approvati vengono applicati direttamente al catalogo [!DNL Adobe Commerce]. Ottimizza in Edge fornisce ottimizzazioni PDP agli agenti di intelligenza artificiale nella vetrina.

## Collegare il catalogo Adobe Commerce Optimizer o di e-commerce di terze parti

Apri innanzitutto la configurazione di Commerce e aggiungi una vista Store. Quindi segui la scheda che corrisponde alla tua origine catalogo. Per il commercio di terze parti, la piattaforma di terze parti rimane l&#39;origine della verità e [!DNL Adobe Commerce Optimizer] fornisce il catalogo intermedio utilizzato da [!DNL Adobe Brand Visibility].

## Apri la configurazione Commerce. {#open-commerce-configuration}

Utilizzare la procedura seguente per [!DNL Adobe Commerce Optimizer].

1. In [!DNL Adobe Brand Visibility], nella barra a sinistra, vai a **[!UICONTROL Configurazione]** > **[!UICONTROL Gestione marchi]**.
1. Trova il brand da configurare, quindi fai clic sulla relativa icona a forma di matita.

   ![Scheda marchio nella gestione Marchi con l&#39;icona di modifica della matita evidenziata](assets/brand-management-edit-icon.png)

1. Fai clic su **[!UICONTROL Gestisci connessioni]**.
1. Select la scheda **[!UICONTROL Commerce]**, quindi fai clic su **[!UICONTROL Aggiungi visualizzazione store]**.

   ![Configurazione Commerce](assets/abv-commerce-config.png)

1. Immetti l&#39;**[!UICONTROL URL visualizzazione archivio]** (obbligatorio).

   Utilizzare l&#39;URL storefront per la visualizzazione archivio, inclusi eventuali prefissi delle impostazioni locali o del percorso, ad esempio `https://brand.example.com/` o `https://brand.example.com/fr/`.

1. Immettere l&#39;**[!UICONTROL ID ambiente]** (obbligatorio), che identifica l&#39;ambiente [!DNL Adobe Commerce Optimizer] a cui [!DNL Adobe Brand Visibility] deve connettersi.
1. Facoltativo: impostare un numero massimo di caratteri per i nomi o le descrizioni dei prodotti selezionando **[!UICONTROL Limita il numero massimo di caratteri per il nome di prodotto]** e **[!UICONTROL Limita il numero massimo di caratteri per la descrizione del prodotto]**, quindi immettendo i limiti.

1. Fai clic su **[!UICONTROL Salva]** per memorizzare la configurazione.

Dopo il salvataggio, attendere il completamento di qualsiasi **sincronizzazione iniziale** o processo di convalida prima di basarsi sui risultati del catalogo o del controllo di audit per la visualizzazione dell&#39;archivio.

Per rimuovere una configurazione della visualizzazione archivio, aprire la voce e fare clic su **[!UICONTROL Elimina]**.

### Descrizioni dei campi

| Campo | Descrizione |
| --- | --- |
| [!UICONTROL URL visualizzazione archivio] | L&#39;URL pubblico della visualizzazione archivio [!DNL Adobe Brand Visibility] deve essere considerato nell&#39;ambito dei flussi di lavoro di catalogo e controllo. |
| [!UICONTROL ID ambiente] | Identificatore univoco dell&#39;ambiente [!DNL Adobe Commerce] a cui la connessione accede. |
| Limite di caratteri del nome del prodotto | Numero massimo di caratteri facoltativo per i suggerimenti di nomi di prodotto generati. |
| Limite di caratteri per la descrizione del prodotto | Numero massimo di caratteri facoltativo per i suggerimenti di descrizione del prodotto generati. |

### Conferma preparazione tenant e ambiente

- Verificare che i progetti **sandbox** connessi non siano combinati con i dati di Commerce **production**, a meno che ciò non sia intenzionale.
- Allinea **i ruoli utente** in Experience Cloud e Commerce in modo che le persone che approvano le azioni di distribuzione dispongano delle autorizzazioni appropriate per entrambi i lati.

1. Verificare che il catalogo sia disponibile e sincronizzato in [!DNL Adobe Commerce Optimizer].
1. Immetti l&#39;**[!UICONTROL URL visualizzazione store]** per la vetrina e fai clic su **[!UICONTROL Salva]**.
1. Rivolgiti al tuo Technical Account Manager per connettere il catalogo [!DNL Adobe Commerce Optimizer] al tuo tenant [!DNL Adobe Brand Visibility], quindi verifica che i dati di catalogo e vetrina siano disponibili.

Gli arricchimenti del catalogo approvati sono archiviati in [!DNL Adobe Commerce Optimizer] come livello. Ottimizza in Edge fornisce ottimizzazioni PDP agli agenti di intelligenza artificiale nella vetrina.

## Passaggi successivi

Dopo aver collegato [!DNL Adobe Commerce] sul cloud o on-premise, [!DNL Adobe Commerce as a Cloud Service], [!DNL Adobe Commerce Optimizer] o un catalogo di terze parti a [!DNL Adobe Brand Visibility], puoi sbloccare le opportunità di elenco di cataloghi e pagine di prodotti.

- [Opportunità di arricchimento del catalogo](./opportunities/enrich-product-catalog.md)
- [Opportunità pagina dettagli prodotto](./opportunities/enrich-product-detail-pages.md)
