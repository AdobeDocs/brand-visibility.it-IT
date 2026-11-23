---
title: Avvio rapido
description: Scopri come effettuare l’onboarding del tuo brand e del tuo dominio, attivare la versione di prova e completare la configurazione di Adobe Brand Visibility (precedentemente LLM Optimizer).
feature: Quickstart, Onboarding
autotag-review: '2026-07-15T18:07:16.514Z'
TQID: 'https://experienceleague.adobe.com/Hp5j1st4fkfiBVKTTL-eHQX6Ovmw61-2hX2g1T8Ui8Y'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: a080bb92-ba2a-4e53-ba60-f5184d1a9e9a
    internal-label: Getting started
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: f7c00d6696d5b660bc5563a4e8d1fcfc9e534998
workflow-type: tm+mt
source-wordcount: '1366'
ht-degree: 83%
---

# Avvio rapido

Per iniziare a utilizzare Adobe Brand Visibility, completa il processo di onboarding. Quindi personalizza categorie, argomenti e prompt, configura l’inoltro del registro CDN e apri le [dashboard](/help/dashboards/dashboards-overview.md) per ottenere insight più completi.

>[!NOTE]
>
>LLM Optimizer si è evoluto in Adobe Brand Visibility, combinando le funzionalità di ottimizzazione di Adobe con l’intelligence di mercato di Semrush in un unico flusso di lavoro. Ora la clientela può passare senza problemi dall’individuazione delle lacune nella visibilità dell’IA all’assegnazione delle priorità delle opportunità e all’implementazione di ottimizzazioni volte a migliorare la visibilità del brand.


## Esperienza incentrata sul brand {#brand-centric-experience}

Per impostazione predefinita, i clienti iniziano con un’interfaccia incentrata sul brand e una configurazione basata sull’onboarding. In questa interfaccia, ciascuna organizzazione inizia con un brand attivo e altri brand suggeriti tra cui scegliere. <!--Existing Adobe Brand Visibility customers will shift to this Brand Centric experience gradually.-->

## Panoramica sull’onboarding

Il processo di onboarding inizia con l’onboarding del dominio e del nome del tuo brand. Di seguito sono riportate in dettaglio tutte le fasi del percorso di onboarding, insieme a suggerimenti utili su come iniziare a utilizzare Adobe Brand Visibility il prima possibile.

### Consentire a Adobe Brand Visibility di accedere alle pagine pubbliche

Per fornire contenuti accurati e consigli tecnici, Adobe Brand Visibility richiede l’accesso alle tue pagine pubbliche. Ciò si ottiene tramite un crawler interno sicuro (agente utente Spacecat/1.0) e il servizio di IA per la gestione dei contenuti.

Il servizio di IA per la gestione dei contenuti analizza i contenuti disponibili pubblicamente per creare una knowledge base che potenzi funzionalità quali le opportunità di domande frequenti, il fact-checking delle dichiarazioni dei marchi e i consigli sui contenuti.

#### Requisiti di configurazione

* Aggiungi l&#39;agente utente `Spacecat/1.0` al elenco Consentiti di gestione del traffico da bot o nel file robots.txt del tuo sito.
* Inserire nell&#39;elenco Consentiti gli indirizzi IP e gli intervalli CIDR elencati di seguito nella configurazione della rete CDN, del firewall o della gestione del traffico da bot per consentire ai servizi Adobe Brand Visibility di accedere alle pagine pubbliche.
* Assicurati che le pagine pubbliche non siano bloccate a livello di dominio o CDN. Un accesso limitato può impedire a Adobe Brand Visibility di analizzare i contenuti e generare informazioni approfondite e consigli sull’ottimizzazione.

#### Indirizzi IP da

Per garantire che Adobe Brand Visibility possa accedere ai contenuti rivolti al pubblico, inserisce nell&#39;elenco Consentiti i seguenti indirizzi IP e intervalli di CIDR:

* `18.232.5.47`
* `3.94.219.54`
* `34.205.100.249`
* `44.218.57.115`
* `54.87.205.187`
* `20.14.237.169`
* `20.14.237.68`
* `20.14.237.145`
* `20.14.237.180`
* `52.138.118.227`
* `4.152.82.80/28`
* `4.153.64.32/28`
* `4.152.81.16/28`
* `4.152.81.32/28`
* `4.152.81.48/28`
* `4.152.81.64/28`
* `4.152.81.80/28`
* `4.152.81.96/28`
* `4.152.81.112/28`
* `4.152.81.128/28`
* `4.152.81.144/28`
* `4.152.81.160/28`
* `4.152.81.176/28`
* `4.152.81.192/28`
* `4.152.81.208/28`
* `4.152.81.224/28`
* `4.152.81.240/28`

