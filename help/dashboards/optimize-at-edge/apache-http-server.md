<?xml version="1.0" encoding="UTF-8"?>
<xliff xmlns="urn:oasis:names:tc:xliff:document:1.2" xmlns:okp="okapi-framework:xliff-extensions" xmlns:its="http://www.w3.org/2005/11/its" xmlns:itsxlf="http://www.w3.org/ns/its-xliff/" version="1.2" its:version="2.0">
<file original="help/dashboards/optimize-at-edge/apache-http-server.md.mdsc" source-language="en-US" target-language="en-XX" datatype="x-text/markdown">
<body>
<trans-unit id="tu15" xml:space="preserve">
<source xml:lang="en-US">https://github.com/adobe/llmo-code-samples/tree/main/optimize-at-edge/apache</source>
<target xml:lang="en-XX">https://github.com/adobe/llmo-code-samples/tree/main/optimize-at-edge/apache</target>
</trans-unit>
<trans-unit id="tu1" restype="x-YAML_METADATA_HEADER_VALUE" xml:space="preserve">
<source xml:lang="en-US">Optimize at Edge - Apache HTTP Server</source>
<target xml:lang="en-XX">Ottimizzazione nella rete edge - Apache HTTP Server</target>
</trans-unit>
<trans-unit id="tu2" restype="x-YAML_METADATA_HEADER_VALUE" xml:space="preserve">
<source xml:lang="en-US">Learn how to configure Apache HTTP Server (self-hosted reverse proxy) BYOCDN for Optimize at Edge in Adobe Brand Visibility.</source>
<target xml:lang="en-XX">Scopri come configurare Apache HTTP Server (proxy inverso self-hosted) BYOCDN per l’ottimizzazione nella rete edge in Adobe Brand Visibility.</target>
</trans-unit>
<trans-unit id="tu3" xml:space="preserve">
<source xml:lang="en-US">Apache HTTP Server</source>
<target xml:lang="en-XX">Apache HTTP Server</target>
</trans-unit>
<trans-unit id="tu4" xml:space="preserve">
<source xml:lang="en-US">This configuration applies when Apache HTTP Server acts as the reverse proxy in front of your origin (a self-hosted setup, <ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>without<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph> AEM Dispatcher). It routes agentic traffic (requests from AI bots and LLM user agents) to the Edge Optimize backend service (<ph id="3" ctype="x-CODE">`live.edgeoptimize.net`</ph>). Human visitors and SEO bots continue to be served from your origin as usual. To test the configuration, after the setup is complete, look for the header <ph id="4" ctype="x-CODE">`x-edgeoptimize-request-id`</ph> in the response.</source>
<target xml:lang="en-XX">Questa configurazione viene applicata quando Apache HTTP Server funge da proxy inverso davanti all’origine (configurazione self-hosted, <ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>senza<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph> AEM Dispatcher). Indirizza il traffico da IA agentica (richieste da bot IA e da agenti utente LLM) al servizio back-end di Edge Optimize (<ph id="3" ctype="x-CODE">`live.edgeoptimize.net`</ph>). Le persone e i bot SEO continuano a ricevere come al solito i contenuti trasmessi dalla tua origine. Per testare la configurazione, al termine cerca nella risposta l’intestazione <ph id="4" ctype="x-CODE">`x-edgeoptimize-request-id`</ph>.</target>
</trans-unit>
<trans-unit id="tu5" xml:space="preserve">
<source xml:lang="en-US">The integration is a set of native Apache <ph id="1" ctype="x-CODE">`Include`</ph> files — there is no code or worker to deploy. You download three files, set your API key, and add two <ph id="2" ctype="x-CODE">`Include`</ph> lines to your virtual host.</source>
<target xml:lang="en-XX">L’integrazione è un set di file Apache <ph id="1" ctype="x-CODE">`Include`</ph> nativi. Nessun codice o processo di lavoro da implementare. Scarica tre file, imposta la chiave API e aggiungi due righe <ph id="2" ctype="x-CODE">`Include`</ph> all’host virtuale.</target>
</trans-unit>
<trans-unit id="tu6" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>Prerequisites<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>Prerequisiti<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu7" xml:space="preserve">
<source xml:lang="en-US">Before you set up the Apache routing rules, ensure you have:</source>
<target xml:lang="en-XX">Prima di configurare le regole di indirizzamento di Apache, assicurati di:</target>
</trans-unit>
<trans-unit id="tu8" xml:space="preserve">
<source xml:lang="en-US">Apache HTTP Server 2.4 or later with these modules enabled: <ph id="1" ctype="x-CODE">`proxy`</ph>, <ph id="2" ctype="x-CODE">`proxy_http`</ph>, <ph id="3" ctype="x-CODE">`ssl`</ph>, <ph id="4" ctype="x-CODE">`rewrite`</ph>, <ph id="5" ctype="x-CODE">`headers`</ph>, <ph id="6" ctype="x-CODE">`env`</ph>, and <ph id="7" ctype="x-CODE">`setenvif`</ph>.</source>
<target xml:lang="en-XX">aver abilitato Apache HTTP Server 2.4 o versione successiva con questi moduli: <ph id="1" ctype="x-CODE">`proxy`</ph>, <ph id="2" ctype="x-CODE">`proxy_http`</ph>, <ph id="3" ctype="x-CODE">`ssl`</ph>, <ph id="4" ctype="x-CODE">`rewrite`</ph>, <ph id="5" ctype="x-CODE">`headers`</ph>, <ph id="6" ctype="x-CODE">`env`</ph> e <ph id="7" ctype="x-CODE">`setenvif`</ph>.</target>
</trans-unit>
<trans-unit id="tu9" xml:space="preserve">
<source xml:lang="en-US">Access to your Apache configuration (the <ph id="1" ctype="x-CODE">`&lt;VirtualHost>`</ph> for your site) and the ability to reload Apache.</source>
<target xml:lang="en-XX">Avere accesso alla configurazione di Apache (il <ph id="1" ctype="x-CODE">`&lt;VirtualHost>`</ph> per il sito) e la possibilità di ricaricare Apache.</target>
</trans-unit>
<trans-unit id="tu10" xml:space="preserve">
<source xml:lang="en-US">An Edge Optimize API key retrieved from the Adobe Brand Visibility UI. For steps, see <ph id="1" ctype="x-LINK">[</ph>Retrieve your API keys<ph id="2" ctype="x-LINK">](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#production-api-key)</ph>.</source>
<target xml:lang="en-XX">Aver recuperato una chiave API per il servizio Edge Optimize dall’interfaccia di Adobe Brand Visibility. Per la procedura, consulta <ph id="1" ctype="x-LINK">[</ph>Recuperare le chiavi API<ph id="2" ctype="x-LINK">](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#production-api-key)</ph>.</target>
</trans-unit>
<trans-unit id="tu11" xml:space="preserve">
<source xml:lang="en-US">(Optional) To test staging routing, see <ph id="1" ctype="x-LINK">[</ph>Staging API key<ph id="2" ctype="x-LINK">](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#staging-api-key-optional)</ph>.</source>
<target xml:lang="en-XX">(Facoltativo) Per verificare l’indirizzamento in fase di staging, consulta <ph id="1" ctype="x-LINK">[</ph>Chiave API di staging<ph id="2" ctype="x-LINK">](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#staging-api-key-optional)</ph>.</target>
</trans-unit>
<trans-unit id="tu12" xml:space="preserve">
<source xml:lang="en-US">Configuration</source>
<target xml:lang="en-XX">Configurazione</target>
</trans-unit>
<trans-unit id="tu13" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>1. Download the configuration files<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>1. Scarica i file di configurazione<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu14" xml:space="preserve">
<source xml:lang="en-US">Download the three Edge Optimize include files from the <ph id="1" ctype="x-LINK">&lbrack;</ph>Optimize at Edge code samples repository<ph id="2" ctype="x-LINK">[#$tu15]</ph> and place them in a directory on your Apache server (for example, <ph id="3" ctype="x-CODE">`conf/oae/`</ph>):</source>
<target xml:lang="en-XX">Scarica i tre file di inclusione del servizio Edge Optimize dall’<ph id="1" ctype="x-LINK">&lbrack;</ph>archivio degli esempi di codice per l’ottimizzazione nella rete edge<ph id="2" ctype="x-LINK">[#$tu15]</ph> e inseriscili in una directory sul server Apache (ad esempio, <ph id="3" ctype="x-CODE">`conf/oae/`</ph>):</target>
</trans-unit>
<trans-unit id="tu16" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">File</source>
<target xml:lang="en-XX">File</target>
</trans-unit>
<trans-unit id="tu17" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Purpose</source>
<target xml:lang="en-XX">Scopo</target>
</trans-unit>
<trans-unit id="tu18" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`oae-routing.conf`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`oae-routing.conf`</ph></target>
</trans-unit>
<trans-unit id="tu19" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Detects AI bots, injects the Edge Optimize headers, routes HTML page requests to the backend, and sets up cache isolation and failover.</source>
<target xml:lang="en-XX">Rileva i bot IA, inserisce le intestazioni del servizio Edge Optimize, indirizza le richieste di pagine HTML al back-end e configura il failover e l’isolamento della cache.</target>
</trans-unit>
<trans-unit id="tu20" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`oae-failover.conf`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`oae-failover.conf`</ph></target>
</trans-unit>
<trans-unit id="tu21" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Replays the original request against your origin if Edge Optimize returns an error.</source>
<target xml:lang="en-XX">Riproduce la richiesta originale rispetto all’origine se il servizio Edge Optimize restituisce un errore.</target>
</trans-unit>
<trans-unit id="tu22" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`domains.conf`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`domains.conf`</ph></target>
</trans-unit>
<trans-unit id="tu23" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Enables Optimize at Edge per domain and holds your API key.</source>
<target xml:lang="en-XX">Abilita l’ottimizzazione nella rete edge per dominio e contiene la tua chiave API.</target>
</trans-unit>
<trans-unit id="tu24" xml:space="preserve">
<source xml:lang="en-US">You do not need to modify <ph id="1" ctype="x-CODE">`oae-routing.conf`</ph> or <ph id="2" ctype="x-CODE">`oae-failover.conf`</ph> — use them as-is.</source>
<target xml:lang="en-XX">Non è necessario modificare <ph id="1" ctype="x-CODE">`oae-routing.conf`</ph> o <ph id="2" ctype="x-CODE">`oae-failover.conf`</ph>. Utilizzali così come sono.</target>
</trans-unit>
<trans-unit id="tu25" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>2. Enable your domain and set the API key (<ph id="2" ctype="x-CODE">`domains.conf`</ph>)<ph id="3" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>2. Abilita il dominio e imposta la chiave API (<ph id="2" ctype="x-CODE">`domains.conf`</ph>)<ph id="3" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu26" xml:space="preserve">
<source xml:lang="en-US">Edit <ph id="1" ctype="x-CODE">`domains.conf`</ph> and add one line per domain you are enabling. Replace the host with your domain and <ph id="2" ctype="x-CODE">`YOUR_API_KEY`</ph> with the key from the Adobe Brand Visibility UI. Domains not listed route to origin unchanged, so you can enable one domain at a time.</source>
<target xml:lang="en-XX">Modifica <ph id="1" ctype="x-CODE">`domains.conf`</ph> e aggiungi una riga per ogni dominio che stai abilitando. Sostituisci l’host con il tuo dominio e la <ph id="2" ctype="x-CODE">`YOUR_API_KEY`</ph> con la chiave che trovi nell’interfaccia di Adobe Brand Visibility. I domini non elencati vengono indirizzati all’origine senza modifiche, pertanto puoi abilitare un dominio alla volta.</target>
</trans-unit>
<trans-unit id="tu27" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>3. Include the files in your virtual host<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>3. Includi i file nell’host virtuale<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu28" xml:space="preserve">
<source xml:lang="en-US">Add the two <ph id="1" ctype="x-CODE">`Include`</ph> lines to your existing <ph id="2" ctype="x-CODE">`&lt;VirtualHost *:443>`</ph>. The routing file goes <ph id="3" ctype="x-STRONG_EMPHASIS">**</ph>before<ph id="4" ctype="x-STRONG_EMPHASIS">**</ph> your rewrite and <ph id="5" ctype="x-CODE">`ProxyPass`</ph> rules; the failover file goes <ph id="6" ctype="x-STRONG_EMPHASIS">**</ph>after<ph id="7" ctype="x-STRONG_EMPHASIS">**</ph> them. In the example below, lines marked <ph id="8" ctype="x-CODE">`#NEWLINE`</ph> are the only lines you add for Optimize at Edge — everything else (<ph id="9" ctype="x-CODE">`ServerName`</ph>, <ph id="10" ctype="x-CODE">`ProxyPass`</ph>, and the rest) is your existing, unchanged configuration.</source>
<target xml:lang="en-XX">Aggiungi le due righe <ph id="1" ctype="x-CODE">`Include`</ph> al tuo <ph id="2" ctype="x-CODE">`&lt;VirtualHost *:443>`</ph> esistente. Il file di indirizzamento passa <ph id="3" ctype="x-STRONG_EMPHASIS">**</ph>prima<ph id="4" ctype="x-STRONG_EMPHASIS">**</ph> della riscrittura e delle regole di <ph id="5" ctype="x-CODE">`ProxyPass`</ph>; il file di failover passa <ph id="6" ctype="x-STRONG_EMPHASIS">**</ph>dopo<ph id="7" ctype="x-STRONG_EMPHASIS">**</ph>. Nell’esempio di seguito, le righe contrassegnate con <ph id="8" ctype="x-CODE">`#NEWLINE`</ph> sono le uniche righe aggiunte per l’ottimizzazione nella rete edge. Tutto il resto (<ph id="9" ctype="x-CODE">`ServerName`</ph>, <ph id="10" ctype="x-CODE">`ProxyPass`</ph> ecc.) è la configurazione esistente non modificata.</target>
</trans-unit>
<trans-unit id="tu29" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>4. Reload Apache<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>4. Ricarica Apache<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu30" xml:space="preserve">
<source xml:lang="en-US">Validate the configuration and reload Apache to apply the changes.</source>
<target xml:lang="en-XX">Convalida la configurazione e ricarica Apache per applicare le modifiche.</target>
</trans-unit>
<trans-unit id="tu31" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-regxph" equiv-text="&lbrack;!NOTE">[!NOTE]</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-regxph" equiv-text="&lbrack;!NOTE">[!NOTE]</ph></target>
</trans-unit>
<trans-unit id="tu32" xml:space="preserve">
<source xml:lang="en-US">Bot-optimized and human responses are kept in separate cache entries automatically (the routing file sets <ph id="1" ctype="x-CODE">`Vary: x-edgeoptimize-config`</ph>). If your Apache already uses <ph id="2" ctype="x-CODE">`mod_cache`</ph>, ensure it has <ph id="3" ctype="x-CODE">`CacheQuickHandler Off`</ph> so the cache lookup runs after the Edge Optimize headers are set.</source>
<target xml:lang="en-XX">Le risposte di utenti reali e quelle ottimizzate per bot vengono mantenute automaticamente in voci di cache separate (set di file di indirizzamento <ph id="1" ctype="x-CODE">`Vary: x-edgeoptimize-config`</ph>). Se il tuo Apache utilizza già <ph id="2" ctype="x-CODE">`mod_cache`</ph>, assicurati che sia <ph id="3" ctype="x-CODE">`CacheQuickHandler Off`</ph> in modo che la ricerca nella cache venga eseguita dopo l’impostazione delle intestazioni di Edge Optimize.</target>
</trans-unit>
<trans-unit id="tu33" xml:space="preserve">
<source xml:lang="en-US">Allow Optimize at Edge through firewall rules (optional)</source>
<target xml:lang="en-XX">Consentire l’ottimizzazione nella rete Edge tramite le regole del firewall (facoltativo)</target>
</trans-unit>
<trans-unit id="tu34" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-SNIPPET">{{waf-allowlist-setup}}</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-SNIPPET">{{waf-allowlist-setup}}</ph></target>
</trans-unit>
<trans-unit id="tu35" xml:space="preserve">
<source xml:lang="en-US">Verify the setup</source>
<target xml:lang="en-XX">Verificare la configurazione</target>
</trans-unit>
<trans-unit id="tu36" xml:space="preserve">
<source xml:lang="en-US">After completing the setup, verify that bot traffic is being routed to Edge Optimize and that human traffic remains unaffected.</source>
<target xml:lang="en-XX">Dopo aver completato la configurazione, verifica che il traffico proveniente da bot venga indirizzato al servizio Edge Optimize e che il traffico da persone non sia interessato da alcuna modifica.</target>
</trans-unit>
<trans-unit id="tu37" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>1. Test bot traffic (should be optimized)<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>1. Test del traffico da bot (deve risultare ottimizzato)<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu38" xml:space="preserve">
<source xml:lang="en-US">Simulate an AI bot request using an agentic user-agent:</source>
<target xml:lang="en-XX">Simula una richiesta da un bot IA utilizzando un agente utente da IA agentica:</target>
</trans-unit>
<trans-unit id="tu39" xml:space="preserve">
<source xml:lang="en-US">A successful response includes the <ph id="1" ctype="x-CODE">`x-edgeoptimize-request-id`</ph> header, confirming that the request was routed through Edge Optimize:</source>
<target xml:lang="en-XX">Se il test ha esito positivo, la risposta contiene l’intestazione <ph id="1" ctype="x-CODE">`x-edgeoptimize-request-id`</ph>, a conferma che la richiesta è stata indirizzata tramite il servizio Edge Optimize:</target>
</trans-unit>
<trans-unit id="tu40" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>2. Test human traffic (should NOT be affected)<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>2. Test del traffico da persone (deve risultare NON interessato da modifiche)<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu41" xml:space="preserve">
<source xml:lang="en-US">Simulate a regular human browser request:</source>
<target xml:lang="en-XX">Simula una normale richiesta inserita da una persona nel browser:</target>
</trans-unit>
<trans-unit id="tu42" xml:space="preserve">
<source xml:lang="en-US">The response should <ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>not<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph> contain the <ph id="3" ctype="x-CODE">`x-edgeoptimize-request-id`</ph> header. The page content and response time should remain identical to before enabling Optimize at Edge.</source>
<target xml:lang="en-XX">La risposta <ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>non<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph> deve contenere l’intestazione <ph id="3" ctype="x-CODE">`x-edgeoptimize-request-id`</ph>. Il contenuto della pagina e il tempo di risposta devono risultare identici rispetto a prima che sia stata abilitata la funzione di ottimizzazione nella rete edge.</target>
</trans-unit>
<trans-unit id="tu43" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>3. How to differentiate between the two scenarios<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>3. Differenze tra i due scenari<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu44" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Header</source>
<target xml:lang="en-XX">Intestazione</target>
</trans-unit>
<trans-unit id="tu45" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Bot traffic (optimized)</source>
<target xml:lang="en-XX">Traffico da bot (ottimizzato)</target>
</trans-unit>
<trans-unit id="tu46" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Human traffic (unaffected)</source>
<target xml:lang="en-XX">Traffico da persone (non interessato da modifiche)</target>
</trans-unit>
<trans-unit id="tu47" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`x-edgeoptimize-request-id`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`x-edgeoptimize-request-id`</ph></target>
</trans-unit>
<trans-unit id="tu48" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Present — contains a unique request ID</source>
<target xml:lang="en-XX">Presente: contiene un ID di richiesta univoco</target>
</trans-unit>
<trans-unit id="tu49" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Absent</source>
<target xml:lang="en-XX">Assente</target>
</trans-unit>
<trans-unit id="tu50" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`x-edgeoptimize-fo`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`x-edgeoptimize-fo`</ph></target>
</trans-unit>
<trans-unit id="tu51" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Present only if failover occurred (value: <ph id="1" ctype="x-CODE">`1`</ph>)</source>
<target xml:lang="en-XX">Presente solo in caso di failover (valore: <ph id="1" ctype="x-CODE">`1`</ph>)</target>
</trans-unit>
<trans-unit id="tu52" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Absent</source>
<target xml:lang="en-XX">Assente</target>
</trans-unit>
<trans-unit id="tu53" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-SNIPPET">{{verify-routing-status-in-ui}}</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-SNIPPET">{{verify-routing-status-in-ui}}</ph></target>
</trans-unit>
<trans-unit id="tu54" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-SNIPPET">{{return-to-overview}}</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-SNIPPET">{{return-to-overview}}</ph></target>
</trans-unit>
</body>
</file>
</xliff>