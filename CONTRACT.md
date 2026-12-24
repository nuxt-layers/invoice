# Invoice public contract

| Item | Value |
|---|---|
| Status | Target contract |
| Artefact | `invoice`, framework-independent domain capability with optional native presentation |
| Package | `@nuxt-layers/invoice` |
| Contract | `Invoice`, `1.0.0-target`, including the Subscription consumption facet (version 1) |
| Implementation / release / verification | None established; repository contains documentation only |
| Authority | Approved [Invoice conceptual design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/invoice/capability-record.md); this contract specifies the intended implementation and consumer interface |

Invoice owns the creation, issue, receipt, correction and preservation of legally attributable sales and purchase invoice documents and their document-level settlement status, with or without an order. It works without an external invoice provider, or with one explicitly selected connected authority.

Invoice does not price or assess charges, hold orders or subscriptions, keep party records, post to a ledger, move money, decide legal rules or approvals, or render, store or transport bytes itself. Consumers do not build invoice numbers, calculate or overwrite canonical totals, implement duplicate checks, read private stores, or treat a charge, order, PDF, payment or journal as an issued invoice. A payment or credit note never initiates a refund. Invoice issues no review rights and attests no fulfilment.

## Install

Declare the dependency in the consumer's package manifest and resolve an accepted revision in its lockfile:

```json
{ "dependencies": { "@nuxt-layers/invoice": "github:nuxt-layers/invoice#master" } }
```

| Entry point | Exports |
|---|---|
| `@nuxt-layers/invoice/core` | `composeInvoice`, service and lifecycle types; no Nuxt requirement |
| `@nuxt-layers/invoice/contracts` | Serialisable value types, error definitions, permission, event, report and search declarations |
| `@nuxt-layers/invoice` | Optional Nuxt layer |
| `@nuxt-layers/invoice/capability` | Capability declaration |
| `@nuxt-layers/invoice/presentation` | Optional screens, embeddable components, help and message resources |

No private imports and no framework inheritance requirement. Headless composition, using only what the host already owns:

```ts
import { composeInvoice } from '@nuxt-layers/invoice/core'
const invoice = await composeInvoice({
  installationId, database, resolveCaller, decide, clock, providers, settings,
  presentation: false,
})
// invoice.service   — the typed operations below
// invoice.tasks     — scheduled work for the host's one scheduler
// invoice.relay     — committed events from Invoice's outbox
// invoice.shutdown  — stop new work and drain
```

Composition validates schema compatibility, scoped resources, settings, authority and series consistency, required providers, rule and format profiles, evidence and worker registrations. A scope that fails any of these is not ready; nothing is substituted. The complete capability-specific integration fits in 50 lines.

## Settings

Precedence: binding legal, security and procedure constraints; installation limits; authorised tenant or legal-entity settings; then permitted user presentation preferences. Nothing is inherited between legal issuers unless explicitly qualified. Activation is versioned and prospective; historic snapshots keep their settings. Connection references only, never secret material. A missing or conflicting mandatory setting disables the affected operations.

| Setting | Type / default | Scope and constraints | Authority and activation |
|---|---|---|---|
| `invoice.enabled` | Boolean / `false` until ready | Installation and entity | Administrator; readiness before enable |
| `invoice.presentation` | Boolean / `false` | Installation | Host; optional UI |
| `invoice.authority` | `AuthorityScope` / required | Entity, direction, type, regime, effective epoch | Critical independent approval and reconciled activation |
| `invoice.ruleProfile` | Versioned qualified profile / required | Jurisdiction, transaction, type | Finance or legal authority; validation before use |
| `invoice.series` | Versioned `NumberSeries` / required for native sales | Legal numbering domain | Approved finance administrator; no retroactive renumbering |
| `invoice.terms` | Due-date rules, currency, allowed types / required effective profile defaults | Entity and supply regime | Finance administrator; source terms override permitted defaults only |
| `invoice.approval` | Bound procedure requirements / required qualified result | Scope, action, risk | Designated policy or procedure authority; no bypass |
| `invoice.template` | Versioned template, locale, allowed formats / standard profile | Entity and type | Authorised administrator; immutable rendition metadata |
| `invoice.delivery` | Channels, recipient rules, reminder cadence / disabled until configured | Entity and type | Administrator; opt-in as lawful; recipient rechecked |
| `invoice.provider` | Connection reference, supported profiles, authority mapping / absent for native | Connected scope | Integrations and finance; no secret values |
| `invoice.retention` | Qualified record-class periods and holds / required profile | Entity and regime | Qualified Legal Compliance and Privacy instructions |
| `invoice.workLimits` | Integers and durations / limits under "You will hit this" | Installation ceilings, tenant quotas | Operator; cannot weaken correctness |
| `invoice.freshness` | Duration / 5 minutes for live settlement coverage | Entity; a profile may require stricter | Finance administrator; stale results are labelled |
| `invoice.locale` | BCP 47 language, time zone, display currency format / `en-GB` with an explicit legal zone | Presentation preference and entity | User or administrator; never changes canonical amounts or legal dates |

## Host passes

| Option | Shape | Notes |
|---|---|---|
| `installationId` | `string` | Trusted installation identity |
| `database` | `pg`-compatible pool | Invoice opens its own connections and owns the `invoice` schema and migrations. Separate migration, runtime and diagnostic grants. No in-memory substitute |
| `resolveCaller` | `(event) → { tenantId, subjectId \| null, assurance }` | Established server-side only; extended by the source with active group, delegation and standing |
| `decide` | `(caller, action, resource) → { allowed, reason }` | `action` is a permission below. Fails closed |
| `clock` | Clock's `current-time`, `temporal-arithmetic`, `time-zone-interpretation` | Required. Invoice does not fall back to the system clock: unqualified time or zone holds date-dependent effects |
| `providers` | Public services of the dependencies below | Bound through provider-owned public contracts; the host writes no adapters, stores or relays |
| `settings` | Effective settings above | From Configuration |
| `presentation` | `false` or `{ paths?, messages? }` | Route remapping and wording overrides |

Events leave through `relay` from Invoice's own outbox. Scheduled work is exposed as `tasks: { name, every, run }[]`. Bytes go through Storage's `StorageService`, supplied as `storageFor('invoice')`.

### Dependencies

