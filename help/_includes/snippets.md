---
source-git-commit: cd6e1b8e3b3c77933ec79da49fb81f459ad528f1
workflow-type: tm+mt
source-wordcount: '159'
ht-degree: 100%
---
# Snippet

## Verifica dello stato dell’indirizzamento in Adobe Brand Visibility {#verify-routing-status-in-ui}

Puoi anche verificare lo stato dell’indirizzamento del traffico nell’interfaccia utente di Adobe Brand Visibility. Passa a **Configurazione cliente** e seleziona la scheda **Configurazione CDN**.

![Implementare le ottimizzazioni negli agenti IA - Completate](/help/assets/optimize-at-edge/byocdn-CDN-traffic-routed-tick.png)

## Consentire l’ottimizzazione nella rete edge tramite le regole del firewall (facoltativo) {#waf-allowlist-setup}

Se la rete CDN utilizza un WAF o un Bot Manager:

* Inserisci l’agente utente `*AdobeEdgeOptimize/1.0*` nell’elenco Consentiti nel WAF o in Bot Manager in modo che il servizio di ottimizzazione nella rete edge possa recuperare il contenuto di origine.
* Se il firewall richiede ulteriori verifiche oltre all’agente utente, genera un segreto (ad esempio, `openssl rand -hex 32`) e:
  * Aggiungi `x-edgeoptimize-fetcher-key` con il segreto nelle regole di indirizzamento insieme alle altre intestazioni `x-edgeoptimize-*`.
  * Aggiungi una regola WAF o Bot Manager per consentire le richieste in cui `x-edgeoptimize-fetcher-key` corrisponde allo stesso segreto.
* L’ottimizzazione nella rete edge inoltra questa intestazione così com’è: sei tu a gestire l’intero ciclo di vita della chiave.

## Torna alla panoramica {#return-to-overview}

Per ulteriori informazioni sull’ottimizzazione nella rete edge, tra cui le opportunità disponibili, i flussi di lavoro di ottimizzazione automatica e le domande frequenti, torna alla [Panoramica dell’ottimizzazione nella rete Edge](/help/dashboards/optimize-at-edge/overview.md).
