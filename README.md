# myne Connect API

myne is the hospitality CRM at [myne.network](https://myne.network). This HTTP API is for a partner system that keeps its own data in sync with myne.

The reference is [docs.myne.network/api/brands](https://docs.myne.network/api/brands/).

OpenAPI: [openapi.json](https://docs.myne.network/api/brands/openapi.json)

Production: `https://connect.myne.network`

Development: `https://connect.dev.myne.network`

Create a client in myne under API Credentials, then call `GET /v1/me` to see which brand it reaches. Send HTTP Basic, or a Bearer token from `POST /v1/token`.

## Postman

- [Starter collection](https://docs.myne.network/api/brands/postman/myne-connect-brands-api-basic.postman_collection.json)
- [Full collection](https://docs.myne.network/api/brands/postman/myne-connect-brands-api.postman_collection.json)
- [Environment](https://docs.myne.network/api/brands/postman/myne-connect-brands.postman_environment.json)

## Routes

### Authorisation

Start here. Create API Credentials in myne, then confirm which brand they reach before you call other routes.

You have one Client ID. Use it two ways:

- **[HTTP Basic](https://docs.myne.network/api/brands/#tag/HTTP-Basic)** — send the ID and secret on each request. Creating brand only. No token step.
- **[OAuth](https://docs.myne.network/api/brands/#tag/OAuth)** — mint a Bearer token for this brand, or for another myne brand that Allows the client.

Call **Get credential scope and brand identity** first. You do not pass `brand_id` on that path — the credential or token selects the brand. Use the returned `brand_id` on every other `/v1/brands/{brand_id}/…` route.

On that same response, read `brand.organisation` when present to see Head office / venue relationships (`role`, `head_office_brand`, `sibling_brands`). Details: **[Brand](https://docs.myne.network/api/brands/#tag/Brand)** and [Organisation (Head office group)](https://docs.myne.network/api/brands/#glossary-organisation-head-office-group).

Send `Authorization` on every request to the final `connect.myne.network` `/v1` URL. Do not rely on following redirects for auth.

Rotate secret keeps the same Client ID and invalidates outstanding access tokens. Partners do not create Auth0 apps.

- `GET /v1/me` - Get credential scope and brand identity

### HTTP Basic

Send your Client ID and secret on each request. There is no token step.

This only reaches the **creating** brand — the brand where you added the client in myne.

1. Open [API Credentials](https://app.myne.network/settings/integration/selected/brand-basic-auth) as a **brand admin**. Add a client. Copy **Client ID** (`myne_api_…`) and **Client Secret** (shown once).
2. Call `GET https://connect.myne.network/v1/me` with:

   `Authorization: Basic base64(client_id:client_secret)`

3. Read `response.brand_id` and `response.source`. Use that `brand_id` on every other path. If `response.brand.organisation` is present, note `role`, `head_office_brand`, and `sibling_brands` for multi-venue context.

Path `brand_id` must match the credential. Resource errors look like `{ "message": "…" }`.

### OAuth

Mint a Bearer token, then send `Authorization: Bearer {access_token}` on resource calls. Access tokens last **one hour**. Issuing another access token does not invalidate earlier ones; they stay valid until that expiry, or until you rotate the secret or Revoke the grant.

Call `POST https://connect.myne.network/v1/token` (this Connect host only). JSON body is preferred. You can also send `client_id` and `client_secret` as HTTP Basic on that call, or as `application/x-www-form-urlencoded`.

Token errors use `error` / `error_description` (not the resource `{ message }` envelope).

## This brand

Use this when you only need the creating brand. There is no refresh token.

```json
{ "grant_type": "client_credentials", "client_id": "myne_api_…", "client_secret": "…" }
```

Then call **Get credential scope and brand identity** with `Authorization: Bearer {access_token}`.

## Other myne brands

Use this when another brand Allows your Client ID. Each Allow and code exchange issues its own refresh token. Refreshing one token rotates only that token; other refresh tokens for the same brand stay valid.

1. On the client in [API Credentials](https://app.myne.network/settings/integration/selected/brand-basic-auth), save https redirect URLs (one per line, exact match). `http` localhost is allowed on development only. An empty redirect list cannot authorize.
2. Send a brand **admin** to authorize in the browser:

   `https://app.myne.network/oauth/authorize?client_id=myne_api_…&redirect_uri=https://partner.example/oauth/callback&response_type=code&state=YOUR_STATE`

   Development: `https://app.dev.myne.network/oauth/authorize` with the same query. They sign in, pick that brand, and Allow. Deny returns `error=access_denied` to your redirect. Unknown redirects are not sent to an unregistered host. PKCE S256 is accepted (`code_challenge` and `code_challenge_method=S256`).
3. Exchange the code (same `redirect_uri`, exact match). A code cannot be reused.

   ```json
   { "grant_type": "authorization_code", "client_id": "…", "client_secret": "…", "code": "…", "redirect_uri": "…" }
   ```

   The response includes `access_token`, `refresh_token`, `expires_in`, and the granted `brand_id`.
4. Refresh before the hour is up. That refresh token rotates: use the new `refresh_token`; the one you just used fails. Other refresh tokens for the same brand stay valid. Earlier access tokens stay valid until they expire.

   ```json
   { "grant_type": "refresh_token", "client_id": "…", "client_secret": "…", "refresh_token": "…" }
   ```

Then call `GET /v1/me` or `/v1/brands/{brand_id}/…` with Bearer. Path `brand_id` must match the token.

- `POST /v1/token` - Get an access token

### Brand

Partner-safe brand display settings—name, logos, colours, and contact fields.

### Where to see relationships

1. Call **[Get credential scope and brand identity](https://docs.myne.network/api/brands/#operation/getConnectMe)** (`GET /v1/me`) after auth — read `response.brand`.
2. Or call **[Get brand bootstrap configuration](https://docs.myne.network/api/brands/#operation/getBrandContext)** (`GET /v1/brands/{brand_id}/brand`) for the same brand object without credential metadata.

When this brand is in a Head office group, `organisation` is present:

- `role` — `venue` or `head_office`
- `head_office_brand` — parent Head office (`id` + `name`)
- `sibling_brands` — child brands rolled up under the head office. When `role` is `head_office`, this is the child brand list. When `role` is `venue`, it is the other child brands (excludes this brand and the head office)

A head office brand usually has no subscription of its own. API and MCP authorisation use its paid plan when it has one, otherwise the organisation's paid plan or the highest paid plan among those child brands.

Solo brands return `organisation: null`. Resource paths stay scoped to this brand’s `id` — org fields are context only (see [Organisation (Head office group)](https://docs.myne.network/api/brands/#glossary-organisation-head-office-group)). For Collect Across Venues on evaluate, stamp brand ids on `venue_progress` match these ids.

- `GET /v1/brands/{brand_id}/brand` - Get brand bootstrap configuration

### Integrations

Connected apps and data sources for the brand, without secrets or tokens.

- `GET /v1/brands/{brand_id}/integrations` - List connected integrations for a brand

### Location

Venues for the brand. Use location IDs when scoping customers, sync, and promotions.

- `GET /v1/brands/{brand_id}/locations` - List locations for a brand
- `GET /v1/brands/{brand_id}/locations/{location_id}` - Get a location by id

### Customer

Browse, create or update, and load customer profiles—including extended timeline data.

- `GET /v1/brands/{brand_id}/customers/by-external-id` - Get a customer by external id
- `POST /v1/brands/{brand_id}/customers/by-external-id/extended` - Upsert extended customer data by external id
- `GET /v1/brands/{brand_id}/customers/extended/properties` - List declared contact-extended properties for your source
- `POST /v1/brands/{brand_id}/customers/extended/properties` - Replace declared contact-extended properties for your source
- `GET /v1/brands/{brand_id}/customers` - Browse customers for a brand
- `POST /v1/brands/{brand_id}/customers` - Upsert a customer by external id
- `GET /v1/brands/{brand_id}/customers/{customer_id}/membership` - List a customer's clubs and shares
- `POST /v1/brands/{brand_id}/customers/{customer_id}/membership` - Set a customer's club and share
- `POST /v1/brands/{brand_id}/customers/{customer_id}/membership/remove` - Remove a customer from a club
- `GET /v1/brands/{brand_id}/memberships` - List membership types and teams
- `POST /v1/brands/{brand_id}/memberships` - Create, rename, or archive a type or team
- `POST /v1/brands/{brand_id}/customers/{customer_id}/events` - Record a customer event
- `POST /v1/brands/{brand_id}/customers/by-external-id/events` - Record a customer event by external id
- `POST /v1/brands/{brand_id}/customers/search` - Search customers with advanced filters
- `GET /v1/brands/{brand_id}/customers/{customer_id}` - Get a customer by id
- `GET /v1/brands/{brand_id}/customers/{customer_id}/extended` - Get extended customer profile

### Customer groups

Customer groups and which customers belong to them. Membership may refresh dynamically, on a schedule, via import replace, or through automation-driven changes.

- `GET /v1/brands/{brand_id}/filter-groups` - List customer groups
- `GET /v1/brands/{brand_id}/filter-groups/{group_id}/customers` - Browse customers in a customer group
- `GET /v1/brands/{brand_id}/customers/{customer_id}/filter-groups` - List customer groups for a customer

### Credit

Stored-value / cashback balance, ledger history with reason, and top-up.

- `GET /v1/brands/{brand_id}/customers/{customer_id}/credit` - Get customer credit balance and wallet pass identifiers
- `POST /v1/brands/{brand_id}/customers/{customer_id}/credit` - Add credit to a customer
- `GET /v1/brands/{brand_id}/customers/{customer_id}/credit/ledger` - Get customer credit ledger

### Points

Brand Points balance, ledger history with reason, and top-up when points are enabled.

- `GET /v1/brands/{brand_id}/customers/{customer_id}/points` - Get customer points balance
- `POST /v1/brands/{brand_id}/customers/{customer_id}/points` - Add points to a customer
- `GET /v1/brands/{brand_id}/customers/{customer_id}/points/ledger` - Get customer points ledger

### Products

Product catalog browse, search, and category metadata—including surface-specific external IDs.

- `GET /v1/brands/{brand_id}/products` - Browse products for a brand
- `GET /v1/brands/{brand_id}/products/{product_id}` - Get a product by id
- `GET /v1/brands/{brand_id}/products/by-external-id` - Get a product by external id
- `POST /v1/brands/{brand_id}/products/search` - Search products with advanced filters
- `GET /v1/brands/{brand_id}/categories` - Browse product categories for a brand
- `GET /v1/brands/{brand_id}/categories/{category_id}` - Get a product category by id

### Promotions

This section covers offers in myne: listing what is set up, checking who can see or use them, and recording a reward on an open sale at a POS or ordering app.

Read the life cycle below first. Then open **Evaluate promotions**, **Apply a promotion**, or **Complete promotions** for the fields of that one call. Linked words open the matching [glossary](https://docs.myne.network/api/brands/#glossary) definition.

A [Promotion](https://docs.myne.network/api/brands/#glossary-promotion) is the offer. A [Surface](https://docs.myne.network/api/brands/#glossary-surface) is where the sale happens (register, ordering, join page, and so on). [Show vs available](https://docs.myne.network/api/brands/#glossary-show-vs-available) is the difference between who can see an offer and who can use it.

Join-page claim is not an API call. Some offers must be claimed on the join page before they can be redeemed. Evaluate still returns those offers, marked unavailable with `CLAIM_REQUIRED`. Apply and complete reject with the same code. You can list **Claimed** customer groups and their members; you cannot add members or assign a claim through this API.

**Collect Across Venues** (`venue_unlock`) is a passport offer: the same action at each selected site (or each selected child brand under Head office) unlocks a reward. On `lsk` / `lso` evaluate, incomplete passports return `venue_progress` and `non_redeemable_cause.code` `VENUE_UNLOCK_NOT_ELIGIBLE`. Browse, get, evaluate, apply, and complete return the promotion stored on the brand in the request. Stamp `brand_id` values on `venue_progress` match ids from `brand.organisation` on **[Get credential scope and brand identity](https://docs.myne.network/api/brands/#operation/getConnectMe)** or **[Get brand bootstrap configuration](https://docs.myne.network/api/brands/#operation/getBrandContext)** — see [Organisation (Head office group)](https://docs.myne.network/api/brands/#glossary-organisation-head-office-group).

To list which promotions can show — for the brand catalog or for one customer — without an open order, use **Browse promotions**, **List promotions for a customer**, or **Search promotions**. Optional `integration_type` on those list calls is only a coarse filter when you do not yet know which app will evaluate the sale (`ordering`, `listing`, or `ecommerce`). It does not replace `surface`. Do not send `integration_type` on evaluate, apply, or complete. Those open-order calls always need `surface` (`lsk` or `lso`).

### Redeeming on a POS or ordering app

The expected life cycle is: check what fits, take the money off, apply (lock) the reward, then record the redemption when the customer has paid. You take the money off in your POS. myne does not change the ticket.

Use **one** way to record the redemption:

- If paid sales from this POS already arrive in myne, mark the order (step 4). When that paid sale arrives, myne records the redemption. Do not send Complete promotions.
- If paid sales from this POS do not arrive in myne, skip step 4. When the customer has paid, send **Complete promotions** (step 5).

Follow these five steps in order.

<div style="overflow-x:auto;margin:1em 0 1.25em">
<table role="presentation" style="border-collapse:separate;border-spacing:0.5rem;width:100%;min-width:52rem;text-align:center;font-size:0.92em">
  <tr>
    <td style="border:1px solid #c5c5c5;border-radius:6px;padding:0.65rem 0.5rem;background:#fafafa;vertical-align:top;width:18%">
      <strong>1. Check what fits</strong><br/>
      <span style="color:#666">Ask which rewards<br/>fit this open order</span>
    </td>
    <td style="vertical-align:middle;color:#888;font-size:1.25em;width:2%">→</td>
    <td style="border:1px solid #c5c5c5;border-radius:6px;padding:0.65rem 0.5rem;background:#fafafa;vertical-align:top;width:18%">
      <strong>2. Take the money off</strong><br/>
      <span style="color:#666">You change the ticket<br/>in your POS</span>
    </td>
    <td style="vertical-align:middle;color:#888;font-size:1.25em;width:2%">→</td>
    <td style="border:1px solid #c5c5c5;border-radius:6px;padding:0.65rem 0.5rem;background:#fafafa;vertical-align:top;width:18%">
      <strong>3. Apply (lock the reward)</strong><br/>
      <span style="color:#666">Send Apply a promotion<br/>for this open order</span>
    </td>
    <td style="vertical-align:middle;color:#888;font-size:1.25em;width:2%">→</td>
    <td style="border:1px solid #c5c5c5;border-radius:6px;padding:0.65rem 0.5rem;background:#fafafa;vertical-align:top;width:18%">
      <strong>4. Mark the order</strong><br/>
      <span style="color:#666">Only if paid sales<br/>already go to myne</span>
    </td>
    <td style="vertical-align:middle;color:#888;font-size:1.25em;width:2%">→</td>
    <td style="border:1px solid #c5c5c5;border-radius:6px;padding:0.65rem 0.5rem;background:#fafafa;vertical-align:top;width:18%">
      <strong>5. Record the redemption</strong><br/>
      <span style="color:#666">When paid: myne records it,<br/>or you send Complete</span>
    </td>
  </tr>
</table>
</div>

Before the customer pays, the sale is an open **order**. After the customer pays, myne can store a [Transaction](https://docs.myne.network/api/brands/#glossary-transaction). Recording a promotion redemption does not create that purchase. The purchase is created when the POS or ordering system sends the sale.

#### 1. Check what fits

Call **Evaluate promotions** while the order is open. We need the [Customer](https://docs.myne.network/api/brands/#glossary-customer) (or the id you already synced under your [External source](https://docs.myne.network/api/brands/#glossary-external-source)), each line’s [product id on each line](https://docs.myne.network/api/brands/#glossary-order-line-pos-id) for this [Surface](https://docs.myne.network/api/brands/#glossary-surface), and where you are selling (`lsk` for register, `lso` for ordering).

Send your [order id](https://docs.myne.network/api/brands/#glossary-basket-id-and-myne-reference) as well, so later calls use the same order. myne sends that id back unchanged.

If the offer depends on venue, send a location id that matches how this place of sale names venues.

What happens: myne returns which rewards fit this customer and these lines, and how much to take off. This does not lock a reward.

For [Buy X Get Y](https://docs.myne.network/api/brands/#glossary-buy-x-get-y) offers, paid X units are reserved before Y is discounted — Buy 1 Get 1 Free needs two matching units on the order.

#### 2. Take the money off in your POS

You need the discount amount and method from step 1. Apply that change on the ticket in your POS or ordering system. myne does not change the ticket for you.

(Optional: expand the detail block below for how that looks on a register versus ordering.)

#### 3. Apply a promotion (lock the reward)

Skip this step if you only call **Complete promotions** at the end of the sale with `discounts[]` (see step 5).

Otherwise call **Apply a promotion**. We need the same [order id](https://docs.myne.network/api/brands/#glossary-basket-id-and-myne-reference) as step 1, the customer, the [Surface](https://docs.myne.network/api/brands/#glossary-surface) (`lsk` or `lso`), and which [Promotion](https://docs.myne.network/api/brands/#glossary-promotion) they are using (`promotion_id`).

What happens: the promotion is applied (locked) on this open order. It is not redeemed yet. Points, cashback payment, and the redemption on the customer record wait until step 5. This does not take payment and it does not change the ticket.

[Promotion stacking](https://docs.myne.network/api/brands/#glossary-promotion-stacking): if the promotions allow it, apply more than one promotion on the same order. Use the same order id each time. One later complete call records every locked reward on that order.

#### 4. Mark the order (only if paid sales already go to myne)

Skip this step if you will send **Complete promotions** when the customer pays.

If this POS already sends paid sales into myne, mark the open order so myne can match the payment to the locked reward. Write the [basket_id and MYNE reference](https://docs.myne.network/api/brands/#glossary-basket-id-and-myne-reference) onto the order: prefix MYNE, value = the order id from step 3. Do not write the promotion id.

If you skip this mark and you also skip Complete promotions, the customer can pay and myne will not record the redemption.

#### 5. Record the redemption when the customer has paid

To move from locked to redeemed, use **one** of these paths:

- **Paid sales already go to myne** — you marked the order in step 4. When that paid sale arrives, myne records the redemptions. You do not send Complete promotions.
- **Paid sales do not go to myne (after apply)** — when the customer has paid, call **Complete promotions** with the same order id, customer, surface (`lsk`, `lso`, `bopple`, or `chewzie`), and paid product lines. One call records every locked reward on that order. Optional `discounts[]` amounts are for reporting.
- **Paid sales do not go to myne (end-of-sale only)** — skip apply. On **Complete promotions**, send your order id as `basket_id`, plus `discounts[]` with each `promotion_id` and `amount_in_cents` you redeemed on the POS. myne locks and records in that one call. Unknown `promotion_id` returns 404. The same complete again for that basket does not double-redeem.

If the venue does not match the offer, myne can return success with nothing redeemed.

Recording the redemption does not create the paid purchase in myne. That [Transaction](https://docs.myne.network/api/brands/#glossary-transaction) is created when the POS or ordering system sends the sale.

<details>
<summary><strong>Optional detail — how to take money off in the POS</strong></summary>

<p>After step 1, myne tells you how to take money off for that place of sale:</p>
<ul><li><strong>Register</strong> — add a negative-priced promotion product for the discount amount</li><li><strong>Ordering, whole order</strong> — use the POS order-level discount</li><li><strong>Ordering, line items</strong> — use the POS line-level discount</li><li><strong>Other / not set</strong> — take the money off in your own system</li></ul>
<p>The promotion id is not a POS product id. Use it only when you Apply a promotion (step 3).</p>
</details>

### Next

To list what can show without an open order, open **Browse promotions** or **List promotions for a customer** (optional `integration_type` — customer groups only, no app). For an open order, open **Evaluate promotions** (step 1), **Apply a promotion** (step 3), and **Complete promotions** (step 5, when you record the redemption yourself). Those three always need `surface` (`lsk`, `lso`, `bopple`, or `chewzie` for apply/complete; evaluate also accepts other catalog surfaces). Do not send `integration_type` on them.

- `GET /v1/brands/{brand_id}/promotions` - Browse promotions for a brand
- `GET /v1/brands/{brand_id}/customers/{customer_id}/promotions` - List promotions for a customer with eligibility
- `GET /v1/brands/{brand_id}/promotions/by-external-id` - List promotions by partner external id
- `GET /v1/brands/{brand_id}/promotions/{promotion_id}` - Get a promotion by id
- `POST /v1/brands/{brand_id}/promotions/{promotion_id}/extended` - Upsert partner extended mapping on a promotion
- `DELETE /v1/brands/{brand_id}/promotions/{promotion_id}/extended` - Delete partner extended mapping on a promotion
- `POST /v1/brands/{brand_id}/promotions/search` - Search promotions with advanced filters
- `POST /v1/brands/{brand_id}/promotions/evaluate` - Check which rewards fit this open order
- `POST /v1/brands/{brand_id}/promotions/apply` - Apply a promotion (lock the reward on this open order)
- `POST /v1/brands/{brand_id}/promotions/complete` - Record the redemption after the customer has paid

### Transactions

Paid purchase history and line-item detail for customers. An open sale is an **order**. After the customer pays, myne can store a transaction. Purchases are created when the POS or ordering system sends the sale. Recording a promotion redemption does not create a purchase.

- `GET /v1/brands/{brand_id}/customers/{customer_id}/transactions` - List transactions for a customer
- `GET /v1/brands/{brand_id}/transactions/{transaction_id}` - Get a transaction by id
- `POST /v1/brands/{brand_id}/transactions/search` - Search transactions with filters

### Activities

CRM activity feed and manual notes on contacts—distinct from Customer events writes.

- `GET /v1/brands/{brand_id}/activities/manual-types` - List manual activity type labels
- `GET /v1/brands/{brand_id}/customers/{customer_id}/activities` - List activities for a customer
- `POST /v1/brands/{brand_id}/customers/{customer_id}/activities/manual` - Record a manual CRM activity
- `POST /v1/brands/{brand_id}/activities/search` - Search activities with filters

### Tasks

Staff follow-up tasks: browse, get, and search by assignee, due date, status, business, or customer.

- `GET /v1/brands/{brand_id}/tasks` - Browse tasks for a brand
- `GET /v1/brands/{brand_id}/tasks/{task_id}` - Get a task by id
- `GET /v1/brands/{brand_id}/customers/{customer_id}/tasks` - List tasks for a customer
- `POST /v1/brands/{brand_id}/tasks/search` - Search tasks with advanced filters

### Businesses

Browse and retrieve B2B business profiles and extended data.

- `GET /v1/brands/{brand_id}/businesses/by-external-id` - Get a business by external id
- `GET /v1/brands/{brand_id}/businesses` - Browse businesses for a brand
- `GET /v1/brands/{brand_id}/businesses/{business_id}` - Get a business by id
- `GET /v1/brands/{brand_id}/businesses/{business_id}/extended` - Get extended business profile

### Sync

Batch upsert contacts, businesses, business–contact links, and extended metadata.

- `POST /v1/brands/{brand_id}/sync/batch` - Batch upsert contacts, businesses, and links

### CRM Embed

Mint short-lived tokens to load CRM embed widgets in your app.

- `POST /v1/brands/{brand_id}/crm-embed/token` - Mint a short-lived Bearer token for CRM embed

### Webhooks

Subscribe HTTPS destinations to brand events. Signing secret is returned only on create and rotate. Verify `X-Myne-Signature` with HMAC-SHA256 over `{unix_ts}.{rawBody}` using `crypto.timingSafeEqual`. Use `X-Myne-Delivery-Id` for idempotency. Poll collection GETs with `updated_since` when you prefer pull.

- `GET /v1/brands/{brand_id}/webhooks` - List outbound webhook subscriptions
- `POST /v1/brands/{brand_id}/webhooks` - Create an outbound webhook subscription
- `GET /v1/brands/{brand_id}/webhooks/topics` - List outbound webhook topics
- `GET /v1/brands/{brand_id}/webhooks/{webhook_id}` - Get an outbound webhook subscription
- `POST /v1/brands/{brand_id}/webhooks/{webhook_id}` - Update an outbound webhook subscription
- `POST /v1/brands/{brand_id}/webhooks/{webhook_id}/rotate` - Rotate the outbound webhook signing secret
- `POST /v1/brands/{brand_id}/webhooks/{webhook_id}/remove` - Remove an outbound webhook subscription
- `POST /v1/brands/{brand_id}/webhooks/{webhook_id}/ping` - Send a signed ping to the destination
- `GET /v1/brands/{brand_id}/webhooks/{webhook_id}/deliveries` - List recent outbound webhook deliveries

### Objects

- `GET /v1/brands/{brand_id}/object-types/{slug}/records` - List records of an object type
- `POST /v1/brands/{brand_id}/object-types/{slug}/records` - Create or update a record by external id
- `GET /v1/brands/{brand_id}/object-types/{slug}/records/{record_id}` - Get one object record
- `POST /v1/brands/{brand_id}/object-types/{slug}/actions/{action_id}` - Run a record action
- `POST /v1/brands/{brand_id}/object-types/{slug}/enrol` - Enrol a record on the type journey