| Dependency | Public interfaces | Applicability | When unavailable or failing |
|---|---|---|---|
| Identity, Authentication, Authorisation | `standing-query`; `authentication-assertion`, `reauthentication`; `access-decision` | Required, protected operations | Deny |
| Party | `party-reference`, `representation-evidence` | Required, attributable issue and intake | Hold missing or disputed identity or representation |
| Clock | As above | Required | Hold affected effects |
| Configuration | `setting-declaration`, `effective-settings` | Required | Hold affected scope |
| Error Normalisation | `normalise-error` | Required | Safe generic result |
| UUID Generator | `generate-uuid` | Required | Refuse new allocation |
| Cryptographic | `content-digests` | Required | Refuse effects needing integrity |
| Legal Compliance, Privacy | `qualified-constraint`, `hold-instruction`; `disclosure-constraint`, `retention-coordination` | Required in applicable scope | Fail closed |
| Audit | `evidence-intake` | Required, accountable modes | Capture mandatory evidence durably or refuse or hold |
| Logging | `diagnostic-intake` | Required operational binding | Degraded diagnostics; confirmed results stand |
| Database resource | Owner-scoped durable transactional persistence | Required, all modes | Refuse writes; never accept commands into memory alone |
| Storage, Content Security | `staged-transfer`, `byte-integrity`, `file-delivery`; `assessment-request`, `eligibility` | Original-byte intake and rendition | Quarantine or hold; structured queries remain |
| Export, Template Engine | `render-document`; `expand-template`, `validate-template` | Printable or rendered documents | No derivative; hold where rendering is legally required |
| Integrations | `provider-operation`, `callback-intake`, `synchronisation` | Connected authority or structured network exchange | Unknown or held; no native fallback |
| Workflow | `procedure-requirement-evidence`, `approval-outcome` | When a binding procedure applies | Hold; no bypass |
| Policy authority | Qualified policy decision and binding procedure evidence through the authority and procedure interfaces | Where governing policy applies | Hold; Invoice has no policy engine and no separate policy API |
| Notifications | `notice-intake`, `delivery-status` | Selected dispatch channel | No delivery claim; delivery unknown |
| Message Queue | `message-handoff` | Distributed relay | Outbox retained; direct authorised relay |
| Scheduler | `schedule-registration`, `occurrence-dispatch` | Unattended execution | Manual work remains, subject to deadlines |
| UI, Theme Manager, Help | `component-library`, `effective-theme`, `help-context-resolution` | Enabled presentation | No unstyled workspace; headless unaffected |
| Caching | `cache-read`, `cache-write`, `cache-invalidation` | Optional | Bypass |
| Observability | `signal-intake` | Optional | Redacted local health remains |
| Localisation | Translation handoff | Optional | Native `en-GB` and original content remain |
| Reporting, Search | Invoice's source contributions | Optional | Invoice's own authorised reads remain |
| Publisher, Content Editor | Generic mechanics and editing | Optional | Native draft editing remains; no second issuer |

Billing, Order, Subscription, Pricing, Booking, Logistics, Inventory, Warehouse, Accounting, Payment Gateway and other sources are not runtime dependencies. They supply verified facts through `receiveSourceEvidence` or their own published snapshots. Native issue needs no charge, order, ledger or payment integration.

Required interfaces of mode-specific providers disable only that mode. Where legal issue requires rendering or transmission, those providers must be ready before issue.

### UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for all modes. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

### Infrastructure and storage

The database requirement is provider-neutral. The development catalogue supplies a scoped PostgreSQL 18 owner resource; production profile is the host's authority. Protected bytes go through Storage, never direct object-store credentials.

| Store | Contents | Classification and retention |
|---|---|---|
| `invoice` database schema | Authority scopes, rule profiles, number series, documents, revisions and snapshots, party snapshots, lines and totals, source coverage, artifact references, operations, deliveries, verifications and approvals, disputes, correction links, settlement evidence, work items, outbox, inbox receipts, retention dispositions | Confidential financial and personal data; qualified `invoice.retention` periods and holds |
| Storage (by reference) | Original and derivative bytes | Confidential; Invoice keeps record, digest and retention reference |
| Optional cache | Profile metadata, immutable rendition metadata, query projections | Expires within 60 seconds for mutable views |

Invoice sets no cookies or browser storage of its own.

## Client and server functions

The typed service and the HTTP API (under `/api/invoice/v1`) apply identical validation, permission, procedure and domain decisions, including calls through API Gateway. There is no public provider-callback command route and no anonymous invoice lookup.

### Common types

```ts
export type Instant = string   // UTC, millisecond precision
export type LocalDate = string // legal calendar date, ISO 8601
export type Decimal = string   // exact decimal; never binary floating point
export type Money = { amount: Decimal; currency: string } // ISO 4217
export type Id = string        // opaque, owner-issued
export type Revision = string  // opaque
export type Scope = { installationId: Id; authorityDomain: 'installation' | 'application' } & (
  | { scopeKind: 'installation-system'; tenantId?: never; ownerGroupId?: never }
  | { scopeKind: 'tenant'; tenantId: Id; ownerGroupId?: never }
  | { scopeKind: 'group' | 'personal-tenant'; tenantId: Id; ownerGroupId: Id }
  | { scopeKind: 'personal-installation'; tenantId?: never; ownerGroupId: Id })
export type Ref = { owner: string; type: string; id: Id; scope: Scope; revision?: Revision }
export type Context = { // established by the server, never accepted from a client
  scope: Scope; legalEntity: Ref; actor: Ref; authority: Ref; purpose: string;
  correlationId: string; deadline: Instant }
export type CommandContext = Context & { idempotencyKey: string; expectedRevision?: Revision }
export type Direction = 'sales' | 'purchase'
export type DocumentType = 'commercial-invoice' | 'tax-invoice' | 'credit-note' | 'debit-note'
  | 'supplementary-invoice' | 'corrective-invoice'
export type OutboundState = 'draft' | 'validated' | 'held' | 'approval-pending' | 'approved'
  | 'rejected' | 'cancelled' | 'issue-pending' | 'issue-unknown' | 'issued' | 'voided'
export type InboundState = 'received' | 'quarantined' | 'duplicate-suspected' | 'verified'
  | 'held' | 'rejected' | 'accepted'
export type Certainty = 'confirmed' | 'no-effect' | 'pending' | 'unknown'
export type InvoiceError = {
  code: `invoice.${string}`; category: string; messageKey: string; correlationId: string;
  certainty: Certainty; retry: 'no' | 'conditional' | 'unknown' | 'yes';
  severity: 'info' | 'warning' | 'error' | 'critical'; fields?: string[] }
export type OperationResult<T = Ref> = {
  operationId: Id; subject?: Ref; revision?: Revision; state: string; certainty: Certainty;
  value?: T; error?: InvoiceError; nextAction?: string }
export type View<T> = { value: T; revision: Revision; asOf: Instant;
  completeness: 'complete' | 'partial' | 'stale' | 'unknown'; restrictions: string[] }
export type QueryResult<T> = { ok: true; view: View<T> } | { ok: false; error: InvoiceError }
export type Page<T> = { items: T[]; nextCursor?: string }
export type PageInput = { cursor?: string; limit?: number } // default 50, maximum 200
export type ProcedureEvidence = { procedure: Ref; decision: Ref }
```

### Model types

