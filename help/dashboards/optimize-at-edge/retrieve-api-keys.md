---
title: Recupero delle chiavi API
description: Come recuperare da Adobe Brand Visibility le chiavi API del servizio Edge Optimize per produzione e staging.
feature: Opportunities
autotag-review: '2026-07-15T18:05:12.505Z'
TQID: 'https://experienceleague.adobe.com/X3vIzxrlaqJ5Mx3K8rOpX2QqgGyxT6p8qfdLzTWC1gQ'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 5fccad27de627c8685a0cfe51de3ce78205ab8e2
workflow-type: tm+mt
source-wordcount: '332'
ht-degree: 100%
---

# Recupero delle chiavi API

Prima di configurare la rete CDN, recupera le chiavi API del servizio Edge Optimize dall’interfaccia di Adobe Brand Visibility. È necessaria una chiave API di **produzione** per il traffico live. Facoltativamente, puoi anche recuperare una chiave API di **staging** per testare prima l’indirizzamento su un nome host di staging.

## Chiave API di produzione

1. Passa a **Gestione dei brand** e fai clic sull’etichetta **CDN**.

   ![Gestione dei brand: inoltro del registro CDN](/help/assets/brand-centric-experience/brands-management-cdn.png)

2. Individua la sezione **Implementare le ottimizzazioni negli agenti IA**. Fai clic sul pulsante **Abilita**.

   ![Implementare le ottimizzazioni negli agenti IA - In sospeso](/help/assets/optimize-at-edge/cs-fastly-enable-button.png)

3. Nella finestra di dialogo di conferma, seleziona **Abilita**.

   ![Abilitare la finestra di dialogo di conferma del motore di ottimizzazione](/help/assets/optimize-at-edge/byocdn-enable-optimization-engine-dialog.png)

4. Seleziona **Visualizza dettagli**. Nella finestra di dialogo **Dettagli delle ottimizzazioni dell’implementazione**, copia la **chiave API di produzione** (utilizza **Copia** accanto al campo).

   ![Chiave API di produzione nei Dettagli delle ottimizzazioni dell’implementazione](/help/assets/optimize-at-edge/byocdn-production-api-key-details.png)

   >[!NOTE]
   >La finestra di dialogo potrebbe indicare che la configurazione non è completa. Questo è previsto fino alla verifica dell’indirizzamento: è comunque possibile copiare la chiave API in modo che il team IT o CDN possa completare la configurazione.

Se hai bisogno di assistenza per i passaggi precedenti, contatta il team Adobe Account o `abv-at-edge@adobe.com`.

## Chiave API di staging (facoltativa)

Per convalidare l’indirizzamento in un ambiente inferiore prima di abilitare l’indirizzamento per la produzione, puoi configurare un nome host di staging.

**Requisiti**

* Il nome host di staging deve trovarsi nello **stesso dominio registrabile** della produzione (ad esempio, `https://staging.example.com` quando la produzione è `https://www.example.com`).
* Deve esserci solo **un** dominio di staging per sito. Una volta salvato, non è possibile modificarlo senza contattare Adobe.

**Passaggi**

1. Passa a **Gestione dei brand** e fai clic sull’etichetta **CDN**.
2. In **Implementare le ottimizzazioni negli agenti IA**, seleziona **Aggiungi dominio di staging** (o **Dominio staging** se è già configurato un dominio di staging).
3. Immetti l’URL di staging completo, includendo `https://`, e seleziona **Imposta dominio**.
4. Copia la chiave API di **staging** dalla finestra di dialogo di conferma.

   ![Chiave API del dominio di staging](/help/assets/optimize-at-edge/byocdn-staging-domain-api-key.png)

Implementa le stesse regole di indirizzamento nell’ambiente di staging utilizzando la chiave API di staging.

Se hai bisogno di aiuto, contatta `abv-at-edge@adobe.com`.

## Passaggi successivi

Dopo aver recuperato le chiavi API, torna alla [Guida per la configurazione della rete CDN](/help/dashboards/optimize-at-edge/overview.md#cdn-configuration-guides) per configurare l’indirizzamento.
