---
name: integrar-veribai
description: Integrate the VeriBai API (VeriFactu for the Spanish AEAT, and TicketBAI for the Araba, Bizkaia and Gipuzkoa foral treasuries) into the user's invoicing software, or review an existing integration. Use it when the user wants to issue, cancel or correct invoices with VeriBai (emitir, anular o rectificar facturas), have VeriBai render the invoice PDF with its QR, receive its webhooks, check a record's status, or when the code already calls sandbox.veribai.com, api.veribai.com or manage-api.veribai.com, or uses the veribai Python package. Also use it for questions about how VeriBai works while integrating it (plans, limits, regulation, support).
license: Apache-2.0
---

# Integrate VeriBai

VeriBai is a REST API that validates, chains and submits invoicing records to **VeriFactu**
(AEAT) and **TicketBAI** (the foral treasuries of Araba, Bizkaia and Gipuzkoa). TicketBAI
records are also signed.
This skill tells you **how** to integrate it correctly. The **facts** (fields, codes, limits)
live in the public documentation: read them there, never from memory.

Talk to the user in their language. The docs, the API's field names and its error messages are
in Spanish; keep identifiers exactly as written.

## Two routes

This skill has two routes. Decide which one applies before doing anything else, and say it to
the user.

- **Route 1, implement.** There is no VeriBai integration yet, or a new part is being added
  (another tax system, webhooks, corrections, the PDF path). Follow
  [Route 1](#route-1-implement-an-integration): understand the case, write the code applying
  the rules, then close with the checklist.
- **Route 2, review.** The code already calls VeriBai and the user wants it checked, audited
  or debugged. Follow [Route 2](#route-2-review-an-existing-integration): read the code,
  compare it with the checklist, and report; change nothing until asked.

If code exists and the user asks for a new feature, do both: implement the feature (Route 1),
then review what it touches (Route 2). Both routes share the limits, the rules in step 2 of
Route 1, and one checklist: [references/checklist.md](references/checklist.md).

## Where things are

Full documentation, as markdown for agents: **https://veribai.com/llms.txt**. Every page has a
`.md` version. Read the relevant page before writing code for that endpoint; the contract
overrides anything you remember or assume. Questions about the product rather than the API
(plans and pricing, regulation, contract, support) are answered in the FAQ:
https://veribai.com/faq.md. If you prefer one file, the FAQ and the whole documentation are also
at https://veribai.com/llms-full.txt.

| You need | Page |
| --- | --- |
| Overview and first submission | https://veribai.com/docs/introduccion.md |
| Keys, environments, rotation | https://veribai.com/docs/autenticacion.md, https://veribai.com/docs/entornos.md |
| Which system applies to each issuer | https://veribai.com/docs/verifactu-o-ticketbai.md |
| Self-issuing or issuing for third parties | https://veribai.com/docs/modelo-b2b2c.md |
| VeriFactu submission, field by field | https://veribai.com/docs/crear-factura-verifactu.md, https://veribai.com/docs/api/verifactu.md |
| TicketBAI submission, field by field | https://veribai.com/docs/crear-factura-ticketbai.md, https://veribai.com/docs/api/ticketbai.md |
| Worked examples, one page per case (request body, response, errors) | https://veribai.com/docs/ejemplos-verifactu.md, https://veribai.com/docs/ejemplos-ticketbai.md (indexes; each case at `/docs/ejemplos-<sistema>/<caso>.md`) |
| Fixing (subsanar), cancelling, corrective invoices | https://veribai.com/docs/rectificar-anular.md |
| Invoicing a foreign customer | https://veribai.com/docs/cliente-extranjero.md |
| Dates | https://veribai.com/docs/fechas.md |
| Status, QR, XML, listings, each record's sent XML and the authority's answer | https://veribai.com/docs/consultar.md, https://veribai.com/docs/api/facturas.md |
| Emitting the invoice and getting the PDF (VeriBai renders it) | https://veribai.com/docs/api/documentos.md |
| Errors and what to retry | https://veribai.com/docs/api/errores.md |
| Limits, pagination, conventions | https://veribai.com/docs/api/limites.md |
| Webhooks | https://veribai.com/docs/api/webhooks.md |
| Registering issuers (clientes) | https://veribai.com/docs/api/clientes.md |
| Representation before the tax authority | https://veribai.com/docs/api/representacion.md |
| Official Python client | https://veribai.com/docs/cliente-python.md |
| Plans, pricing, regulation, contract and support | https://veribai.com/faq.md |

If a page contradicts this skill, **the page wins**; tell the user.

**Before sending the person to VeriBai support**, look for the answer in the FAQ and in the page
for the endpoint or error involved, and give it to them if it is there. Suggest writing to
support only when neither answers it, or when a page or this skill says to contact support. Then
help them write a message support can act on: the environment (Sandbox or LIVE), the endpoint,
the error `code` and its message, the invoice's identity (issuer, serie, number, issue date) and
the `idRegistro` if there is one, and what they expected. Never put an API key in it.

## Your limits as an agent

An invoicing record cannot be deleted. Even in Sandbox, every submission is sealed into the
issuer's hash chain and reaches the tax authority's test environment.

- **Never submit invoices yourself.** You write the code; the person runs it. If they
  explicitly ask you to run a test against Sandbox, first remind them that it leaves a permanent
  test record and spends their key's quota.
- **Never against LIVE.** Do not use LIVE keys, do not switch a configuration to `live`, and do
  not run anything against `api.veribai.com`. Going to production is the person's decision, made
  in their configuration. That includes the DNI-and-selfie signature of the representation
  (`firmar-identidad`): it is LIVE-only, verifies a real person and its sessions are billed.
- **Never put a key in code** or in a versioned file. Use environment variables or a secrets
  manager.
- **In examples and tests, use placeholder NIFs**: issuer `B00000000`, recipient `B11111119`.
  Unit tests mock HTTP; they do not call the API. The placeholders are for code examples and
  mocked tests only: the API rejects them (registering `B00000000` as a client returns
  `400 VALIDATION_ERROR`; see `api/clientes.md`), so what the person actually runs in Sandbox
  needs a real NIF, their own company's or that of a client who authorises it.

## Route 1: implement an integration

### 1. Understand the case before writing code

Find out, asking if needed:

- **Who issues.** The user's own company (self-issuing), or the companies it serves (issuing
  for third parties)? Every issuer must be registered under their account, or the API returns
  `403 FORBIDDEN`: one fixed message, the same whether the issuer belongs to another account,
  does not exist or is inactive, so check it with `GET /v1/clientes/{nif}`. Each NIF has its
  own chain, independent of the others.
  For software serving many small businesses there are two valid models; ask which one:
  - **One account, the end users registered as issuers (clientes)**, the agency model. One
    key, one account; on LIVE every issuer needs a signed representation. Issuing for third
    parties needs the Plataforma or Dedicado plan; Esencial covers the account's own NIF only
    (https://veribai.com/precios).
  - **One software, many VeriBai accounts.** Each end user opens their own VeriBai account,
    pastes their own API key into the software, and every invoice is self-issued by that
    account. The software holds **one key per customer, never shared across customers**.
    Verify each key at startup with `GET /v1/cuenta` and label it by what it returns
    (`nifClientePrincipal`, `entorno`), never by what the user typed. Quota and throttling are
    per key. Rotation and revocation happen in each customer's own dashboard, so the software
    needs a "paste a new key" screen; a key change must never require a deploy.
- **Which system.** Decided by where each issuer pays tax, not by the integrator: VeriFactu
  (AEAT) or TicketBAI (and which province). A TicketBAI issuer on a VeriFactu route gets
  `400 TAX_SYSTEM_MISMATCH`; a VeriFactu issuer, or the wrong province, on a TicketBAI route
  gets `400 PROVINCE_MISMATCH`. Software serving issuers of both needs both paths.
  In **Bizkaia**, an issuer that is an autónomo, or whose NIF starts with `E` or `J`, needs
  `epigrafeIAE` on its client record (`api/clientes.md`); without it the TicketBAI submission
  returns `400` before anything is signed. Set it when registering the issuer, not at the
  first invoice.
- **Who builds the invoice document.** Two paths; settle this before writing any code.
  - **(a) The user's software renders the invoice.** It computes the record, submits it with
    `POST /v1/verifactu/crear` or `POST /v1/ticketbai/crear`, gets the QR back (`consultar.md`)
    and prints it on the document it hands to the customer. The software is the invoicing
    software and owns the PDF.
  - **(b) VeriBai emits the invoice and returns the PDF.** The software sends the **commercial**
    lines (concept, quantity, unit price without VAT, discount %, fiscal keys per line) to
    `POST /v1/documentos/emitir`; VeriBai derives the fiscal record, files it, renders the PDF
    with the official QR already placed and returns it as `pdfBase64` (`api/documentos.md`).
    Choose this path when the user does not want their software to act as the invoicing
    software, has no PDF engine, or wants the regulated QR placement handled for them. Same API
    key, same host per environment; it works for the account's own NIF and for any registered
    issuer (B2B2C). The issuer block on the PDF (name and fiscal address) comes from the
    issuer's client row in VeriBai, never from the request body.
  Do not build a PDF generator for a user who wants path (b), and do not route a user who
  already renders invoices through path (b): the paths are alternatives, not layers.
- **Which operations.** Submissions, corrective invoices, cancellations, simplified invoices,
  foreign customers. Read the page for each, and start each request body from the example page
  for that case (corrective, exempt, intra-community, simplified, with surcharge, with
  withholding…; indexes in the table above) instead of assembling it from the field reference
  alone. The examples are templates to adapt, not bodies to send as they are: their NIFs,
  series and dates are fictitious, and the corrective, subsanación and cancellation ones refer
  to invoices from other cases.
- **Language and stack.** In Python, use the official `veribai` package (`pip install veribai`):
  it already handles retries, formats, waiting for the verdict, and webhooks. In any other
  language, call HTTP directly from the docs and apply the rules below yourself. The Python
  package has no method for `/v1/documentos/*` nor for a record's documents
  (`/v1/registros/{idRegistro}/xml` and `/respuesta`): call those routes with plain `requests`
  and the same key, and keep using the package for everything else.

### 2. Apply the rules almost every integrator skips

These are about **semantics**, not validation; no code generator infers them from the schema.

**`200` means _accepted_, not _filed_.** The tax authority's response, the one with legal
effect, comes later. Design for two moments: accepted, then registered or rejected.
- To learn the outcome, use **webhooks** (`factura.registrada`, `factura.rechazada`,
  `factura.anulada`, and on VeriFactu `factura.aceptada_con_errores`). Polling
  `GET /v1/facturas/{idFactura}/estado` is fine to start, but every call spends quota. In
  Python: `client.facturas.esperar_verdicto(...)`.
- **`factura.registrada` is sent once per invoice, at its first acceptance.** When a
  subsanación of an invoice that is already registered is accepted, no event is sent (if it is
  rejected, `factura.rechazada` is). Software that waits for a webhook there waits forever: read
  the verdict in `registros[]` of `GET /v1/facturas/{idFactura}`, or in the list below.
- **Webhooks alone are not enough: build the catch-up too.** An event that could not be
  delivered is not sent again later (see the webhook rules below). Read what was missed with
  `GET /v1/registros?nifEmisor=…&veredictoDesde=…`, one issuer at a time, following
  `proximaPagina` to the end. Deduplicate on `idFactura` + `idRegistro` + `estado`, never on
  `idRegistro` alone: it is unique only within one invoice.
- **A long `en_cola` is not a failure.** When a foral treasury's service is down, the TicketBAI
  record is not rejected: it stays `en_cola`, VeriBai resends the same signed file later, and
  the record carries `reintentosHacienda` and related fields (`api/facturas.md`, «Reintentos
  ante la hacienda foral»). No webhook is sent meanwhile. Do not time it out into a rejection
  and **do not resubmit**; keep waiting for the verdict.
- **`SUBMISSION_IN_PROGRESS` means wait, never resubmit.** It arrives as `404` when reading a
  record's XML or the authority's answer too early (retry the read in a few seconds), and as
  `409` on a TicketBAI `subsanar` whose original submission has no answer yet.
- **A rejected invoice is NOT filed**, and the obligation is the issuer's. A person must be
  told. **Never automatically resend the same data**: the result is the same rejection, and in
  TicketBAI every attempt advances the chain for good. Fix it with a correction (subsanación) or
  a corrective invoice (see `rectificar-anular.md`).
- **`factura.aceptada_con_errores` (VeriFactu only) is filed, but not finished.** The AEAT
  accepted the record with errors; no `factura.registrada` follows on its own. Not a rejection:
  read `datos.motivoErrores`, get the data corrected, and send a subsanación
  (`rectificar-anular.md`); `factura.registrada` arrives when that one is accepted. A webhook
  with a stored `eventos` list receives the event only after adding it (`PATCH`); without it,
  poll `GET /v1/registros?estado=aceptada_con_errores`.
- **In TicketBAI, `subsanar` corrects only a REJECTED invoice** (`api/ticketbai.md`).
  - Already registered: `409 ALREADY_REGISTERED_USE_RECTIFICATIVA`. Never retry; the change
    needs a corrective invoice (rectificativa) or a cancellation.
  - Original submission still awaiting its answer: `409 SUBMISSION_IN_PROGRESS`. Wait for the
    verdict and correct only if it is a rejection.
  - Gipuzkoa `409 RESEND_UNMODIFIED_REQUIRED` or `409 ZUZENDU_SOURCE_UNAVAILABLE`: stop and
    have the person contact VeriBai support. Never work around it by submitting again.
  - In Araba and Bizkaia a correction signs the invoice again, with a **new `idTbai` and QR**:
    replace the ones stored and reissue the document. In Gipuzkoa it keeps the **original
    `idTbai` and QR** (`viaZuzendu: true`), so the QR already handed over stays valid. Read
    them from the response; do not assume either behaviour for all provinces.
- Every record's sent XML and the authority's answer can be downloaded, useful for audits and
  for diagnosing a rejection: `GET /v1/registros/{idRegistro}/xml` and `/respuesta`, both with
  `nifEmisor` and `idFactura` (`api/facturas.md`, «Documentos de un registro»).

**An invoice's identity is issuer + serie + number + issue date (`fechaExpedicion`).**
- An identical resend does not duplicate: it returns `200` with the existing record. That is
  why a submission can be retried after a network failure. Do not add your own idempotency key.
- The same identity with a different `importeTotal` or `tipoFactura` is
  `409 INVOICE_IDENTITY_CONFLICT`: another invoice with an already-used number. **Do not
  retry**; it is a numbering bug to fix. Only those two fields are compared: if anything else
  changed on an invoice that is registered or still being processed, the answer is a `200` with
  the **original** record, and the change is not filed.
- **Persist the exact request (and its number) before sending it.** If the process dies without
  knowing whether it arrived, resend that same request, not a recomputed one.
- Production numbering is **sequential with no gaps, per serie**. When migrating from another
  system, start a new serie.

**Retry only what the docs mark as retryable.** Always branch on the error's `code` field,
never on `message` or on the HTTP status alone. `429` with exponential backoff; `4xx` is not
retried without fixing the request; some `500`s are **not** retryable (e.g.
`XML_PERSIST_ERROR` on TicketBAI `crear`; on `anular` the same code is safe to retry). A retry is
always the identical request. The full table is in `api/errores.md`: implement it from there.

**Amounts: `Decimal`, never `float`, sent as strings.** In floating point 0.1 is not 0.1, and
one cent off in a tax amount is a fiscal error. Never round silently: if an amount does not fit
the format, fail and let the person decide.

**Dates: `DD-MM-YYYY`, and "today" in peninsular Spanish time (`Europe/Madrid`).** A future
`fechaExpedicion` is rejected; between 00:00 and 02:00 Madrid time the UTC date is still
yesterday. Compute the date in `Europe/Madrid`, not in UTC or server time.

**Do not copy fiscal rules into the code.** Serialize types correctly and let the API be the
authority: it returns `400` with `errors[]`, sentences written for people that say which field
is wrong. Show them to the end user as they come; do not parse them to extract a field name, they
have no common form. The management API (issuers, webhooks) returns `message` without `errors`.
Local fiscal validation goes stale as soon as an authority changes a rule, and blocks invoices
the API would accept.

**Webhooks: verify the signature over the raw bytes, before parsing.**
- `X-VeriBai-Signature` is `sha256=` + HMAC-SHA256 of the **raw body** with the webhook secret.
  If the framework already parsed the JSON, those bytes are useless: read the raw body. Compare
  in constant time.
- Delivery is at-least-once: **deduplicate on `idEntrega`** (equal to `X-VeriBai-Delivery-Id`),
  which is identical on every retry.
- Respond `2xx` within 10 seconds and process in the background. Each event gets **3 attempts,
  about 60 seconds apart, and is then not delivered again**. After 20 consecutive failures the
  webhook is suspended, and events that happen while it is suspended or inactive are not sent
  when it is enabled again. Recover both with `veredictoDesde`.
- Events can arrive in any order, also those of one invoice: use `timestamp` and the invoice's
  own state, not the order of arrival.
- **Read `datos.tipoRegistro` before changing an invoice's status.** `factura.rechazada` covers
  three operations: `alta`, `subsanacion` and `anulacion`. With `anulacion` it is the
  cancellation that was rejected: the invoice is still registered, so do not mark it as rejected.
  On the events of a cancellation, `tipoFactura`, `importeTotal` and `cuotaTotal` are empty.
- **Branch on `evento` before reading `datos`, and ignore events you do not know** (still
  answering `2xx`). There are seven: the four `factura.*` ones and `representacion.firmada`,
  `representacion.en_revision`, `representacion.rechazada`, whose `datos` has **no invoice
  fields**. A webhook with no `eventos` filter receives all seven, so a handler that assumes
  every delivery is an invoice breaks on the first representation event. On those three, read
  the document's state from `datos.estadoRepresentacion`, never from the event name:
  `representacion.rechazada` is also sent when a DNI-and-selfie signing session is rejected or
  expires, and then the document stays `pendiente`.
- In Python: `veribai.webhooks.parse_entrega(cuerpo, cabeceras, secreto=...)` verifies and
  parses in one call.

**The QR must reach the end customer.** On path (a) the user's software prints it on the
invoice it hands over; how to get it: `consultar.md`. On path (b) it is already inside the PDF
VeriBai returns; the software only has to deliver that PDF.

**If VeriBai emits the invoice (path b, `/v1/documentos`).** The page has the fields; these are
the rules an integrator does not infer from it.
- **The body is the commercial document, never the record.** Lines with unit prices and
  percentages go in; `desglose`, `totales`, `cuota`… come out. A stray record field is a `400`
  naming it. Do not pre-compute VAT in the code: the API is the one rounding authority, and the
  `resumen` it returns is what to cross-check your own figures against.
- **`previsualizar` first, then `emitir`.** The preview returns a watermarked draft, persists
  nothing and consumes no number: use it to show the document before committing. Emission
  is the point of no return.
- **`estado = pdf_pendiente` is a `200`: VeriBai has accepted the invoice**, and only the PDF is
  missing. Call `POST /v1/documentos/{idFactura}/reanudar`. Never emit again. The tax
  authority's verdict arrives separately, as with any other submission.
- **`502 EMISION_INCIERTA`: outcome unknown, the body carries `idFactura`.** The only correct
  retry is `reanudar` with that id. Re-sending `emitir` with the byte-identical body is also
  safe (same invoice, `yaExistente: true`, no second number), but a body that changed in any
  way is a **new invoice**.
- **Numbering is automatic.** `numero` absent means the next number of the serie; the serie
  also counts invoices filed through `crear`, so do not mix your own counter with it. A refused
  emission consumes no number.
- **The PDF comes back as base64 in the JSON**, is stored, and can be downloaded again with
  `GET /v1/documentos/{idFactura}`. In Sandbox it is marked as having no fiscal validity.
- **`409 EMISOR_ADDRESS_MISSING` is a state problem, not a body problem.** The issuer's client
  row has no complete fiscal address, so the PDF cannot be rendered; nothing was persisted
  (the body carries `nifEmisor`). Retrying the same body is pointless: fix the row with
  `PATCH /v1/clientes/{nif}` (`direccion`, see `api/clientes.md`) and retry. Surface it to
  whoever manages the issuer, not to the person invoicing.
- **Series and recipients are managed in the dashboard, not by API.** The integrator keeps
  recipients in its own system and sends them inline in `destinatario`.
- Everything above about verdicts still applies: the emission is accepted, and the tax
  authority's answer arrives later by webhook or status query.

**Environments: develop in Sandbox.** Base URL `https://sandbox.veribai.com`; the management API
(issuers, webhooks, representation) is at `https://manage-api.veribai.com` with the same key.
Keys are per environment; the API's environment identifier is `test`. In Python, pass
`environment=` explicitly. Check the key at startup with `GET /v1/cuenta`.

### 3. Prepare the move to production, without making it

Finish with the checklist in [references/checklist.md](references/checklist.md): go through it
with the user point by point and tell them what is still open. Also mention what is not code:
in LIVE every issuer needs a **signed representation** (`403 REPRESENTATION_PENDING` if
missing; see `api/representacion.md`). An autónomo without a digital certificate can sign with
DNI and selfie: `POST /v1/clientes/{nif}/representacion/firmar-identidad` returns a link the
person opens on their phone, while companies sign with their representative's certificate
(`400 IDENTITY_SIGNING_ONLY_AUTONOMOS`). Never call it yourself (with a Sandbox key it answers
`409 PRODUCTION_REQUIRED`), and have the software treat the returned `url` as a secret sent
only to the holder: whoever has it can sign as the client.

## Route 2: review an existing integration

If the code already exists, do not rewrite it: **review it against
[references/checklist.md](references/checklist.md)**.

1. **Find the integration.** Search for the hosts (`sandbox.veribai.com`, `api.veribai.com`,
   `manage-api.veribai.com`), the `veribai` package, the webhook handler and where the key and
   environment are configured. Note which paths are in use: VeriFactu, TicketBAI (and which
   provinces), `/v1/documentos`, webhooks or polling.
2. **Read, do not run.** Review by reading code and configuration. Run nothing against the
   API, not even Sandbox, to check a point.
3. **Go through the checklist in order**, section A first: what can misfile or lose an invoice
   (retries, identity, `float` amounts, rejections nobody handles, a long `en_cola` treated as
   a failure, `subsanar` on a registered invoice), then webhooks, keys and environments, what
   the end customer sees, and readiness for LIVE. Cosmetics last. When a point depends on a
   fact (a code, a field), check it on the linked page, not from memory.
4. **Report before changing anything.** For each point: **holds / does not hold / not
   applicable**, where (file and line), and the concrete change you propose. Order the
   findings by severity. Change code only when the user asks, and then follow the rules of
   Route 1.