```ts
export type AuthorityScope = { legalEntity: Ref; jurisdiction: string; regime: string;
  direction: Direction; types: DocumentType[]; effectiveFrom: Instant; effectiveTo?: Instant;
  mode: 'native' | 'connected'; epoch: number; providerRef?: Ref; profileRef: Ref; status: string }
export type NumberSeries = { authority: Ref; legalDomain: string; format: string;
  nextOrdinal?: number; effectiveFrom: Instant; effectiveTo?: Instant; history: Ref[] }
export type PartySnapshot = { partyRef: Ref; legalName: string;
  identifiers: { scheme: string; value: string }[];
  addresses: { kind: string; lines: string[]; country: string }[]; // ISO 3166
  contact?: { purpose: string; value: string }[]; representationEvidence: Ref }
export type AllowanceCharge = { reason: string; amount: Money; taxCategory?: string }
export type Line = { lineId: Id; description: string; quantity: Decimal; unit: string; // UN/ECE
  unitPrice: Money; baseQuantity: Decimal; adjustments: AllowanceCharge[]; net: Money;
  tax: { category: string; rate?: Decimal; reason?: string; amount: Money };
  source?: { ref: Ref; quantity?: Decimal; value?: Money }; correctionLineRef?: Ref }
export type Totals = { lineNet: Money; allowances: Money; charges: Money; taxExclusive: Money;
  taxBreakdown: { category: string; rate?: Decimal; basis: Money; tax: Money }[];
  taxTotal: Money; gross: Money; rounding: Money; prepaid: Money; payable: Money;
  fx?: { currency: string; rate: Decimal; authority: string; effectiveDate: LocalDate;
    rounding: string; result: Money } }
export type DocumentContent = { supplier: PartySnapshot; buyer: PartySnapshot; payee?: PartySnapshot;
  taxRepresentative?: PartySnapshot; issueDate?: LocalDate; supplyDate?: LocalDate;
  dueDate?: LocalDate; paymentTerms: string; currency: string; lines: Line[]; totals: Totals;
  references: Ref[]; legalText: string[]; profile: Ref; locale: string; evidenceDigest: string }
export type InvoiceDocument = { ref: Ref; direction: Direction; type: DocumentType;
  state: OutboundState | InboundState; authorityEpoch: number; series?: Ref; fiscalNumber?: string;
  issuedAt?: Instant; receivedAt?: Instant; originalRef?: Ref; // required for corrections
  content: DocumentContent; corrections: Ref[] }
export type SettlementView = { document: Ref; payable: Money; applied: Money | null;
  remaining?: Money; excess?: Money; // absent when unknown
  status: 'unpaid' | 'partly-paid' | 'settled' | 'no-amount-due' | 'unknown' | 'reconciliation-required';
  disputed?: Money; dueDate?: LocalDate; overdue?: boolean; sources: Ref[]; asOf: Instant;
  completeness: 'complete' | 'partial' | 'stale' | 'unknown' }
export type Dispute = { ref: Ref; document: Ref; claimant: Ref; lines: Ref[]; amount?: Money;
  reason: string; evidence: Ref[]; assignee?: Ref;
  state: 'open' | 'review' | 'resolved' | 'withdrawn' | 'reopened'; resolution?: string }
export type Delivery = { ref: Ref; document: Ref; snapshotRevision: Revision; recipient: Ref;
  channel: string; status: 'queued' | 'sent' | 'failed' | 'unknown' | 'acknowledged';
  attemptedAt: Instant; receipt?: Ref; acknowledgement?: Ref }
export type Work = { ref: Ref;
  state: 'queued' | 'running' | 'waiting' | 'unknown' | 'completed' | 'failed' | 'cancelled';
  progress: { done: number; total: number }; items: OperationResult[]; expiresAt?: Instant }
export type EvidenceEnvelope = { source: Ref; eventId: Id; revision: Revision;
  type: 'charge' | 'commitment' | 'allocation' | 'reversal' | 'provider' | 'receipt';
  effectiveAt: Instant; subject?: Ref; amount?: Money; allocationId?: Id; reversalOf?: Ref;
  facts: Record<string, unknown> } // validated against the source's published shape
export type DocumentQuery = PageInput & { direction?: Direction; type?: DocumentType;
  state?: string; legalEntity?: Ref; party?: Ref; number?: string; source?: Ref;
  issued?: [LocalDate, LocalDate]; received?: [LocalDate, LocalDate]; due?: [LocalDate, LocalDate];
  currency?: string; deliveryStatus?: string; disputeStatus?: string; settlementStatus?: string;
  text?: string; sort?: 'date' | 'number' | 'dueDate' | 'amount' } // amount sorts within currency
```

### Service

Every command returns `OperationResult`; every read returns `QueryResult`. `C` is `CommandContext`, `Q` is `Context`. Reads of a list return a `Page` inside the view.

