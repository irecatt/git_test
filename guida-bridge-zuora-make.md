# Guida passo-passo: Letterage automatico con Bridge API + Zuora via Make.com

## Obiettivo

Automatizzare il letterage (cash application) collegando i pagamenti in entrata sul conto bancario del cliente (via Bridge API) alle fatture aperte su Zuora, utilizzando Make.com come orchestratore no-code.

## Flusso generale

```
Conto bancario
     │
     ▼
Bridge API (aggregation)
     │
     ▼
Webhook → Make.com
     │
     ├─ Recupera nuove transazioni (Bridge)
     ├─ Filtra solo pagamenti in entrata
     ├─ Cerca fattura corrispondente (Zuora)
     └─ Applica il pagamento alla fattura (Zuora)
```

---

## Prerequisiti

| Cosa | Dettaglio |
|------|-----------|
| **Account Bridge API** | Registrarsi su [dashboard.bridgeapi.io](https://dashboard.bridgeapi.io) e creare un'app sandbox |
| **Credenziali Bridge** | `client_id` e `client_secret` forniti dalla dashboard |
| **Account Zuora** | Con accesso API abilitato e un OAuth client creato |
| **Account Make.com** | Piano che supporti webhook e modulo HTTP (il piano gratuito puo' bastare per test) |
| **Conto bancario di test** | La banca del cliente deve essere tra le 200+ banche europee supportate da Bridge |

---

## FASE 1: Configurazione Bridge API

### 1.1 Creare l'applicazione su Bridge

1. Accedere alla [Bridge Dashboard](https://dashboard.bridgeapi.io)
2. Creare una nuova applicazione
3. Annotare le credenziali:
   - `client_id`
   - `client_secret`
4. Inizialmente lavorare in **modalita' sandbox** per i test

> Riferimento: [Create your app](https://docs.bridgeapi.io/docs/create-your-app)

### 1.2 Creare un utente Bridge

L'utente rappresenta il titolare del conto bancario che verra' monitorato.

- **Endpoint**: `POST https://api.bridgeapi.io/v3/aggregation/users`
- **Headers**:
  - `Client-Id: {il tuo client_id}`
  - `Client-Secret: {il tuo client_secret}`
  - `Bridge-Version: {data versione API, es. 2025-01-15}`
  - `Content-Type: application/json`
- **Body**:
```json
{
  "external_user_id": "cliente-123"
}
```

La risposta conterra' un `uuid` dell'utente e un `access_token` (valido 2 ore).

> Riferimento: [User creation and authentication](https://docs.bridgeapi.io/docs/user-creation-authentication)

### 1.3 Collegare il conto bancario (Connect Session)

1. Creare una sessione Connect:
   - **Endpoint**: `POST https://api.bridgeapi.io/v3/aggregation/connect-sessions`
   - **Headers**: stessi di sopra + `Authorization: Bearer {access_token}`
   - **Body**:
   ```json
   {
     "user_email": "email-del-cliente@example.com"
   }
   ```
2. La risposta contiene una `url` di redirect
3. Il cliente (o tu in fase di test) apre quel link nel browser
4. Seleziona la propria banca, inserisce le credenziali bancarie
5. Bridge sincronizza i conti e le transazioni

> Riferimento: [Financial Data Aggregation](https://docs.bridgeapi.io/docs/financial-data-aggregation)

### 1.4 Verificare la sincronizzazione

Dopo il collegamento, verificare che i conti siano visibili:

- **Endpoint**: `GET https://api.bridgeapi.io/v3/aggregation/accounts`
- **Headers**: `Client-Id`, `Client-Secret`, `Authorization: Bearer {token}`

Annotare l'`account_id` del conto corrente da monitorare.

> Riferimento: [First synchronization](https://docs.bridgeapi.io/docs/first-synchronization)

---

## FASE 2: Configurazione Make.com

### 2.1 Creare il webhook di ricezione

1. In Make, creare un nuovo **Scenario**
2. Come primo modulo, scegliere **Webhooks > Custom webhook**
3. Cliccare "Add" per creare un nuovo webhook
4. Dare un nome (es. "Bridge - Nuove transazioni")
5. **Copiare l'URL del webhook** generato da Make (es. `https://hook.make.com/abc123xyz`)

### 2.2 Registrare il webhook su Bridge

1. Andare nella [Bridge Dashboard](https://dashboard.bridgeapi.io)
2. Nella sezione **Webhooks**, creare un nuovo webhook
3. Configurare:
   - **Callback URL**: incollare l'URL del webhook Make
   - **Events**: selezionare almeno `item.account.updated`
   - **Nome**: es. "Make - Letterage"
4. Salvare e annotare il **secret** del webhook (utile per la verifica delle firme)

> Riferimento: [Configure your webhooks](https://docs.bridgeapi.io/docs/webhooks)

---

## FASE 3: Costruire lo scenario Make.com

Lo scenario completo sara' composto da 7 moduli. Di seguito il dettaglio di ognuno.

### Modulo 1: Webhook trigger (gia' configurato)

- **Tipo**: Webhooks > Custom webhook
- **Funzione**: riceve l'evento `item.account.updated` da Bridge
- **Output**: il payload dell'evento (contiene `user_uuid`, `account_id`, etc.)

---

### Modulo 2: Autenticazione Bridge (ottenere il token)

- **Tipo**: HTTP > Make a request
- **Configurazione**:
  - **URL**: `https://api.bridgeapi.io/v3/aggregation/users/{user_uuid}/authenticate`
  - **Method**: `POST`
  - **Headers**:
    - `Client-Id`: il tuo client_id
    - `Client-Secret`: il tuo client_secret
    - `Bridge-Version`: la data versione API
    - `Content-Type`: application/json
- **Output**: `access_token` (da usare nei moduli successivi)

> Nota: il token dura 2 ore. Se lo scenario gira frequentemente puoi anche salvare il token in un **Data Store** di Make e rinnovarlo solo alla scadenza. Per iniziare, basta rigenerarlo a ogni esecuzione.

---

### Modulo 3: Recuperare le transazioni

- **Tipo**: HTTP > Make a request
- **Configurazione**:
  - **URL**: `https://api.bridgeapi.io/v3/aggregation/transactions`
  - **Method**: `GET`
  - **Headers**:
    - `Client-Id`: il tuo client_id
    - `Client-Secret`: il tuo client_secret
    - `Authorization`: `Bearer {access_token dal Modulo 2}`
    - `Bridge-Version`: la data versione API
  - **Query string**:
    - `since`: timestamp dell'ultima esecuzione (per prendere solo le nuove transazioni)
    - `limit`: 100 (o il numero desiderato)
- **Parse response**: Si (JSON)

La risposta contiene un array di transazioni con questi campi chiave:

| Campo | Descrizione | Uso per il letterage |
|-------|-------------|---------------------|
| `id` | ID univoco transazione | Riferimento interno |
| `amount` | Importo (positivo = entrata, negativo = uscita) | Matching per importo |
| `currency_code` | Valuta (es. "EUR") | Verifica valuta |
| `date` | Data transazione (yyyy-MM-dd) | Data del pagamento |
| `clean_description` | Descrizione ripulita | Cercare il numero fattura qui |
| `provider_description` | Descrizione originale dalla banca | Backup per il matching |
| `category_id` | Categoria automatica | Filtrare per tipo |
| `account_id` | ID conto | Filtrare per conto |
| `operation_type` | Tipo operazione | Filtrare per tipo |
| `updated_at` | Timestamp aggiornamento | Gestire il parametro `since` |

> Riferimento: [Manage your transactions](https://docs.bridgeapi.io/docs/manage-your-transactions)

---

### Modulo 4: Filtrare solo i pagamenti in entrata

- **Tipo**: Filter (tra Modulo 3 e Modulo 5)
- **Condizione**: `amount` > 0
- **Opzionale**: aggiungere anche un filtro su `account_id` se il cliente ha piu' conti e vuole monitorarne solo uno

---

### Modulo 5: Iteratore

- **Tipo**: Flow Control > Iterator
- **Input**: l'array di transazioni filtrate dal Modulo 3+4
- **Funzione**: processa ogni transazione una alla volta nei moduli successivi

---

### Modulo 6: Cercare la fattura corrispondente su Zuora

- **Tipo**: Zuora > Make an API Call
- **Configurazione**:
  - **URL (relativo)**: `/v1/action/query`
  - **Method**: `POST`
  - **Body**:
  ```json
  {
    "queryString": "SELECT Id, InvoiceNumber, Amount, Balance, AccountId FROM Invoice WHERE Status = 'Posted' AND Balance > 0"
  }
  ```

Per un matching piu' preciso, puoi affinare la query ZOQL con criteri aggiuntivi:

**Opzione A - Matching per importo esatto:**
```sql
SELECT Id, InvoiceNumber, Amount, Balance, AccountId
FROM Invoice
WHERE Status = 'Posted'
  AND Balance = {amount dalla transazione Bridge}
```

**Opzione B - Matching per riferimento nella descrizione:**
Se il pagante inserisce il numero fattura nel bonifico, puoi estrarlo dalla `clean_description` di Bridge con un modulo **Text Parser** prima di questo step:
```sql
SELECT Id, InvoiceNumber, Amount, Balance, AccountId
FROM Invoice
WHERE InvoiceNumber = '{numero estratto}'
```

**Opzione C - Matching per cliente (account):**
Se hai mappato l'IBAN o il nome del pagante all'account Zuora:
```sql
SELECT Id, InvoiceNumber, Amount, Balance, AccountId
FROM Invoice
WHERE AccountId = '{zuora_account_id}'
  AND Balance > 0
```

> Nota: ZOQL ha un limite di 2000 record per query. Per volumi piu' alti, usare la paginazione.

> Riferimento: [Zuora ZOQL Query](https://developer.zuora.com/v1-api-reference/api/operation/Action_POSTquery/)

---

### Modulo 7: Applicare il pagamento alla fattura su Zuora

- **Tipo**: Zuora > Make an API Call
- **Configurazione**:
  - **URL (relativo)**: `/v1/payments`
  - **Method**: `POST`
  - **Body**:
  ```json
  {
    "accountId": "{AccountId dalla fattura trovata al Modulo 6}",
    "amount": {amount dalla transazione Bridge},
    "currency": "{currency_code dalla transazione Bridge}",
    "effectiveDate": "{date dalla transazione Bridge}",
    "paymentMethodId": "{ID del payment method 'External/Wire Transfer'}",
    "type": "External",
    "invoices": [
      {
        "invoiceId": "{Id della fattura trovata al Modulo 6}",
        "amount": {amount dalla transazione Bridge}
      }
    ],
    "referenceId": "{id transazione Bridge per tracciabilita'}"
  }
  ```

> Riferimento: [Zuora - Create a payment](https://developer.zuora.com/v1-api-reference/api/operation/POST_CreatePayment/)

---

## FASE 4: Gestione eccezioni (pagamenti non matchati)

Aggiungi un ramo alternativo nello scenario per gestire i casi in cui non viene trovata nessuna fattura corrispondente.

### Modulo 8 (ramo alternativo): Router

- **Tipo**: Flow Control > Router
- Dopo il Modulo 6, crea due percorsi:
  - **Percorso 1**: fattura trovata → procedi al Modulo 7
  - **Percorso 2**: nessuna fattura trovata → notifica

### Modulo 9: Notifica per pagamenti non riconciliati

Scegli una o piu' opzioni:

| Metodo | Modulo Make | Dettaglio |
|--------|-------------|-----------|
| **Email** | Email > Send an email | Invia un riepilogo con importo, data e descrizione |
| **Google Sheets** | Google Sheets > Add a Row | Aggiungi il pagamento non matchato a un foglio di lavoro per review manuale |
| **Slack** | Slack > Send a message | Notifica in un canale dedicato |

---

## FASE 5: Gestione del parametro "since" (evitare duplicati)

Per evitare di processare le stesse transazioni piu' volte:

1. Creare un **Data Store** in Make con un solo record che contiene il campo `last_updated_at`
2. All'inizio dello scenario (dopo il webhook), leggere il valore dal Data Store
3. Usarlo come parametro `since` nella chiamata al Modulo 3
4. Alla fine dello scenario, aggiornare il Data Store con l'`updated_at` piu' recente tra le transazioni processate

### Configurazione Data Store

1. In Make, andare su **Data stores** nel menu laterale
2. Creare un nuovo data store: "Bridge Sync State"
3. Struttura:
   - `key` (text): "last_sync"
   - `last_updated_at` (text): timestamp ISO

### Moduli aggiuntivi nello scenario

- **Prima del Modulo 3**: aggiungere **Data store > Get a record** (key = "last_sync")
- **Dopo il Modulo 7/9**: aggiungere **Data store > Update a record** con il nuovo timestamp

---

## FASE 6: Test e go-live

### 6.1 Test in sandbox

1. Usare le credenziali sandbox di Bridge
2. Collegare un conto di test
3. Eseguire lo scenario manualmente in Make ("Run once")
4. Verificare:
   - Il webhook riceve gli eventi correttamente
   - Le transazioni vengono recuperate
   - Il filtro funziona (solo entrate)
   - La query Zuora trova le fatture
   - Il pagamento viene creato correttamente su Zuora

### 6.2 Checklist pre-produzione

- [ ] Passare alle credenziali Bridge di **produzione**
- [ ] Verificare che la banca del cliente sia supportata
- [ ] Definire la logica di matching definitiva (importo, riferimento, o cliente)
- [ ] Configurare le notifiche per i pagamenti non riconciliati
- [ ] Attivare lo scheduling dello scenario (o lasciarlo in modalita' webhook)
- [ ] Testare con transazioni reali di piccolo importo
- [ ] Verificare la gestione dei duplicati (parametro `since`)
- [ ] Configurare la sicurezza del webhook (verifica firma)

### 6.3 Attivazione

1. In Make, attivare lo scenario (toggle ON)
2. Lo scenario restera' in ascolto degli eventi webhook da Bridge
3. Monitorare le prime esecuzioni nella cronologia dello scenario Make

---

## Riepilogo architettura finale

```
 BRIDGE API                    MAKE.COM                         ZUORA
 ──────────                    ────────                         ─────

 Conto bancario          ┌──────────────────┐
 si aggiorna             │ 1. Webhook        │
 ────────────────────►   │ 2. Auth Bridge    │
                         │ 3. GET transazioni│
                         │ 4. Filtro entrate │
                         │ 5. Iteratore      │
                         │ 6. Query fatture  │──────► ZOQL search
                         │ 7. Crea pagamento │──────► POST /v1/payments
                         │                   │
                         │ [Se no match]     │
                         │ 8. Router         │
                         │ 9. Notifica       │──────► Email/Sheets/Slack
                         └──────────────────┘
```

---

## Riferimenti

- [Bridge API - Documentazione completa](https://docs.bridgeapi.io/)
- [Bridge API - Financial Data Aggregation](https://docs.bridgeapi.io/docs/financial-data-aggregation)
- [Bridge API - Gestione transazioni](https://docs.bridgeapi.io/docs/manage-your-transactions)
- [Bridge API - Webhooks](https://docs.bridgeapi.io/docs/webhooks)
- [Bridge API - Autenticazione](https://docs.bridgeapi.io/docs/user-creation-authentication)
- [Zuora - Create a payment](https://developer.zuora.com/v1-api-reference/api/operation/POST_CreatePayment/)
- [Zuora - ZOQL Query](https://developer.zuora.com/v1-api-reference/api/operation/Action_POSTquery/)
- [Zuora su Make.com](https://apps.make.com/zuora)
- [Make.com - Modulo HTTP](https://www.make.com/en/help/app/http)
- [Make.com - Webhooks](https://help.make.com/webhooks)
