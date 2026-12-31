# VeriBai integration checklist

Go through it in order. Each point says what to check and why it matters. The concrete facts
are in the linked docs; if anything here contradicts them, the docs win.

## A. Can misfile an invoice, or lose it

1. **`200` is not treated as filed.** There is a second state (registered / rejected), received
   by webhook or by querying the status, and the system stores it.
2. **Rejections reach a person.** A `factura.rechazada` (or a rejected status) creates an alert
   or a visible task, not just a log line. Nothing automatically resends the same data after a
   rejection. On VeriFactu, so does a `factura.aceptada_con_errores` (or that status): the
   record is filed, but it needs a subsanación (https://veribai.com/docs/rectificar-anular.md).
   A `factura.rechazada` with `datos.tipoRegistro: "anulacion"` is a rejected cancellation: the
   invoice stays registered in the system, and the alert says the cancellation failed.
3. **The request is persisted before it is sent.** After a network failure or a restart, the
   same request is resent (same serie, number and date, same amounts), not a recomputed one.
4. **`409 INVOICE_IDENTITY_CONFLICT` is not retried**, and is handled as a numbering error.
5. **Retries follow the error table** (https://veribai.com/docs/api/errores.md): branch on
   `code`; `4xx` is not retried without a fix; `500`s marked non-retryable (e.g.
   `XML_PERSIST_ERROR` on TicketBAI `crear`, but not on `anular`) are not retried.
   `SUBMISSION_IN_PROGRESS` means wait, never resubmit: retry the read after a few seconds
   (`404`), or wait for the verdict before correcting (`409` on TicketBAI `subsanar`).
6. **Numbering is sequential with no gaps, per serie**, and numbers are never reused. If another
   system came before, a new serie is used.
7. **No amount goes through `float`.** Decimal type end to end; sent as a string; no silent
   rounding.
8. **The issue date is computed in `Europe/Madrid`**, formatted `DD-MM-YYYY`.
9. **Each issuer uses the system that applies to it** (VeriFactu, or TicketBAI and province),
   and is registered as a client of the account (otherwise `403 FORBIDDEN`). A Bizkaia issuer
   that is an autónomo, or whose NIF starts with `E` or `J`, has `epigrafeIAE` on its client
   record (https://veribai.com/docs/api/clientes.md).
10. **If VeriBai emits the invoice (`/v1/documentos/emitir`): `pdf_pendiente` and
    `502 EMISION_INCIERTA` are handled with `reanudar`**, never with a second `emitir`; the
    body is the commercial document (lines and percentages), with no pre-computed VAT or
    record fields (https://veribai.com/docs/api/documentos.md).
11. **A long `en_cola` is not treated as a failure.** During a foral treasury outage the
    TicketBAI record stays `en_cola` with `reintentosHacienda`; nothing times it out into a
    rejection or resubmits it (https://veribai.com/docs/api/facturas.md).
12. **TicketBAI `subsanar` is used only on a rejected invoice**
    (https://veribai.com/docs/api/ticketbai.md). `409 ALREADY_REGISTERED_USE_RECTIFICATIVA`
    leads to a corrective invoice or a cancellation, never a retry;
    `409 RESEND_UNMODIFIED_REQUIRED` and `409 ZUZENDU_SOURCE_UNAVAILABLE` (Gipuzkoa) go to a
    person and to VeriBai support. After a correction the `idTbai` and QR are taken from the
    response: new in Araba and Bizkaia, the original ones in Gipuzkoa (`viaZuzendu: true`).

## B. Webhooks

13. **The signature is verified over the raw body**, before parsing, with a constant-time
    comparison. An invalid signature is rejected without processing.
14. **Deliveries are deduplicated on `idEntrega`.** Receiving the same delivery twice does not
    repeat the work.
15. **The handler branches on `evento` first and ignores unknown events** with a `2xx`. A
    webhook with no `eventos` filter also receives `representacion.firmada`, `.en_revision`
    and `.rechazada`, whose `datos` has no invoice fields; on those it reads the document's
    state from `datos.estadoRepresentacion`, not from the event name
    (https://veribai.com/docs/api/webhooks.md).
16. **The endpoint responds `2xx` within 10 seconds** and processes in the background.
17. **Missed verdicts are recovered by code, not only by webhook.** An event is lost after 3
    attempts (about 2 minutes), and so are those that happen while the webhook is suspended or
    inactive; an accepted subsanación of an already registered invoice sends none. The system
    reads `GET /v1/registros?veredictoDesde=` for each issuer, deduplicates on `idFactura` +
    `idRegistro` + `estado`, does not rely on the order of arrival, and alerts someone if the
    webhook is suspended.

## C. Keys and environments

18. **No key in the code or the repository.** Environment variables or a secrets manager.
19. **The environment is chosen explicitly** in configuration, and startup checks the key with
    `GET /v1/cuenta` (and logs which environment it is in).
20. **There is a rotation procedure**: every service sharing the key is updated within the
    overlap window, and a compromised key is rotated **and** revoked
    (https://veribai.com/docs/autenticacion.md).
21. **If the software holds several customers' keys: one key per customer**, never shared,
    verified with `GET /v1/cuenta` and labelled by its response, and replaceable by the
    customer from the software without a deploy.

## D. What the end customer sees

22. **The QR reaches the end customer**: either printed by your software from
    `consultar` (https://veribai.com/docs/consultar.md), or inside the PDF returned by
    `/v1/documentos/emitir` (https://veribai.com/docs/api/documentos.md).
23. **Validation errors are shown to whoever invoices**, with the sentences of `errors[]` as they
    come, so they can fix them. The code branches on `code` and does not parse those sentences.
24. **No fiscal rules are copied into the code** that could block invoices the API would
    accept. Format validation only.

## E. Before LIVE (the person decides and does it)

25. **The integration has been through Sandbox**: submissions, the rejection cases,
    cancellation or corrective invoices if used, and webhook reception.
26. **Every issuer has a signed representation**
    (https://veribai.com/docs/api/representacion.md); without it, LIVE returns
    `403 REPRESENTATION_PENDING`. An autónomo without a certificate can sign with DNI and
    selfie (same page).
27. **The production serie starts clean**: the LIVE chain begins with the first real invoice
    (https://veribai.com/docs/entornos.md).