```ts
type Cmd<I, T = Ref> = (ctx: CommandContext, input: I) => Promise<OperationResult<T>>
type Read<I, T> = (ctx: Context, input: I) => Promise<QueryResult<T>>
type ById = { id: Id }
type Reasoned = { id: Id; reason: string }
export interface InvoiceService {
  // drafting and approval
  createDraft: Cmd<{ type: DocumentType; direction: Direction; sourceIntent?: Ref; content: Partial<DocumentContent> }>
  reviseDraft: Cmd<{ id: Id; changes: Partial<DocumentContent> }>
  previewDraft: Cmd<{ id: Id; locale: string; format: string }, { findings: Finding[]; totals: Totals; preview?: Ref }>
  validateDraft: Cmd<{ id: Id; profile?: Ref }, { findings: Finding[] }>
  submitDraft: Cmd<{ id: Id; evidence: Ref[] }>
  decideApproval: Cmd<{ id: Id; decision: 'approve' | 'reject'; reason: string; procedure?: ProcedureEvidence }>
  cancelDraft: Cmd<Reasoned>
  // issue and batches (at most 100 items)
  issueDocument: Cmd<{ id: Id; authorityEpoch: number }, InvoiceDocument>
  issueBatch: Cmd<{ items: { id: Id; revision: Revision; authorityEpoch: number; idempotencyKey: string }[] }>
  requestDeliveryBatch: Cmd<{ items: { id: Id; snapshotRevision: Revision; recipient: Ref; channel: string; idempotencyKey: string }[] }>
  // supplier documents
  receiveSupplierDocument: Cmd<{ original: Ref; supplier: PartySnapshot; receiver: Ref; sources: Ref[] }>
  verifySupplierDocument: Cmd<{ id: Id; extraction: Partial<DocumentContent>; matches: Ref[]; evidence: Ref[] }, { findings: Finding[] }>
  resolveDuplicate: Cmd<{ id: Id; candidates: Ref[]; outcome: 'duplicate' | 'distinct'; evidence: Ref[]; reason: string }>
  decideSupplierAcceptance: Cmd<{ id: Id; decision: 'accept' | 'hold' | 'reject'; reason: string; procedure?: ProcedureEvidence }>
  // correction and void
  createCorrection: Cmd<{ id: Id; type: 'credit-note' | 'debit-note' | 'supplementary-invoice' | 'corrective-invoice'; lines: Line[]; adjustmentEvidence: Ref[]; reason: string }>
  voidDocument: Cmd<{ id: Id; legalBasis: string; reason: string; procedure: ProcedureEvidence }>
  // documents and series
  getDocument: Read<{ id: Id; revision?: Revision }, InvoiceDocument & { timeline: Ref[] }>
  listDocuments: Read<DocumentQuery, Page<InvoiceDocument>>
  getHistory: Read<ById & PageInput, Page<Ref>>
  getSeries: Read<ById, NumberSeries>
  listSeries: Read<PageInput, Page<NumberSeries>>
  // renditions and delivery
  requestRendition: Cmd<{ id: Id; snapshotRevision: Revision; format: string; locale: string }>
  getRendition: Read<ById, { download: string; expiresAt: Instant; digest: string; format: string }>
  requestDelivery: Cmd<{ id: Id; snapshotRevision: Revision; recipient: Ref; channel: string }, Delivery>
  listDeliveries: Read<ById & PageInput, Page<Delivery>>
  recordAcknowledgement: Cmd<{ id: Id; receipt: Ref }, Delivery>
  // disputes
  openDispute: Cmd<{ id: Id; lines: Ref[]; amount?: Money; reason: string; evidence: Ref[] }, Dispute>
  updateDispute: Cmd<{ id: Id; action: 'assign' | 'request-evidence' | 'withdraw' | 'reopen'; assignee?: Ref; reason: string }, Dispute>
  resolveDispute: Cmd<{ id: Id; decision: string; reason: string; procedure?: ProcedureEvidence }, Dispute>
  getDispute: Read<ById, Dispute>
  listDisputes: Read<PageInput & { state?: Dispute['state']; document?: Ref }, Page<Dispute>>
  // evidence, settlement and reconciliation
  receiveSourceEvidence: Cmd<EvidenceEnvelope, { disposition: 'accepted' | 'held' | 'duplicate' }>
  getSettlement: Read<{ id: Id; asOf?: Instant }, SettlementView>
  getEvidence: Read<ById, { source: Ref; receipt: Ref; recordedAt: Instant; provenance: Ref[] }>
  reconcileOperation: Cmd<{ id: Id; evidence: Ref[]; reason: string }>
  retryOperation: Cmd<{ id: Id; originalIntent: Id }>
  getOperation: Read<ById, OperationResult>
  listExceptions: Read<PageInput & { kind?: 'pending' | 'unknown' | 'duplicate' | 'coverage' }, Page<OperationResult>>
  // authority and settings
  prepareAuthority: Cmd<Omit<AuthorityScope, 'epoch' | 'status'> & { series: Ref[] }>
  approveAuthority: Cmd<{ id: Id; evidence: Ref[]; procedure: ProcedureEvidence }>
  activateAuthority: Cmd<{ id: Id; cutOverManifest: Ref; coverage: Ref; procedure: ProcedureEvidence }>
  cancelAuthorityTransfer: Cmd<Reasoned>
  listAuthorities: Read<PageInput, Page<AuthorityScope>>
  getSettings: Read<{}, Record<string, unknown>>
  changeSettings: Cmd<{ changes: Record<string, unknown>; procedure?: ProcedureEvidence }>
  // portability and work
  stageImport: Cmd<{ manifest: Ref; originals: Ref[]; mappings: Ref }, Work>
  applyImport: Cmd<{ id: Id; approvedManifest: Ref; reconciliation: Ref }, Work>
  requestExport: Cmd<{ query: DocumentQuery; format: 'json' | 'csv'; snapshot?: Instant; purpose: string }, Work>
  getExport: Read<ById, { work: Work; download?: string; expiresAt?: Instant }>
  getWork: Read<ById, Work>
  cancelWork: Cmd<Reasoned, Work>
  // source contributions and operations
  getReportSource: Read<PageInput & { filters: DocumentQuery; grouping: string[]; asOf?: Instant; position?: string }, ReportFacts>
  getPolicyFacts: Read<{ id: Id; purpose: string; revision?: Revision }, Record<string, unknown>>
  applyDisposition: Cmd<{ instruction: Ref; subjects: Ref[] }, { receipt: Ref }>
  getHealth: Read<{}, Health>
  // trusted handlers, no HTTP route
  runOccurrence: Cmd<{ occurrenceId: Id; lease: Ref; work: string }>
  relayCommittedEvents: Cmd<{ cursor?: string; limit: number; consumerGrant: Ref }, { events: InvoiceEvent[]; checkpoint: string }>
}
export type Finding = { field: string; code: `invoice.${string}`; severity: 'info' | 'warning' | 'error' }
export type ReportFacts = { measures: { name: string; dimensions: Record<string, string>; count?: number; amount?: Money }[];
  cutoff: Instant; position: string; coverage: string; omitted: number; unknown: number; definitions: Ref[] }
export type Health = { ready: Record<string, boolean>; backlogAgeSeconds: number; duplicate: number;
  unknown: number; integrity: 'ok' | 'held' }
```

### HTTP mapping

| Operation | Method and path | Permission |
|---|---|---|
| `createDraft` | `POST /drafts` | `invoice.document:create` |
| `reviseDraft` | `PATCH /drafts/:id` | `invoice.document:edit` |
| `previewDraft` | `POST /drafts/:id/preview` | `invoice.document:edit` |
| `validateDraft` | `POST /drafts/:id/validate` | `invoice.document:edit` |
| `submitDraft` | `POST /drafts/:id/submit` | `invoice.document:edit` |
| `decideApproval` | `POST /documents/:id/approval` | `invoice.document:approve` |
| `cancelDraft` | `POST /drafts/:id/cancel` | `invoice.document:edit` |
| `issueDocument` | `POST /documents/:id/issue` | `invoice.document:issue` |
| `issueBatch` | `POST /issue-batches` | `invoice.document:issue` |
| `requestDeliveryBatch` | `POST /delivery-batches` | `invoice.delivery:send` |
| `receiveSupplierDocument` | `POST /received` | `invoice.receipt:submit` |
| `verifySupplierDocument` | `POST /received/:id/verify` | `invoice.receipt:verify` |
| `resolveDuplicate` | `POST /received/:id/duplicate-resolution` | `invoice.receipt:verify` |
| `decideSupplierAcceptance` | `POST /received/:id/decision` | `invoice.receipt:approve` |
| `createCorrection` | `POST /documents/:id/corrections` | `invoice.correction:create` |
| `voidDocument` | `POST /documents/:id/void` | `invoice.correction:void` |
| `getDocument` | `GET /documents/:id` | `invoice.document:read` |
| `listDocuments` | `GET /documents` | `invoice.document:read` |
| `getHistory` | `GET /documents/:id/history` | `invoice.history:read` |
| `getSeries` | `GET /series/:id` | `invoice.authority:read` |
| `listSeries` | `GET /series` | `invoice.authority:read` |
| `requestRendition` | `POST /documents/:id/renditions` | `invoice.document:read` |
| `getRendition` | `GET /renditions/:id` | `invoice.document:read` |
| `requestDelivery` | `POST /documents/:id/deliveries` | `invoice.delivery:send` |
| `listDeliveries` | `GET /documents/:id/deliveries` | `invoice.delivery:read` |
| `recordAcknowledgement` | `POST /deliveries/:id/acknowledge` | `invoice.delivery:acknowledge` |
| `openDispute` | `POST /documents/:id/disputes` | `invoice.dispute:open` |
| `updateDispute` | `POST /disputes/:id/actions` | `invoice.dispute:manage` |
| `resolveDispute` | `POST /disputes/:id/resolve` | `invoice.dispute:resolve` |
| `getDispute` | `GET /disputes/:id` | `invoice.dispute:read` |
| `listDisputes` | `GET /disputes` | `invoice.dispute:read` |
| `receiveSourceEvidence` | `POST /evidence` | `invoice.evidence:receive` |
| `getSettlement` | `GET /documents/:id/settlement` | `invoice.document:read` |
| `getEvidence` | `GET /evidence/:id` | `invoice.evidence:read` |
| `reconcileOperation` | `POST /operations/:id/reconcile` | `invoice.reconciliation:manage` |
| `retryOperation` | `POST /operations/:id/retry` | `invoice.reconciliation:manage` |
| `getOperation` | `GET /operations/:id` | `invoice.operation:read` |
| `listExceptions` | `GET /exceptions` | `invoice.reconciliation:read` |
| `prepareAuthority` | `POST /authorities` | `invoice.authority:manage` |
| `approveAuthority` | `POST /authorities/:id/approve` | `invoice.authority:approve` |
| `activateAuthority` | `POST /authorities/:id/activate` | `invoice.authority:approve` |
| `cancelAuthorityTransfer` | `POST /authorities/:id/cancel` | `invoice.authority:manage` |
| `listAuthorities` | `GET /authorities` | `invoice.authority:read` |
| `getSettings` | `GET /settings` | `invoice.settings:read` |
| `changeSettings` | `PATCH /settings` | `invoice.settings:manage` |
| `stageImport` | `POST /imports` | `invoice.import:manage` |
| `applyImport` | `POST /imports/:id/apply` | `invoice.import:approve` |
| `requestExport` | `POST /exports` | `invoice.export:create` |
| `getExport` | `GET /exports/:id` | `invoice.export:create` |
| `getWork` | `GET /work/:id` | `invoice.operation:read` |
| `cancelWork` | `POST /work/:id/cancel` | `invoice.operation:manage` |
| `getReportSource` | `GET /report-source` | `invoice.report:read` |
| `getPolicyFacts` | `GET /policy-facts/:id` | `invoice.evidence:read` |
| `applyDisposition` | `POST /dispositions` | `invoice.privacy:execute` |
| `getHealth` | `GET /health` | `invoice.operations:read` |
| `runOccurrence` | Trusted task handler only | `invoice.operations:execute` |
| `relayCommittedEvents` | Trusted relay only | `invoice.operations:execute` |

