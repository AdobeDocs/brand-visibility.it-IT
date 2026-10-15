---
title: Inoltro dei registri - CloudFront (AWS CLI)
description: Inoltra i registri CDN di CloudFront al bucket S3 di Adobe utilizzando l’AWS CLI per la configurazione e le operazioni di consegna.
feature: Agentic Traffic
autotag-review: '2026-07-15T17:46:48.888Z'
TQID: 'https://experienceleague.adobe.com/g3et1xycA6wCBl6hZ8CPVG9i0IppDN-SashlekY6pNM'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
  - id: e0828736-236a-487b-a478-5a635455eadc
    internal-label: Traffic analytics
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
  - id: e69d5a42-0217-4ca5-9396-a9a826a170da
    internal-label: Configuration
  - id: e06fae5f-830b-4222-a469-b5e148d36465
    internal-label: Agentic traffic
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: '381'
ht-degree: 100%
---

# Inoltro registro: CloudFront (AWS CLI) {#log-forwarding-cloudfront-cli}

Questa pagina descrive come inoltrare i registri CDN da CloudFront al bucket S3 di Adobe per la raccolta dati relativa al traffico da IA agentica. Per effettuare l’onboarding su Adobe Brand Visibility, utilizzerai la pagina Configurazione della CDN di Adobe Brand Visibility. Al termine del processo di onboarding, segui i passaggi forniti in questa pagina per configurare l’inoltro dei registri utilizzando l’[interfaccia con riga di comando di AWS](https://aws.amazon.com/it/cli/) nel [Passaggio 2](#step-2-cli).

>[!NOTE]
>
> Questa guida spiega come configurare l’inoltro dei registri utilizzando l’[interfaccia della linea di comando di AWS](https://aws.amazon.com/it/cli/). Se desideri configurare l’inoltro del registro utilizzando l’**interfaccia utente di CloudFront**, consulta [Inoltro registro: CloudFront](/help/overview/log-forwarding/cloudfront.md).

## Passaggio 1: effettuare l’onboarding su Adobe Brand Visibility {#step-1}

Nella pagina di Adobe Brand Visibility [https://abv.adobe.com/](https://abv.adobe.com/):

1. Passa a **Gestione dei brand**.

1. Fai clic sull’etichetta **CDN**.

   ![Gestione dei brand: inoltro del registro CDN](/help/assets/brand-centric-experience/brands-management-cdn.png)

1. Fai clic su **Inizia**.

   <!-- ![Onboard CDN button](/help/overview/assets/log-forwarding/common/onboard-cdn-button.png)-->

1. Accanto ad **Attiva analisi traffico IA**, fai clic su **Configura**.

   ![Configura](/help/overview/assets/log-forwarding/common/configure.png)

1. Immetti il tuo ID **account AWS**.

<!--  ![AWS Account ID](/help/overview/assets/log-forwarding/cloudfront/cloudfront-aws-account.png)-->

1. Seleziona **CloudFront (BYOCDN)**.

   ![Seleziona CloudFront](/help/overview/assets/log-forwarding/cloudfront/cloudfront-select.png)

1. Fai clic su **Esegui onboarding**.

<!-- ![Onboard button](/help/overview/assets/log-forwarding/common/onboard-button.png)-->

## Passaggio 2: configurare l’inoltro del registro CDN con AWS CLI {#step-2-cli}

Imposta l’inoltro del registro CDN con AWS CLI come segue:

### Configurare le credenziali CLI di AWS

Imposta le credenziali AWS CLI MAC. Apri ~/.aws/credentials e immetti i valori delle variabili sottostanti:

```text
[LLMO]
aws_access_key_id=<VALUE_OF_ACCESS_KEY_ID>
aws_secret_access_key=<VALUE_OF_SECRET_KEY>
aws_session_token=<ONLY_IF_USING_SECURITY_TOKEN_SERVICE> ## Optional
```

### Verificare la connessione

Esegui il comando sottostante per verificare la connessione:

```bash
aws sts get-caller-identity --profile LLMO
```

Esempio di output riuscito:

```bash
aws sts get-caller-identity --profile LLMO
{
    "UserId": "AxxxxxxxxxxxP:user",
    "Account": "012345678912",
    "Arn": "arn:aws:sts::012345678912:assumed-role/klam-master-role-BatlY3dnPVinQLC/user"
}
```

### Inizializzare le variabili

Sostituisci `REPLACEME123@AdobeOrg` con l’ID org Adobe IMS della tua organizzazione ed esegui il comando sottostante. L’ID output di questo comando sarà indicato come `TRANSFORM_IMS_ID`.

```bash
echo "REPLACEME123@AdobeOrg" | sed 's/@AdobeOrg$//' | tr '[:upper:]' '[:lower:]'
```

Immetti i valori per `CUSTOMER`, `CDN_ID`, `ACCT1` e `TRANSFORM_IMS_ID` seguendo le istruzioni sottostanti, quindi esegui i comandi dal terminale.

```bash
export PROFILE1=LLMO
export REGION1=us-east-1
export CUSTOMER=<CUSTOMER_NAME> ## No Space, user letters,numbers and dash
export CDN_ID=<YOUR_CLOUDFRONT_DISTRIBUTION_ID>
export ACCT1=<YOUR_AWS_ACCOUNT_NUMBER>
export DELIVERY_DEST_ARN=arn:aws:logs:us-east-1:640168421876:delivery-destination:cdn-logs-<TRANSFORM_IMS_ID>  ## Replace TRANSFORM_IMS_ID with the output of the command above
```

<!--Use the **Delivery destination ARN** and org values from the Adobe Brand Visibility CDN configuration page if they differ from the pattern above.-->

### Creare l’origine di consegna

Dallo stesso terminale in cui è stato eseguito il passaggio 3, esegui il comando sottostante:

```bash
aws logs put-delivery-source --name llmo-cf-${CUSTOMER}-${CDN_ID} \
  --profile $PROFILE1 --region $REGION1 \
  --resource-arn arn:aws:cloudfront::${ACCT1}:distribution/${CDN_ID} \
  --log-type ACCESS_LOGS
```

>[!IMPORTANT]
>
>Se si verifica il seguente errore, cercare l’origine di consegna esistente: *Si è verificato un errore (ConflictException) durante la chiamata dell’operazione PutDeliverySource: questo ResourceId è già stato utilizzato in un’altra origine di consegna in questo account.*
>
>Per cercare l’origine di consegna esistente, esegui questo comando:
>
>```bash
>aws logs describe-delivery-sources --region us-east-1 \
>--query "deliverySources[?contains(resourceArns[0], '<CDN DistributionID>')]"
>```
>
>Nel comando successivo, utilizza il nome dell’origine di consegna dai risultati del comando precedente.

### Creare la configurazione di consegna

```bash
aws logs create-delivery \
  --profile "$PROFILE1" --region "$REGION1" \
  --delivery-source-name "llmo-cf-${CUSTOMER}-${CDN_ID}" \
  --delivery-destination-arn $DELIVERY_DEST_ARN \
  --s3-delivery-configuration '{"suffixPath":"/{yyyy}/{MM}/{dd}/{HH}"}' \
  --record-fields 'date' 'time' 'x-edge-location' 'cs-method' 'cs(Host)' 'cs-uri-stem' 'sc-status' 'cs(Referer)' 'cs(User-Agent)' 'time-to-first-byte' 'sc-content-type' 'x-host-header'
```

&lt;!--Allinea `--record-fields` e `--s3-delivery-configuration` all’elenco dei campi e al suffisso del percorso mostrati nella tua pagina di configurazione della CDN di Adobe Brand Visibility in caso di modifiche alla documentazione o ai valori del prodotto.-->