#### Risoluzione dei problemi di accesso

Se la visibilità dei contenuti appare in basso nel dashboard o mancano i consigli previsti, verifica che Adobe Brand Visibility abbia accesso alle pagine pubbliche.L’accesso limitato è una causa comune dell’indicizzazione incompleta e può influenzare funzionalità come le opportunità di domande frequenti, la verifica dei fatti delle dichiarazioni dei marchi e i consigli sui contenuti.

Inoltre, assicurati che l&#39;agente utente `Spacecat/1.0` e gli indirizzi IP elencati sopra siano consentiti dalle configurazioni di controllo di accesso applicabili del tuo sito.

## Passaggio 1: onboarding di dominio e nome del brand {#step-1-onboard-your-domain}

Per iniziare a utilizzare Adobe Brand Visibility, attiva innanzitutto la versione di prova (se idonea) ed esegui l’onboarding del dominio e del nome del brand.

### Attivare la versione di prova

Il flusso di attivazione varia a seconda del prodotto Adobe.

#### Clienti AEM Cloud

Per attivare la versione di prova, in qualità di cliente di AEM Cloud, puoi effettuare le seguenti operazioni:

* Passa a [Experience Hub](https://experienceleague.adobe.com/it/docs/experience-manager-cloud-service/content/experience-hub/experience-hub) e utilizza la scheda Annuncio prodotto per attivare Adobe Brand Visibility. Dopo aver selezionato **Prova Adobe Brand Visibility**, avverrà il reindirizzamento a [https://abv.adobe.com](https://abv.adobe.com). Accedi tramite IMS, quindi immetti un dominio e il nome di un brand per avviare il processo di onboarding.
* In alternativa, passa direttamente a [https://abv.adobe.com](https://abv.adobe.com) ed effettua l’accesso.

![Versione di prova di Adobe Brand Visibility](/help/overview/assets/llm-trial.png)

#### Adobe Analytics e Adobe Customer Journey Analytics

I clienti di Adobe Analytics e Adobe Customer Journey Analytics visualizzeranno un banner nella pagina Home di Experience Cloud.

![Pagina Home di Experience Cloud con banner Inizia la versione di prova di Brand Visibility](/help/overview/assets/experience-cloud-llmo-trial-banner.png)

Puoi attivare la versione di prova in uno dei seguenti modi:

* Seleziona **Inizia la versione di prova di Adobe Brand Visibility** nel banner.
* Passa direttamente a [https://abv.adobe.com](https://abv.adobe.com) e accedi.

Una volta che la versione di prova è attiva, procedi con l’onboarding del nome del brand e del dominio.

>[!NOTE]
>
> * **Versione di prova:** i clienti di AEM Cloud e Adobe Analytics o Adobe Customer Journey Analytics possono utilizzare la versione di prova gratuita di Adobe Brand Visibility.
> * **La clientela che attiva la versione di prova a partire dal 1° aprile 2026** può utilizzare fino a 100 prompt, un dominio e implementare ottimizzazioni in un massimo di 50 URL per un singolo tipo di opportunità.
> * **I clienti che hanno attivato la versione di prova prima del 1° aprile 2026** continuano ad avere accesso a un massimo di 200 prompt in base ai termini esistenti.
>
>Se si supera questa soglia di utilizzo, è necessario sottoscrivere un contratto di licenza separato. L’accesso viene fornito “così com’è” e “secondo disponibilità” e può essere modificato, limitato o rimosso in qualsiasi momento. Per ulteriori informazioni, contatta il rappresentante del tuo account.

#### Eseguire l’onboarding di dominio e nome del tuo brand

Per iniziare a utilizzare Adobe Brand Visibility, effettua l’onboarding del dominio e del nome del tuo brand.

1. Immetti il nome del brand e il dominio associato.

   * Questo dovrebbe essere il dominio principale in cui analizzare e ottimizzare il contenuto.

1. Completa l’onboarding.

   * Dopo l’invio, Adobe Brand Visibility inizia ad analizzare il dominio e a generare insight.

>[!NOTE]
>I nuovi prompt aggiunti saranno disponibili nella [vista Visibilità del brand](/help/dashboards/brand-visibility-overview.md) solo al termine dell’elaborazione.

>[!NOTE]
>Il dominio scelto verrà utilizzato da tutti gli utenti dell’organizzazione e non può essere cambiato.

Durante la fase di onboarding verrà generato un piccolo set di categorie, argomenti e prompt. L’analisi della presenza del brand su tali prompt sarà disponibile subito dopo l’onboarding del sito.

È inoltre disponibile la possibilità di implementare le ottimizzazioni nella rete edge. Per ulteriori informazioni, consulta le [domande frequenti sull’ottimizzazione nella rete edge](/help/dashboards/optimize-at-edge/overview.md#frequently-asked-questions).

In aggiunta, configura l’[inoltro registro CDN](#step-4) per l’analisi del traffico. Adobe Brand Visibility richiede dati e insight sulla Presenza del brand dal traffico da IA agentica e da referral per identificare opportunità e fornire consigli prescrittivi che possano aumentare la visibilità nei sistemi di IA.

### Clienti non AEM Cloud

Dopo che l’organizzazione avrà finalizzato l’accordo di business, potrai iniziare a utilizzare Adobe Brand Visibility con il dominio selezionato dalla tua organizzazione. Al termine dell’onboarding, accedi a [https://abv.adobe.com](https://abv.adobe.com).

## Passaggio 2: personalizzare categorie, argomenti e prompt {#step-2-customize-categories-topics-and-prompts}

Una volta effettuato l’onboarding del sito, puoi visualizzare l’analisi della Presenza del brand in base a un piccolo set di prompt generati automaticamente durante la fase di onboarding. In futuro, potrai personalizzare le categorie, gli argomenti e i prompt per il tuo brand.

### Categorie di esperienza, argomenti e prompt incentrati sul brand

Puoi aggiungere categorie, argomenti e prompt come segue:

* **Categorie**: passa a **Gestione dei brand** e fai clic su **Categorie**. Le categorie sono definite a livello globale e si applicano a tutti i brand in Gestione dei brand.

  ![Gestione dei brand con Categorie nella navigazione](/help/assets/brand-centric-experience/llmo-app-shell.png)

* **Argomenti e prompt**: passa a **Gestione dei prompt** per creare argomenti e prompt, inclusi i prompt per un brand specifico.

>[!NOTE]
>I prompt esatti chiesti agli LLM non sono disponibili al pubblico perché non sono resi pubblici dagli LLM.

>[!NOTE]
>
> Per ulteriori dettagli sulla configurazione delle categorie, degli argomenti e dei prompt, consulta la pagina [Best practice per la configurazione di categorie, argomenti e prompt](/help/overview/best-practices-topics-prompts.md).

## Passaggio 3: insight sulla presenza del brand

Una volta effettuato l’onboarding del dominio, puoi visualizzare gli insight iniziali nella vista Presenza del brand in base ai prompt generati automaticamente durante l’onboarding. Dopo aver personalizzato le categorie, gli argomenti e i prompt, Adobe Brand Visibility attiva automaticamente l’analisi della Presenza del brand sui prompt specificati e i risultati saranno disponibili in 24 ore.

Passa a **Presenza del brand** e seleziona il brand di cui visualizzare la presenza utilizzando il menu a discesa del brand. Con questa esperienza, puoi anche visualizzare la visibilità del brand a livello di **Tutti i brand**.

## Passaggio 4: fornire informazioni per l’inoltro del registro CDN {#step-4}

Per sbloccare gli insight su traffico da IA agentica e traffico da referral, registra l’inoltro dei registri CDN in modo che Adobe Brand Visibility possa leggere i registri di accesso.

### Inoltro del registro CDN

Puoi aggiungere le informazioni di inoltro del registro CDN da **Gestione dei brand** come segue: apri **Gestione dei brand** e fai clic sull’etichetta **CDN**.

![Gestione dei brand: inoltro del registro CDN](/help/assets/brand-centric-experience/brands-management-cdn.png)

>[!NOTE]
>Per informazioni dettagliate sull’inoltro dei registri durante l’utilizzo di una rete CDN gestita dal cliente (BYOCDN), consulta la [Panoramica sull’inoltro del registro BYOCDN](/help/overview/log-forwarding/log-forwarding-overview.md)


## Passaggio 5: esplorare le dashboard e intervenire

Dopo aver fornito le informazioni per l’inoltro del registro CDN, puoi accedere alla dashboard dalla sezione navigazione a sinistra.

* Visualizza la [vista Visibilità del brand](/help/dashboards/brand-visibility-overview.md), il punteggio di visibilità e tieni traccia delle prestazioni relative ad altri brand.
* Esplora le dashboard [Traffico da IA agentica](/help/dashboards/agentic-traffic.md) e [Traffico da referral](/help/dashboards/referral-traffic.md), se hai configurato l’inoltro dei registri CDN.
* Utilizzare [Opportunità](/help/dashboards/opportunities-overview.md) per identificare contenuti e miglioramenti tecnici.
* Esportare dati e collaborare con il team o invitare un collega a utilizzare il prodotto.

Infine, per comprendere appieno le funzionalità di Adobe Brand Visibility, puoi esplorare tutte le [dashboard](/help/dashboards/dashboards-overview.md) disponibili.