Mutations require `Idempotency-Key`; changes require `If-Match` (or the equivalent `expectedRevision`). Status codes: `200` read or completed effect; `201` committed create; `202` durable accepted pending, with a status location; `400` malformed; `401` unauthenticated; `403` or non-disclosing `404` denied; `409` conflict; `412` stale revision; `422` rule failure; `429` bound exceeded; `503` unavailable. A status code alone does not establish effect: read the result envelope.

### Behaviour

**Drafts.** A draft is built from verified finalised charges, accepted source terms or attributable manual entry. Source lines and revisions are preserved. Consolidation and split billing are allowed only within one issuer, recipient, currency, compatible regime and approved supply or period conditions. Source coverage prevents the same charge or quantity being invoiced twice; cancelling releases unused coverage. A copy is a new intent and never carries a number, approval, allocation or issuance identity. Any material edit invalidates earlier validation and approval. A preview is labelled, has no fiscal number and is evidence of nothing; a pro-forma is such a preview.

**Calculation.** Quantity, unit price and line allowances and charges give line net; document allowances and charges are attributed to tax categories; bases, rates, exemptions and tax reconcile to totals under the rule profile. Net plus tax plus permitted rounding equals gross. Applicable advances or credits reduce payable, not gross. Precision, rounding method and stage come from the profile. A sourced tax calculation is validated, never silently repriced. Currencies are never mixed in totals; a converted amount carries source currency, rate, authority, date, rounding and result. Cumulative linked credits cannot exceed the eligible source value and tax without a qualified rule and approved adjustment. Unsupported fiscal treatments are refused, never treated as standard-rated or zero-rated.

**Issue.** Native issue atomically allocates the number and commits the immutable snapshot, coverage, operation result and outbox. It is confirmed only after durable commit. A native validation rejection allocates no final number. Connected issue persists intent, epoch, payload digest and idempotency before dispatch, then verifies the remote authority, ID, number and content by read-back; a timeout is `unknown`, never rejection, and is resolved by `reconcileOperation`, not by a new issue. A collision or content mismatch quarantines the result and blocks further affected issue.

**Numbering.** Serialised per legal numbering domain, unique under concurrency, never reused after commitment. Reservations, voids, gaps, sequence changes and external identifiers are preserved and explained. Legal rules govern fiscal resets. An issuer's number is never copied into another series as a new issue.

**Inbound.** Original bytes are staged and scanned, capture time and provenance recorded, then parsed or manually transcribed with evidence. Duplicates are scoped to receiver, issuer, document type and identifier namespace, with digest matching; different suppliers may use the same number. Acceptance is for downstream payable assessment only: receipt is not acceptance, and acceptance is not posting or payment. Changed bank details require independently verified Party or payment authority and any applicable procedure.

**Correction and void.** A correction is a separate document referencing the original number, date and lines, with its basis and monetary and tax deltas, issued under the same rules. The original never changes. Void is allowed only where the regime permits, with independent approval and no unresolved conflicting effects; the number and history remain.

**Settlement.** Derived only from attributed, confirmed Accounting allocation and Payment Gateway capture, refund and reversal evidence, deduplicated by source operation and allocation reference, without double-counting credits already in payable. Initiation, pending capture, confirmed transfer, allocation, unallocated credit, refund and reversal are distinct. Instalments, partial and multi-invoice allocation, overpayment, refunds and reversals are supported. Remaining is `max(0, payable − net applied)`; excess is separate, never a negative amount due. Missing, stale or conflicting evidence cannot assert paid, unpaid or an exact balance; only explicit complete zero-allocation evidence establishes unpaid. A zero payable is no amount due, not proof of payment. No write-off or ledger balance is inferred.

**Delivery and disputes.** Renditions come from the exact snapshot with pinned template, locale and format and a verified digest. Transport success is not receipt. A dispute never changes amounts; any credit, adjustment or Accounting action is separate. Delivery, dispute, operation and settlement statuses are independent. Overdue means the qualified due date has passed with a known positive remaining amount.

**Lists and bulk work.** Cursor pagination, stable sort with ID tie-breaker, cursor bound to query, scope and an expiring snapshot; each page is re-authorised and no totals beyond authorised scope are disclosed. Command batches take at most 100 items and staged import or export jobs at most 10,000, with a qualified outcome per item. Exports are paginated or chunked, checkpointed, encrypted at rest, expiring and re-authorised at download. JSON import and export preserve canonical values, originals, correction links, authority epochs, source lineage and history in versioned manifests; CSV is a limited reporting projection, not a full import format, and is protected against formula injection. Imports keep original identifiers, numbers and timestamps; collisions are staged for reconciliation and never overwrite issued records.

**Scheduled work.** Due and overdue reminders, delivery retries, provider reconciliation, coverage checks, retention reviews and queued import, export and render jobs run through `tasks`. Missed occurrences coalesce by subject and window; reminders are not duplicated and uncertain issue is never repeated. Retries are bounded, with backoff and jitter. Cancel stops unstarted work only. Execution and disclosure are re-authorised. Invoice creates no recurring charge or subscription billing.

### Subscription consumption facet v1

Scope: document-settlement-status. Normative source: [Invoice conceptual design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/invoice/capability-record.md). This bounded, server-side projection is the independently mockable contract for Subscription consumption; it narrows, and does not replace, the service above. The owner may adapt its complete public service into this facet; Subscription must not implement owner decisions. No runtime dependency on Subscription, new public HTTP route, or new permission is introduced. The named operations map to the conceptual design's corresponding operations and permissions. The projection returns only facts appropriate to the purpose and independently verified scope; reference scopes can differ only with explicit verified sharing/representation authority.

```ts
export namespace SubscriptionInvoiceFacetV1 {
export type Instant = string
export type Decimal = string
export type Scope = {installationId:string;authorityDomain:'installation'|'application'} & (
 {scopeKind:'installation-system';tenantId?:never;ownerGroupId?:never} |
 {scopeKind:'tenant';tenantId:string;ownerGroupId?:never} |
 {scopeKind:'group'|'personal-tenant';tenantId:string;ownerGroupId:string} |
 {scopeKind:'personal-installation';tenantId?:never;ownerGroupId:string})
export interface Ref {owner:string;type:string;id:string;scope:Scope;revision?:string}
export interface Context {scope:Scope;actor:Ref;authority:Ref;purpose:string;correlationId:string;deadline:Instant}
export type Result<T> = {status:'verified';value:T;revision:string;observedAt:Instant;validUntil:Instant} | {status:'refused'|'unknown'|'unavailable';code:string}
export type CommandResult<T> = {status:'committed';value:T;receipt:Ref;revision:string} | {status:'pending'|'unknown';operation:Ref;code:string} | {status:'rejected';code:string}
export interface Settlement { document:Ref; creditor:Ref; debtor:Ref; currency:string; documentTotal:Decimal; settled:Decimal|null; remaining:Decimal|null; state:'unsettled'|'partial'|'settled'|'unknown'; evidence:readonly Ref[] }
export interface Service { getSettlement(ctx:Context,input:{document:Ref;asOf?:Instant}):Promise<Result<Settlement>> }
}
```

Times are UTC instants; decimal values are exact decimal strings with explicit currency or unit. Verify input authority, scope, reference type, current revision, permitted purpose and deadline at execution, not caller assertion. A verified result is only valid for its exact subject, authority, purpose, action, revision and validity interval; expiration, changed authority or conflicting evidence requires requalification. A verified negative is not unavailable. Use owner error codes normalised without revealing inaccessible existence; refused means no authorised effect, unavailable means no verified result, unknown means insufficient evidence. A command commitment confirms only the named owner operation, not any later external effect. Identical authorised key and canonical input return the original durable result; conflicting reuse is refused; pending/unknown must be reconciled by original identity before any new dispatch. Cancellation or timeout does not imply rollback. The owner applies its conceptual limits and permission vocabulary; no cross-tenant access, privileged browser caller or private data bypass.

Requires invoice.document:read and exact document/party scope. The derived settlement projection is not proof of receipt, charge authorisation, refund or accounting recognition; underlying independently verified financial facts remain authoritative. Unknown balances are null, not zero.

Conformance: verify authorised and denied scope, stale revision/expiry, missing/unknown facts, dependency outage, operation replay and conflicting key (where commands apply), minimised output, and independent mock behaviour.

The facet's `settled` and `remaining` are `null` where the full `SettlementView` value is unknown.

### Errors

Each error carries `messageKey` `invoice.errors.<code-suffix>`, a safe message, correlation and explicit effect certainty. For Error Normalisation: known no-effect maps to `not_committed` (or `rejected` when only refusal is known), confirmed to `committed`, explicitly uncertain to `uncertain`, no knowledge to `unknown`. Retry is never `yes` unless the source proves safe repetition. Validation errors may name approved fields, never values, secrets, provider data, protected identifiers or document content.

| Code | Meaning / category | Outcome and retry |
|---|---|---|
| `invoice.invalid-input` | Malformed value / invalid | No effect; correct fields |
| `invoice.scope-invalid` | Missing or ambiguous legal scope / invalid | No effect; correct scope |
| `invoice.unauthenticated` | Identity proof absent or invalid / unauthenticated | No effect; authenticate |
| `invoice.access-denied` | Assurance or access missing / forbidden | No effect; re-authenticate or request authority; existence not disclosed |
| `invoice.not-found` | Inaccessible or missing / not_found | No effect |
| `invoice.revision-conflict` | Stale revision / conflict | No effect; reload |
| `invoice.idempotency-conflict` | Reused intent with different payload / conflict | No effect; reconcile original |
| `invoice.transition-invalid` | Impermissible state or action / conflict | No effect; inspect current state |
| `invoice.source-invalid` | Missing, stale or disputed source or party / invalid | Held; obtain qualified evidence |
| `invoice.coverage-conflict` | Source already consumed or reserved / conflict | Held; reconcile |
| `invoice.profile-invalid` | Absent, unsupported or contradictory fiscal profile / invalid | Held; qualify rules |
| `invoice.total-mismatch` | Arithmetic, currency, tax or rounding inconsistency / invalid | No issue; correct source |
| `invoice.procedure-required` | Binding procedure unsatisfied / forbidden | Held; complete procedure |
| `invoice.series-conflict` | Numbering conflict or exhaustion / conflict | No new issue; reconcile |
| `invoice.duplicate-suspected` | Suspected incoming duplicate / conflict | Quarantined; review |
| `invoice.content-unsafe` | Unsafe or unverified attachment or format / invalid | Quarantined; not released |
| `invoice.correction-invalid` | Prohibited void or credit, or cumulative limit / invalid | No effect; correct request |
| `invoice.provider-unsupported` | Required provider operation not qualified / unavailable | Held; select approved support |
| `invoice.provider-rejected` | Verified definitive remote rejection / unavailable | No remote issue; correct or retry the same intent as permitted |
| `invoice.outcome-unknown` | Remote or commit effect uncertain / unavailable | Unknown; query or reconcile only |
| `invoice.reconciliation-required` | Mismatched external or settlement evidence / conflict | Affected claims held; reconcile |
| `invoice.delivery-unavailable` | Transport or recipient eligibility absent / unavailable | Queued or held; safe retry |
| `invoice.retention-hold` | Disposition prohibited / conflict | Preserved; authorised review |
| `invoice.limit-exceeded` | Quota, size or work bound / throttled | No effect or qualified partial job; retry after bound |
| `invoice.dependency-unavailable` | Required service, store or clock unavailable / unavailable | No effect unless uncertain; recover |
| `invoice.integrity-failure` | Digest, recovery or evidence failure / internal | Held; investigate; no unsafe retry |
| `invoice.unexpected` | Unknown error / internal | Qualify effect; reconcile if uncertain |

### Events

```ts
export type InvoiceEvent = { eventId: Id; type: `invoice.${string}`; version: 1;
  subject: Ref; position: string; scope: Scope; legalEntity: Ref; recordedAt: Instant;
  effectiveAt: Instant; correlationId: string; causationId?: Id; status: string;
  certainty: Certainty; references: Ref[]; classification: string }
```

Types: `invoice.draft-changed`, `invoice.validation-changed`, `invoice.approval-decided`, `invoice.issue-requested`, `invoice.issue-confirmed`, `invoice.issue-rejected`, `invoice.issue-unknown`, `invoice.received`, `invoice.receipt-verified`, `invoice.receipt-decided`, `invoice.correction-issued`, `invoice.voided`, `invoice.delivery-changed`, `invoice.dispute-changed`, `invoice.settlement-changed`, `invoice.authority-changed`, `invoice.reconciliation-required`, `invoice.reconciled`, `invoice.disposition-recorded`, `invoice.import-completed`.

Each states a committed transition or confirmed change. Delivery is at least once from a transactional outbox, ordered by subject revision, with cursor and replay; consumers deduplicate, acknowledge durable intake, and query the source on gaps. Events carry no amounts, documents, contact or bank data; amounts are available only through authorised financial source interfaces. Receiving an event grants nothing.

### Audit, logging, reporting and search

**Audit** (`invoice.audit.<action>`): draft creation, change and cancel; validation, approval and rejection; issue attempt and outcome; numbering reservation, void and gap resolution; intake, verification and duplicate decision; correction; void; delivery and acknowledgement; dispute decisions; settlement evidence and reconciliation; authority prepare, approve and activate; settings changes; denied sensitive actions; protected document and evidence access; disclosure, export and import; hold, restriction and disposition; recovery. Records carry actor, service and initiator, scope, action, subject revision, time, assurance, decision and procedure references, outcome, certainty and correlation. An Audit transport delay never turns a committed outcome into a failure.

**Logging** (`invoice.diagnostic.<condition>`): `validation-failure`, `numbering-contention`, `duplicate-detected`, `provider-timeout`, `provider-mismatch`, `retry-scheduled`, `delivery-failure`, `outbox-backlog`, `audit-gap`, `integrity-failure`, `dependency-unavailable`, `work-limit`, `recovery-started`, `recovery-completed`, `configuration-rejected`, `readiness-changed`. No financial, party, tax or payment data. Metrics carry no tenant PII or unbounded labels.

**Reporting source** (`getReportSource`): counts by type, state and authority; issued and received net, tax and gross by currency and tax category; credit and debit totals and correction lineage; ageing (not due, 1–30, 31–60, 61–90, 91+ days); allocated, remaining, excess and disputed; unknown and stale counts; delivery and verification latency; sequence gaps and reconciliation backlog. As-issued and corrected net effect are distinct; no cross-currency totals without a qualified FX basis; nothing is recognised revenue or a ledger balance.

**Search contribution:** scoped number, type, dates and permitted party or source labels, with source reference, revision, disclosure policy and change position. No attachments, bank or tax identifiers or restricted notes by default. Invoice re-authorises retrieval.

## Permissions

Each is individually assignable. High and critical actions require current authentication recency and phishing-resistant assurance under the governing identity standard, and an independent approver where a binding procedure requires one. Procedures apply equally to direct API, event, bulk, operator and emergency paths. No role or membership alone grants access; there is no parent or child inheritance without explicit scope. A risk shown as "—" is not graded by the conceptual design.

| Permission | Effect | Risk and constraints |
|---|---|---|
| `invoice.document:create` | Create drafts | — |
| `invoice.document:edit` | Revise, preview, validate, submit, cancel drafts | — |
| `invoice.document:read` | Read and render | — ; recipients see only entitled issued or received views |
| `invoice.document:approve` | Approve an exact revision | High; independent approval where required |
| `invoice.document:issue` | Issue an approved revision | High |
| `invoice.receipt:submit` | Submit supplier documents | — ; narrowly scoped |
| `invoice.receipt:verify` | Verify and review duplicates | — |
| `invoice.receipt:approve` | Accept, hold or reject | High |
| `invoice.correction:create` | Create corrective drafts | — ; issue needs `invoice.document:issue` |
| `invoice.correction:void` | Void where legally permitted | High or critical |
| `invoice.history:read` | Historical revisions and lineage | — ; narrower evidence fields separately authorised |
| `invoice.delivery:send` | Send to authorised recipients | — ; no arbitrary recipient |
| `invoice.delivery:read` | Inspect delivery status | — |
| `invoice.delivery:acknowledge` | Record verified acknowledgement | — ; bound party or service only |
| `invoice.dispute:open` | Open a claim | — ; affected party or assigned staff |
| `invoice.dispute:read` | View a case | — ; private notes restricted |
| `invoice.dispute:manage` | Review and progress | — |
| `invoice.dispute:resolve` | Decide | High |
| `invoice.evidence:receive` | Verified source intake | — ; restricted service identity, no general read |
| `invoice.evidence:read` | Evidence and policy facts | — |
| `invoice.operation:read` | Operation and work status | — |
| `invoice.operation:manage` | Cancel permitted work | — ; no privileged retry |
| `invoice.reconciliation:read` | Exceptions | High |
| `invoice.reconciliation:manage` | Reconcile and retry | High; no fabricated remote evidence |
| `invoice.authority:read` | Series and authority review | — |
| `invoice.authority:manage` | Stage and cancel | Critical |
| `invoice.authority:approve` | Approve and activate | Critical; independent approval |
| `invoice.settings:read` | Read configuration | — |
| `invoice.settings:manage` | Change configuration | High or critical for fiscal or material changes |
| `invoice.import:manage` | Stage history | — |
| `invoice.import:approve` | Apply history | Critical; provenance preserved |
| `invoice.export:create` | Export and download | High for bulk disclosure |
| `invoice.report:read` | Source measures and summaries | — ; field and aggregation restrictions |
| `invoice.privacy:execute` | Hold, restriction, disposition | Restricted Legal Compliance and Privacy authority |
| `invoice.operations:read` | Redacted health | — ; no business data |
| `invoice.operations:execute` | Trusted work and relay | Service identities only |

## Screens

Switch off with `presentation: false`; remap with `presentation.paths`. Disabled by default. Invoice owns domain layout, terminology, journeys and state; the host owns shell, brand, navigation placement, active context, colour mode and route protection. Screens use the UI component library and Theme Manager values under the Presentation Standard; without them no workspace is exposed. A permission-filtered "Invoices" navigation entry is contributed.

| Screen and path | Content and actions | Operations |
|---|---|---|
| Dashboard `/invoice` | Scope and period toolbar; drafts, approvals, incoming verification, overdue known balances, exceptions; counts and currency-separated totals with freshness; New invoice and Receive supplier invoice | `listDocuments`, `getReportSource`, `listExceptions` |
| Sales `/invoice/sales` | Search, filters, sort, page; bounded selection for bulk issue, delivery and export with per-item results | `listDocuments`, `issueBatch`, `requestDeliveryBatch`, `requestExport` |
| Detail `/invoice/documents/:id` | Snapshot, state labels, lineage, coverage, delivery, settlement, history, disputes; one eligible next action | `getDocument`, `getHistory`, `getSettlement`, `requestRendition`, `getRendition`, `requestDelivery`, `listDeliveries`, `recordAcknowledgement`, `getEvidence` |
| Draft `/invoice/drafts/:id` | Steps: scope and source, parties, lines and tax, terms, review; server-qualified totals | `createDraft`, `reviseDraft`, `validateDraft`, `previewDraft`, `submitDraft`, `cancelDraft` |
| Approval `/invoice/approvals` | Queue and bound-revision review; explicit approve or reject; separate issue | `decideApproval`, `issueDocument` |
| Purchases `/invoice/received` | Secure intake, original against extraction, duplicates, matching, accept, hold, reject | `receiveSupplierDocument`, `verifySupplierDocument`, `resolveDuplicate`, `decideSupplierAcceptance` |
| Corrections `/invoice/documents/:id/corrections` | Original, eligible lines, delta and effect preview; separate guarded void | `createCorrection`, `voidDocument` |
| Disputes `/invoice/disputes` | List and case detail; restricted internal notes | `listDisputes`, `getDispute`, `openDispute`, `updateDispute`, `resolveDispute` |
| Reconciliation `/invoice/reconciliation` | Unknown and conflicting operations, safe retry; no reissue of uncertain intent | `listExceptions`, `getOperation`, `reconcileOperation`, `retryOperation` |
| Authority `/invoice/settings/authorities` | Scope, profiles, series and gaps, staged transfer | `listAuthorities`, `listSeries`, `getSeries`, `prepareAuthority`, `approveAuthority`, `activateAuthority`, `cancelAuthorityTransfer` |
| Settings `/invoice/settings` | Effective values, sources, constraints, history | `getSettings`, `changeSettings` |
| Portability `/invoice/portability` | Import and export steps and work status | `stageImport`, `applyImport`, `requestExport`, `getExport`, `cancelWork` |
| Reports `/invoice/reports` | Scoped measures, freshness, unknown counts, accessible tables, export | `getReportSource`, `requestExport` |
| Operations `/invoice/operations` | Readiness, backlog, integrity, recovery | `getHealth`, `getOperation`, `getWork`, `cancelWork` |
| Recipient `/invoice/recipient`, `/invoice/recipient/documents/:id` | Entitled documents, download, qualified outstanding status, acknowledge and dispute; no payment initiation | `listDocuments`, `getDocument`, `getRendition`, `recordAcknowledgement`, `openDispute`, `getDispute` |
| Supplier intake `/invoice/received/intake` | Minimal submission with recipient scope fixed by authority; states receipt is not acceptance; no list or search | `receiveSupplierDocument` |

Embeddable components: document list, document reader, draft editor, receipt form, settlement summary, operation status and exception view. Each takes the host's scope, locale, theme, opaque references and initial filters, uses only the operations above, and emits navigation, selection, draft-change and status intents.

**Document view.** Header with type, number and dates; issuer and recipient blocks; references; itemised quantity, unit price, net, tax and total; tax summary; payable amount and currency; terms and legal notes. Drafts and previews are conspicuously labelled; void and correction context sits outside the unchanged original. Signed or structured originals are downloaded unaltered.

**Help** topics: `invoice.overview`, `invoice.sales`, `invoice.detail`, `invoice.draft`, `invoice.approval`, `invoice.correction`, `invoice.received`, `invoice.dispute`, `invoice.delivery`, `invoice.authority`, `invoice.reconciliation`, `invoice.settings`, `invoice.portability`, `invoice.reports`, `invoice.operations`, `invoice.integration`, `invoice.errors`.

**Message keys:** `invoice.screen.<screen>.*`, `invoice.action.<operation>.*`, `invoice.state.<state>`, `invoice.type.<type>`, `invoice.settlement.<status>`, `invoice.delivery.<status>`, `invoice.validation.<field>.*`, `invoice.errors.<code>`, `invoice.report.<measure>.*`, `invoice.help.<context>.*`. `en-GB` is native and the fallback. Issued content is never translated or regenerated on locale change; a translation is labelled with the original language and version.

## Headless surface

Headless mode exposes every operation, including help and message resources. Any screen, native or consumer-built, must:

- show only what the caller is authorised to see, and remove protected content, selections and drafts on scope change, permission loss or sign-out;
- keep pending, unknown, partial, rejected and confirmed outcomes visibly distinct, never labelling pending as success or unknown as unpaid;
- show stale data with its as-of time, and never total across currencies or invent zero;
- keep the operation ID through navigation and reload; closing a panel cancels nothing;
- prevent duplicate submission, offer retry only when eligible, and offer reconciliation for uncertainty;
- summarise subjects, scope, count, amounts by currency and consequences before irreversible or bulk actions, with step-up where required;
- preserve unsaved edits with an explicit save, discard or stay choice, and resolve stale revisions by reload and compare, not overwrite;
- meet WCAG 2.2 AA, keyboard and touch parity, zoom and reflow, RTL, reduced motion and non-colour status cues.

## You will hit this

- **Legal scope is not tenant.** A tenant, group, member or account is not necessarily a legal entity or bill-to party. Platform subscription invoices use explicitly assigned legal scopes. Each legal issuer has one approved series per numbering domain, and there is one authority per legal entity, document scope and effective epoch.
- **Cross-tenant issue and receipt** use independently scoped recipient grants or separately ingested documents. Accountless suppliers submit through an authenticated service or a short-lived single-purpose intake grant, which confers no account.
- **Missing rules hold.** Missing, expired, contradictory or unsupported mandatory rules hold the operation. Issue dates are never backdated; historical import records the original date and a distinct import time. Legal dates are not rewritten after zone or policy changes.
- **Uncertain means reconcile.** Never create a new intent while an earlier one is unknown.
- **Idempotency.** Same key and canonical digest replays the original effect or its current status under current access; a different digest conflicts.
- **Authority transfer** freezes affected issue and requires every uncertain operation and collision to be resolved first.
- **Cycles.** Do not enable together: Subscription's document-linked Invoice query with (a) accountless Attendance authentication that depends on Subscription entitlement, (b) a Content Security reporting path through Subscription entitlement, or (c) a Privacy published-notice path through Publisher or Media entitlement, where they return to Invoice. Refuse the combination; do not disable an entitlement, consent or procedure to make it fit.
- **Limits:** 1,000 lines per document; 1 MiB ordinary command; 25 MiB per original or attachment; 10 attachments per document; bounded parser depth and expansion; 200 results per page. Lower scoped quotas may apply.
- **External work:** 30 s per provider request unless a qualified protocol differs; 5 safe retries with exponential backoff, then operator review.
- **Targets:** 100 concurrent active users and 100,000 documents per entity; p95 list and detail at most 500 ms; p95 native issue at most 2 s excluding remote, rendering and approval time; 10 native issues per second across distinct scopes; RPO at most 15 minutes and RTO at most 4 hours, subject to environment evidence.
- **Recovery** restores documents, sequences, coverage, evidence, operations and outbox consistently, checks digests, revokes expired links and reconciles external effects before issue resumes. Nothing is reissued to recreate missing records.
- **Security:** XML external entities and network resolution are disabled; uploads stay quarantined until eligibility, digest and type checks pass; no arbitrary URL retrieval; no card data or credentials; signed delivery links expire and are revoked on lost eligibility.
- **Compliance:** enable a regime or exchange route only with qualified profile evidence. Supported where applicable: EN 16931, OASIS UBL 2.1, UN/CEFACT CII, Peppol BIS Billing 3.0, ISO 4217, ISO 3166, ISO 8601, UN/ECE codes, ISO 20022 references. UK VAT scopes follow VAT Notices 700, 700/21 and 700/63 (electronic records normally six years). Announced UK structured e-invoicing from April 2029 is not yet mandatory. UK GDPR and OWASP ASVS 5 level 2 (level 3 where risk requires) apply. No universal legal compliance is claimed.
- **Compatibility:** public contracts, event schemas, profile formats and portability manifests are versioned; additive changes preserve identifiers and meaning; breaking changes need explicit negotiation and an approved migration that keeps history readable.
