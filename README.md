# Product Templates for the Mifos X Web App

**Organization:** [Mifos Initiative](https://mifos.org)
**Program:** Mifos Summer of Code (MSOC) 2026
**Contributor:** Mohammed Yousuf Ansari ([@YousufFFFF](https://github.com/YousufFFFF))
**Mentors:** Ed Cable, Nayan Ambali
**Upstream repository:** [openMF/web-app](https://github.com/openMF/web-app)
**Project size:** Large — 12 weeks, 350 hours
**Coding period:** 25 May 2026 – 24 August 2026
**Project merge activity:** 2026-07-10 through 2026-08-20

Guidance during the project was also provided by Bharath Gowda.

All source links in this document are permalinked to commit
[`3a9b4c7a`](https://github.com/openMF/web-app/commit/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a),
the final commit of the project. Line numbers are accurate as of that commit.

---

## 1. Problem statement

Creating a loan product in the Mifos X Web App required an operator to work through a
single, undifferentiated form exposing the full set of Fineract loan product parameters —
interest configuration, repayment scheduling, charges, accounting rules, payment
allocation, and dozens of other fields — regardless of what kind of loan was actually
being set up. A user creating a simple personal loan faced the same form, and the same
cognitive load, as one configuring a complex agricultural or mortgage-backed product.
There was no notion of a loan "type" that could pre-select sensible defaults or hide
irrelevant fields; every field was always visible, and every decision was left to the
operator.

This made product creation slow and error-prone, particularly for non-technical staff at
microfinance institutions who understood their lending business but not the underlying
Fineract data model. It also meant institutional knowledge about how to correctly
configure a given loan type — which fields matter, which should be hidden, and what
reasonable defaults look like — had no place to live in the product; it stayed with
whoever happened to know it.

This project addresses that gap by introducing a guided, template-driven creation flow: a
set of pre-configured loan product profiles (Personal, Two Wheeler, Education,
Agriculture, Home, Auto, Gold, and others) that surface only the fields relevant to that
product type, apply sensible hidden defaults for the rest, and present a plain-language
review step before submission — while preserving the original full-field "Custom / Advanced"
flow for operators who need complete control.

The scale of the problem is measurable in the source. The single form described above is
now reachable at
`/products/loan-products/create/classic` and served by
[`CreateLoanProductClassicComponent`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/products-routing.module.ts#L184-L192).
That form exposes the full Fineract loan product parameter set, which
[`HIDDEN_DEFAULTS`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product.config.ts#L17-L85)
enumerates: roughly sixty parameters that must carry a valid value for
`POST /loanproducts` to succeed, most of which have one sensible answer for any given
kind of lending product.

Field configurations for each product type were supplied by the Mifos product team in an
internal workbook, **"Mifos Loan Product re-design.xlsx"**, described in §2.2.

---

## 2. Weeks 1–6: prototype and specification

**25 May – 10 July 2026.** The first half of the coding period produced no commits to
`openMF/web-app`: there are no merged pull requests between 2026-04-27 and 2026-07-10, and
the first project pull request, [#3701](https://github.com/openMF/web-app/pull/3701), merged
on 10 July. The work of those weeks was the design that #3701 then landed in one piece — a
standalone prototype and the field specification it was built against.

### 2.1 The React/Vite prototype

The configuration model was designed and validated in a separate React/Vite application,
**`mifos-loan-product-v2`**, before any Angular code was written. The Angular
`loan-product.config.ts` is a port of that prototype's `src/loanProductConfig.ts`, and its
file header still records the origin verbatim:

```
/*
 * loanProduct.config.ts (ported)
 * Source: mifos-loan-product-v2/src/loanProductConfig.ts
 */
```

A second comment on the following line is specific about what crossed over:

```
// HIDDEN_DEFAULTS and FORM_STEPS copied from upstream
```

Those two structures are the substance of the design. `HIDDEN_DEFAULTS` is the decision
about which Fineract parameters an operator should never have to see, and `FORM_STEPS` is
the step-and-field schema that everything else keys off — the `FormStep` / `FormField`
types, the `kind` discriminator that lets a step delegate to a child component, and the
field metadata the wizard reads to build its `FormGroup`. Both were settled in the
prototype and carried across largely intact; the per-profile layer described in §4 was
built on top of them afterwards, in Angular.

Building this outside the Angular codebase first meant the model could be iterated against
a live Fineract instance without carrying the web app's build, module and routing
structure through each revision, and it is why #3701 was able to arrive as a complete,
working flow rather than as a series of exploratory commits.

`mifos-loan-product-v2` is a private working repository. It is referred to here by name
only and is deliberately not linked.

> **TODO — to be supplied:** dates of the prototype work within the 25 May – 10 July
> window. Nothing in `openMF/web-app` records them; the file header quoted above is the
> only trace the upstream repository carries.

### 2.2 The field specification workbook

Field-level requirements for each product type came from an internal Mifos workbook,
**"Mifos Loan Product re-design.xlsx"**. It is not part of this repository or of
`openMF/web-app`, and is not linked here.

Its structure is documented indirectly but precisely throughout `loan-product.config.ts`,
whose comments cite it as the authority for nearly every per-profile decision:

- **One sheet per product type**, named for the product — `Home L`, `Mortage L`, `Gold L`,
  and so on — plus an **index sheet** carrying per-product remarks.
- **Numbered field rows**, cited directly in the source. Row 12 is `useBorrowerCycle`; rows
  26, 27 and 29 are the "Terms vary based on loan cycle" group; rows 55–59 are the
  multi-disbursement family; rows 77–78 are the "Defered Income recognition" group.
- An **`is Applicable` column** per row, whose value drives whether the wizard exposes that
  field, pins it as a hidden default, or omits it. The phrase `is Applicable = Y` appears in
  the source as the recorded justification for each profile's visible-field set.
- **Highlighted groups** marking related rows that are configured together.
- **Sample values**, cited where a row's example clarified intent.

Two properties of the workbook shaped the implementation directly. First, it is the
authority for decisions that would otherwise look like assumptions — the Home/Mortgage
shared profile (§4.5) rests on the `Home L` and `Mortage L` sheets being cell-for-cell
identical and on the index sheet's remark explaining why. Second, it contains internal
contradictions that had to be resolved rather than transcribed: on more than one sheet the
same backend field appears twice, once marked Applicable and once marked Hidden, and the
source records how each such case was settled and why.

Two sheets were exported to CSV and kept alongside the workbook during implementation. As
with the workbook itself, they are internal documents and are not part of this report.

---

## 3. What shipped

**14 active loan product templates, 3 stubbed placeholders, 12 merged pull requests,
324 specs.**

A card-based selection page replaces the direct link to the loan product form. Choosing a
card opens a multi-step wizard configured for that product type: fields the product type
does not need are hidden, fields it always sets the same way are pinned to that value and
omitted from the UI, and the values the operator does supply are merged with the pinned
defaults into a complete, valid `POST /loanproducts` payload.

The Classic form was not removed. It remains routable at
`/products/loan-products/create/classic`, and the **Custom / Advanced** card leads to the
same wizard with every control exposed.

### Active templates

Each is a distinct route under `/products/loan-products/`, all served by
[`CreateLoanProductComponent`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/create-loan-product/create-loan-product.component.ts)
and distinguished by the profile resolved from the route path.

| # | Product type | Route | Introduced in |
|---|---|---|---|
| 1 | Custom / Advanced | `custom-advanced` | [#3701](https://github.com/openMF/web-app/pull/3701) |
| 2 | Personal Loan | `personal-loan` | [#3701](https://github.com/openMF/web-app/pull/3701) |
| 3 | Two Wheeler Loan | `two-wheeler-loan` | [#3764](https://github.com/openMF/web-app/pull/3764) |
| 4 | Education Loan | `education-loan` | [#3764](https://github.com/openMF/web-app/pull/3764) |
| 5 | Agriculture Loan | `agriculture-loan` | [#3764](https://github.com/openMF/web-app/pull/3764) |
| 6 | BNPL | `bnpl-loan` | [#3830](https://github.com/openMF/web-app/pull/3830) |
| 7 | Home Loan | `home-loan` | [#3840](https://github.com/openMF/web-app/pull/3840) |
| 8 | Mortgage Loan (LAP) | `mortgage-loan` | [#3840](https://github.com/openMF/web-app/pull/3840) |
| 9 | Gold Loan | `gold-loan` | [#3856](https://github.com/openMF/web-app/pull/3856) |
| 10 | Auto Loan | `auto-loan` | [#3863](https://github.com/openMF/web-app/pull/3863) |
| 11 | JLG Loan | `jlg-loan` | [#3866](https://github.com/openMF/web-app/pull/3866) |
| 12 | Consumer Durable Loan | `consumer-durable-loan` | [#3874](https://github.com/openMF/web-app/pull/3874) |
| 13 | Credit Card EMI | `credit-card-emi-loan` | [#3878](https://github.com/openMF/web-app/pull/3878) |
| 14 | Loan vs Securities / FD | `loan-against-securities` | [#3884](https://github.com/openMF/web-app/pull/3884) |

Route definitions:
[`products-routing.module.ts#L193-L318`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/products-routing.module.ts#L193-L318).
Profile identifiers:
[`LoanWizardProfileMode`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product.config.ts#L1144-L1158).
Route-to-profile mapping:
[`PROFILE_ROUTES`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product.config.ts#L2290-L2317).

### Stubbed templates

Three cards render on the selection page as "Upcoming" with no call-to-action. They are
declared with `active: false, disabled: true` and carry no `route` property, so they are
not reachable and no profile exists for them:

- Invoice Discounting
- Merchant Cash Advance
- Line of Credit

Declarations:
[`PRODUCT_CARDS#L278-L301`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product.config.ts#L278-L301).

### Principal files

| File | Lines | Role |
|---|---|---|
| [`wizard/loan-product.config.ts`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product.config.ts) | 2,950 | Declarative configuration: cards, steps, fields, per-profile defaults, payload construction |
| [`wizard/loan-product-wizard.component.ts`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product-wizard.component.ts) | 1,647 | Stepper host: form construction, visibility, conditional validation, review, submit |
| [`wizard/loan-product-wizard.component.html`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product-wizard.component.html) | 241 | Vertical `mat-stepper` template |
| [`wizard/borrower-cycle-step/`](https://github.com/openMF/web-app/tree/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/borrower-cycle-step) | — | Loan cycle variations step (the only newly written step component) |
| [`create-loan-product/loan-product-selection.component.ts`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/create-loan-product/loan-product-selection.component.ts) | 32 | Card selection landing page |
| [`create-loan-product/create-loan-product.component.ts`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/create-loan-product/create-loan-product.component.ts) | — | Route host; resolves profile and backend template, renders the wizard |
| [`wizard/loan-product.config.spec.ts`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product.config.spec.ts) | 2,825 | 117 specs |
| [`wizard/loan-product-wizard.component.spec.ts`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product-wizard.component.spec.ts) | 3,024 | 207 specs |

Submission uses the pre-existing
[`ProductsService.createLoanProduct()`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/products.service.ts#L43-L45)
unchanged. `products.service.ts` was not modified by this project; all work sits upstream
of the HTTP layer.

### Provenance

`loan-product.config.ts` is a port of the `mifos-loan-product-v2` prototype's
`src/loanProductConfig.ts` (§2.1). One consequence is worth noting for anyone reading the
source: the file header refers to the prototype's camel-case filename, `loanProductConfig.ts`,
which does not match the Angular file's own name and appears nowhere else in the codebase.

---

## 4. Architecture

### 4.1 `HIDDEN_DEFAULTS` as a single source of truth

[`HIDDEN_DEFAULTS`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product.config.ts#L17-L85)
holds the parameters an operator never sees but `POST /loanproducts` requires.
[`hiddenDefaultsFor(profileMode)`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product.config.ts#L1647-L1921)
forks it per product type: each profile spreads the base object, overrides the values its
spreadsheet row pins differently, and `delete`s the keys it wants to expose as editable
controls.

The same object serves two purposes that would otherwise drift apart:

1. **Payload defaulting** — it is one side of the merge in `buildPayload()`.
2. **Field hiding** — the wizard derives its hidden-field set directly from the object's
   keys, in
   [`hiddenFieldKeys`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product-wizard.component.ts#L290-L298):
   `new Set(Object.keys(hiddenDefaultsFor(this.profileMode)))`. That set is then consulted
   by
   [`visibleFields()`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product-wizard.component.ts#L415-L523).

Because both derive from one object, exposing a field to the operator is a single
deletion — the control appears *and* stops being force-defaulted, in one edit. There is no
second list to keep synchronized.

This creates an invariant, stated in the source at
[`#L69-L73`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product.config.ts#L69-L73):

> `HIDDEN_DEFAULTS` must only hold fields never exposed in the UI.

The reason is the merge order below. For guided profiles the defaults object is spread
*last*, so any visible control whose key also appears in `HIDDEN_DEFAULTS` would have the
operator's typed value silently overwritten on submit. `graceOnPrincipalPayment`,
`graceOnInterestPayment` and `interestFreePeriod` are deliberately absent from the base
object for exactly this reason, and each per-profile branch that exposes a control removes
the corresponding key — Two Wheeler's `disbursedAmountPercentageForDownPayment`,
Education's `maxTrancheCount`, and the `delinquencyBucketId` that several profiles make
editable.

### 4.2 Profile-dependent merge order in `buildPayload()`

[`buildPayload(formState, profileMode, template)`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product.config.ts#L2701-L2950)
merges the operator's form state with the profile's hidden defaults. The direction of that
merge is **not** the same for all profiles:

```ts
const merged =
  profileMode === 'custom-advanced'
    ? { ...defaults, ...formValuesWithTemplateDefaults }   // form wins
    : { ...formValuesWithTemplateDefaults, ...defaults };  // defaults win
```

The asymmetry follows from what each mode shows the operator:

- **Custom / Advanced** exposes every control. Its form carries a real, operator-chosen
  value for each key, so the form must win; `defaults` is spread first and fills in only
  the genuinely absent backend-only fields, such as the borrower-cycle variation arrays.
- **Guided profiles** hide the entire `HIDDEN_DEFAULTS` key set. Those controls exist in
  the `FormGroup` but were never rendered, so they still carry their inert
  [`INITIAL_FORM_STATE`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product.config.ts#L1034-L1142)
  seed rather than a product-appropriate value. If the form won, that seed would defeat
  the template. Defaults are therefore spread last, and — per §4.1 — every field the
  profile actually exposes has already been removed from `defaults`, so the operator's
  input survives.

After the merge, `buildPayload()` runs guided-only transforms, then three normalization
passes applied to every profile:

1. [`sanitizeCreateLoanProductPayload()`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product.config.ts#L2561-L2699)
   — folds the UI-only charge helper inputs into the backend `charges` array, re-keys
   wizard field names to the create contract via `WIZARD_TO_CREATE_FIELD_RENAMES`
   (`interestFreePeriod` → `graceOnInterestCharged`, `enableBuydownFees` →
   `enableBuyDownFee`, `loanChargeOffBehaviour` → `chargeOffBehaviour`), and deletes the
   four fields `POST /loanproducts` rejects outright, listed in
   [`UNSUPPORTED_CREATE_FIELDS`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product.config.ts#L2542-L2547).
   It is presence-guarded and idempotent, so it is a no-op for the Personal flow — whose
   own block already consumed those fields — while giving Custom / Advanced the same
   create-contract normalization the Classic form gets from its typed step forms.
2. `normalizeEnumCodesToBackendValues()` — converts enum display strings to backend codes
   (`'Progressive'` → `'PROGRESSIVE'`), which the Classic flow gets for free from its
   option objects but the config-driven wizard would otherwise submit verbatim.
3. Flattening of the `allowAttributeOverrides.*` keys into the nested object Fineract
   expects.

Guided profiles additionally reproduce behaviour that Classic implements as `valueChanges`
side effects — most notably the multi-disbursement family, where Classic *removes*
`maxTrancheCount` and `outstandingLoanBalance` and resets two flags when multiple
disbursals are switched off. The wizard's flat form keeps those controls populated, so
`buildPayload()` mirrors the same conditional construction to avoid the backend rule
*"Allow Multiple Disbursals Not Set - Disallow Expected Disbursals Can't Be Set"*.

Only Personal and Two Wheeler pin the Progressive + advanced-payment-allocation stack, via
[`forcesProgressiveStack()`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product.config.ts#L1198-L1200).
Education is deliberately excluded: its defining feature is a principal moratorium, and
Fineract's `ProgressiveLoanScheduleGenerator` does not implement grace periods — the create
API accepts them on a Progressive product but the generated schedule ignores them. Education
therefore runs on the Cumulative stack, pinned through its hidden defaults. Agriculture is
excluded for a different reason: a bullet crop loan is the classic Cumulative pattern
(`numberOfRepayments: 1` with `repaymentEvery` set to the crop-cycle length).

### 4.3 The review step derives from visible form state, not from the payload

[`reviewGroups`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product-wizard.component.ts#L1080-L1096)
is a getter that walks the same `fields`-kind steps the wizard rendered and calls the same
`visibleFields()` used to render them:

```ts
return this.steps
  .filter((step) => (step.kind ?? 'fields') === 'fields')
  .map((step) => ({
    title: step.title,
    rows: this.visibleFields(step)
      .map((field) => ({ label: field.label, display: this.formatFieldValue(field, formValues[field.key]) }))
      .filter((row) => row.display !== '—')
  }))
  .filter((group) => group.rows.length > 0);
```

It is explicitly **not** derived from `buildPayload()`. Deriving the summary from the
payload would be the obvious implementation and would be wrong: the payload contains the
sixty-odd pinned defaults, the injected values, and the renamed backend keys, none of which
the operator ever saw or chose. Presenting those for confirmation would ask someone to
approve decisions that were never theirs, and would bury the handful of values they did
enter. Reusing `visibleFields()` as the single visibility authority makes it structurally
impossible for a hidden field to surface in review. Visible-but-blank optional fields are
dropped by the `'—'` filter.

Values are humanized for display through
[`VALUE_MAP`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product.config.ts#L304-L354),
a display-only lookup from backend enum ids to readable strings (`interestType: 0` →
"Declining balance"), applied by
[`formatValue()`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product-wizard.component.ts#L965-L1000).
It never feeds the payload. Field labels come from each `FormField.label` inside
[`FORM_STEPS`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product.config.ts#L356-L1032);
the profile heading comes from
[`PROFILE_LABEL_KEYS`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product.config.ts#L2272-L2287).

### 4.4 Reuse of Classic step components

[`FORM_STEPS`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product.config.ts#L356-L1032)
declares twelve steps. Six of them do not render config-driven fields at all; they set a
`kind` discriminator and delegate to a child component. **Five of those six reuse the
existing Classic step components verbatim**, imported from `../loan-product-stepper/`:

| Step | `kind` | Component | Source |
|---|---|---|---|
| Payment Allocation | `payment-allocation` | `LoanProductPaymentStrategyStepComponent` | Classic, reused |
| Charges | `charges` | `LoanProductChargesStepComponent` | Classic, reused |
| Accounting | `accounting` | `LoanProductAccountingStepComponent` | Classic, reused |
| Interest Refunds | `interest-refund` | `LoanProductInterestRefundStepComponent` | Classic, reused |
| Deferred Income Recognition | `deferred-income` | `LoanProductDeferredIncomeRecognitionStepComponent` | Classic, reused |
| Loan Cycle Variations | `borrower-cycle` | `LoanProductBorrowerCycleStepComponent` | **New**, `wizard/borrower-cycle-step/` |

The review step's accounting summary likewise reuses Classic's atomic
`GlAccountDisplayComponent`, so selected GL accounts render identically in both flows.

These are the steps with genuine internal complexity — charge selection tied to currency
and multi-disbursal, GL account mapping across cash and accrual rules, payment allocation
ordering. Reimplementing them would have doubled the surface area where the two flows could
diverge in behaviour or in the payloads they produce, and would have meant maintaining two
copies of logic that Fineract constrains identically. Reusing them means a fix in the Classic
charges step reaches the templates automatically. Only the borrower-cycle step had no Classic
equivalent to reuse — Classic renders loan cycle variations inline within its terms step
rather than as an extractable component — so it was written new.

The wizard applies the same visibility gates Classic applies to these steps, plus a
per-profile opt-in, in
[`visibleSteps`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product-wizard.component.ts#L336-L367):
Interest Refunds and Deferred Income Recognition require the advanced payment allocation
strategy *and* a profile whose spreadsheet row marks them applicable; Loan Cycle Variations
requires `useBorrowerCycle` *and* a profile opt-in (currently JLG only). Field-kind steps
self-hide when the active profile leaves them with no visible fields.

### 4.5 Home Loan and Mortgage (LAP) share one profile

The two profiles are identical in every field-visibility and payload rule; they differ only
in identity — card, route, page title, and product description. This follows the source data
rather than an assumption: the workbook's `Home L` and `Mortage L` sheets are cell-for-cell
identical, and the index sheet's remark against Mortgage Loan (LAP) gives the domain reason —
*collateral fields are at the loan account level, not the product level*.

The pledged asset is the only thing distinguishing a loan against property from a home loan,
and Fineract carries collateral on the loan account, not on the loan product. At product level
there is therefore nothing left to differentiate. The shared behaviour is expressed by
[`isHomeOrMortgageProfile()`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product.config.ts#L1169-L1171),
which both branches consult, rather than by duplicating the configuration.

---

## 5. Merged pull requests

### 5.1 Project work — product templates

Twelve pull requests, all merged into `dev`.

| PR | Title | Merged | Squash commit | Shipped |
|---|---|---|---|---|
| [#3701](https://github.com/openMF/web-app/pull/3701) | WEB-1022: First version with landing page, personal loan and advance loan | 2026-07-10 | [`bb3728f2`](https://github.com/openMF/web-app/commit/bb3728f23) | Card selection page, wizard shell, `loan-product.config.ts` (1,300 lines), Personal Loan and Custom / Advanced profiles. 40 files, +4,927 lines. |
| [#3711](https://github.com/openMF/web-app/pull/3711) | WEB-1031: Improve loan product creation UI and localization | 2026-07-12 | [`73d0dd93`](https://github.com/openMF/web-app/commit/73d0dd933) | UI refinement and translation-key extraction across the new flow. |
| [#3764](https://github.com/openMF/web-app/pull/3764) | WEB-1072: Add support for Two Wheeler, Education and Agricultural loan products | 2026-07-31 | [`10e0f911`](https://github.com/openMF/web-app/commit/10e0f9112) | **Three templates.** Introduced the multi-profile architecture: `LoanWizardProfileMode` became a union, `hiddenDefaultsFor()` gained per-profile branches, and `forcesProgressiveStack()` was added to keep Education and Agriculture on the Cumulative stack. |
| [#3817](https://github.com/openMF/web-app/pull/3817) | WEB-1113: Improve theme consistency for loan product creation wizard | 2026-08-09 | [`b6e2d525`](https://github.com/openMF/web-app/commit/b6e2d525e) | Aligned wizard and card styling with the application theme. |
| [#3830](https://github.com/openMF/web-app/pull/3830) | feat(WEB-1121): implement BNPL loan product template | 2026-08-13 | [`66797751`](https://github.com/openMF/web-app/commit/667977518) | BNPL profile. |
| [#3840](https://github.com/openMF/web-app/pull/3840) | WEB-1129: add home and mortgage loan products | 2026-08-16 | [`ba24f4c6`](https://github.com/openMF/web-app/commit/ba24f4c67) | **Two templates**, sharing one configuration via `isHomeOrMortgageProfile()` (§4.5). |
| [#3856](https://github.com/openMF/web-app/pull/3856) | feat(WEB-1144): implement gold loan product template | 2026-08-18 | [`3de170c2`](https://github.com/openMF/web-app/commit/3de170c25) | Gold Loan profile. |
| [#3863](https://github.com/openMF/web-app/pull/3863) | WEB-1148: Implement auto loan product template | 2026-08-18 | [`87181841`](https://github.com/openMF/web-app/commit/87181841a) | Auto Loan profile. |
| [#3866](https://github.com/openMF/web-app/pull/3866) | WEB-1149: Implement JLG loan product template | 2026-08-19 | [`a185e7d5`](https://github.com/openMF/web-app/commit/a185e7d53) | JLG profile and the new Loan Cycle Variations step (`wizard/borrower-cycle-step/`). |
| [#3874](https://github.com/openMF/web-app/pull/3874) | WEB-1156: Implement Consumer Durable loan product template | 2026-08-19 | [`69f47d61`](https://github.com/openMF/web-app/commit/69f47d61c) | Consumer Durable profile. |
| [#3878](https://github.com/openMF/web-app/pull/3878) | WEB-1159: Implement Credit Card EMI loan product template | 2026-08-20 | [`60e6e88b`](https://github.com/openMF/web-app/commit/60e6e88b4) | Credit Card EMI profile. |
| [#3884](https://github.com/openMF/web-app/pull/3884) | WEB-1162: Implement Loan vs Securities / FD product template | 2026-08-20 | [`3a9b4c7a`](https://github.com/openMF/web-app/commit/3a9b4c7a2) | Loan vs Securities / FD profile. Final commit of the project. |

Two entries in this table ship more templates than their squash commit subject names:
**#3764** shipped Two Wheeler, Education *and* Agriculture, and **#3840** shipped both Home
and Mortgage (LAP). Both are verifiable in the respective diffs.

### 5.2 Other contributions during the MSOC term

Seven merged pull requests completed during the same period. They are **adjacent
theming, branding and infrastructure work, outside the scope of this project**, and are
listed here only for completeness of the term's record.

| PR | Title | Merged |
|---|---|---|
| [#3780](https://github.com/openMF/web-app/pull/3780) | WEB-1083: docs: document MIFOS_PRODUCTION_MODE behavior | 2026-07-31 |
| [#3781](https://github.com/openMF/web-app/pull/3781) | WEB-1006: feat: move backend info to System Information | 2026-08-01 |
| [#3784](https://github.com/openMF/web-app/pull/3784) | WEB-1084: Add tenant-level theme management page | 2026-08-03 |
| [#3804](https://github.com/openMF/web-app/pull/3804) | WEB-1108: Read tenant branding without credentials | 2026-08-05 |
| [#3831](https://github.com/openMF/web-app/pull/3831) | WEB-1120: Show translated Deferred income tab label | 2026-08-13 |
| [#3838](https://github.com/openMF/web-app/pull/3838) | WEB-1124: translate the Theme page and add custom brand colours | 2026-08-14 |
| [#3855](https://github.com/openMF/web-app/pull/3855) | WEB-1143: Call /branding only when production mode is enabled | 2026-08-18 |

### 5.3 Pull request status

- [#3284](https://github.com/openMF/web-app/pull/3284) (WEB-370, "Handle Fineract 500 errors
  gracefully for provisioning entries") **remains open** at the time of writing.
- [#3667](https://github.com/openMF/web-app/pull/3667) and
  [#3666](https://github.com/openMF/web-app/pull/3666) were **closed as superseded** by
  [#3781](https://github.com/openMF/web-app/pull/3781).
- [#3384](https://github.com/openMF/web-app/pull/3384) was **closed as superseded** by
  [#3385](https://github.com/openMF/web-app/pull/3385).

---

## 6. Testing

**324 specs**, split across the two wizard test files:

| File | Specs | Coverage |
|---|---|---|
| [`loan-product.config.spec.ts`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product.config.spec.ts) | 117 | Pure configuration and payload logic |
| [`loan-product-wizard.component.spec.ts`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product-wizard.component.spec.ts) | 207 | Component behaviour under each profile |

The config specs assert the payload contract directly: for each profile, that
`buildPayload()` emits the parameters that profile's spreadsheet row requires, omits the ones
it does not, applies the correct merge direction, renames wizard keys to their backend
equivalents, strips every `UNSUPPORTED_CREATE_FIELDS` entry, normalizes enum display strings
to backend codes, and flattens `allowAttributeOverrides.*`. Because the payload is produced by
a pure function, these run without instantiating Angular.

The component specs cover the parts that depend on live form state: which steps and fields
are visible per profile, conditional validator attachment and detachment as dependent
controls toggle, the multi-disbursement reset behaviour mirrored from Classic, that
`reviewGroups` never surfaces a hidden field, and that `submit()` blocks while the wizard
form, the reused accounting form, the deferred income form, or the borrower-cycle step is
invalid.

The additive test growth per template is visible in the diffs — [#3884](https://github.com/openMF/web-app/pull/3884),
for instance, added 199 lines of config specs and 140 lines of component specs alongside
97 lines of configuration.

---

## 7. Demo video

> **TODO — YouTube link to be added.**
>
> ```
> [![Product Templates demo](https://img.youtube.com/vi/VIDEO_ID/0.jpg)](https://www.youtube.com/watch?v=VIDEO_ID)
> ```
>
> Replace `VIDEO_ID` in both places above with the YouTube video id.

---

## 8. User manual — creating a loan product from a template

Written for a Mifos administrator. No technical background is assumed.

### Step 1 — Open the product selection page

From the main navigation, go to **Admin → Products → Loan Products**, then choose
**Create Loan Product**. The direct address is:

```
/products/loan-products/create
```

You will see a grid of cards, one per product type.

### Step 2 — Choose a product type

Each card shows an icon, the product name, a one-line description, and a status chip:

- **Active** — the card has a **Create** button. There are 14 of these.
- **Upcoming** — greyed out, no button, not yet available. There are 3 of these
  (Invoice Discounting, Merchant Cash Advance, Line of Credit).

Pick the card matching the product you are setting up, and select **Create**.

Two cards deserve a note:

- **Custom / Advanced** opens the same wizard with *every* configuration option shown. Choose
  this when your product does not fit any template, or when you need control over a setting a
  template hides.
- **Home Loan** and **Mortgage Loan (LAP)** produce the same product configuration. They are
  separate cards for clarity, but the pledged property on a LAP is recorded on the individual
  loan account, not on the product, so there is nothing to configure differently here.

### Step 3 — Work through the wizard

The wizard opens with the product type named at the top and a **vertical list of steps** down
the page. The steps you see depend on the product type you chose — a template hides steps and
fields its product does not need, so a shorter list is expected and correct.

The full set of steps, in order:

| Step | What you enter |
|---|---|
| **Details** | Product name, short name, optional external id, description |
| **Currency** | Currency and decimal handling |
| **Terms** | Principal amount, number of repayments, repayment frequency, interest rate |
| **Loan Cycle Variations** | Per-cycle principal and repayment variations *(JLG only, and only when the borrower cycle option is on)* |
| **Settings** | Amortization, interest method, grace periods, moratorium, down payment, delinquency bucket |
| **Payment Allocation** | Order in which a repayment is applied *(only when the advanced payment allocation strategy is in use)* |
| **Charges** | Fees and penalties attached to the product |
| **Accounting** | Accounting rule (None, Cash, Accrual) and, for Cash and Accrual, the GL account mapping |
| **Interest Refunds** | Refund handling *(shown only for product types that support it)* |
| **Deferred Income Recognition** | Capitalized income and buydown fee configuration *(shown only for product types that support it)* |
| **Advanced Configuration** | Remaining options the product type exposes |
| **Review** | Read-only summary — see Step 4 |

Two things make this easier than it looks:

- **You can move freely between steps.** Click any step heading to jump to it. You are not
  forced to complete them in order.
- **Fields arrive pre-filled.** Values sensible for the product type you chose are already
  entered. You only need to change what differs for your institution.

Required fields are marked. If you leave one blank, the field shows an error when you try to
create the product.

### Step 4 — Review

The final step summarizes what you are about to create:

- A **banner** with the product name, short name, currency and external id.
- Three **headline figures**: principal, repayment schedule, and interest rate.
- One **section per step**, listing the fields you filled in. Optional fields you left blank
  are omitted, so this list is deliberately shorter than the form.
- An **Accounting** section showing the accounting rule and each GL account you mapped.
- A note that template defaults are included automatically.

**This summary shows only what you saw and chose.** The product type you selected also sets a
number of technical parameters behind the scenes; those are added to the product when it is
created, and are intentionally not listed here.

Read the summary. To change anything, click the relevant step heading, edit, and return.

### Step 5 — Create the product

Select **Create Loan Product**.

- If something required is missing, the wizard stays where it is and highlights the fields
  that need attention — including missing GL accounts on the Accounting step. Nothing is sent
  until every required field is complete.
- On success you are taken to the new product's page, where you can view it in the loan
  products list and use it to create loan accounts.

### Afterwards

Editing a product later uses the standard loan product edit form, which shows the complete
field set rather than the template's reduced view. The template is a convenience for creating
a product, not a mode the product stays in. See §9 for what this means in practice.

If you prefer the original single-page form, it remains available at
`/products/loan-products/create/classic`.

---

## 9. Known limitations and future work

### Known limitations

**The template used to create a product is not recorded on the product.** Fineract's loan
product model has no product-level field identifying a product type or template. The only
trace a template leaves is the free-text `description` string each profile pins in its hidden
defaults — `'Gold Loan Product'`, `'JLG Loan Product'`, and so on
([`hiddenDefaultsFor()`](https://github.com/openMF/web-app/blob/3a9b4c7a26f04a89841f7dabf11ffc81c88b1c3a/src/app/products/loan-products/wizard/loan-product.config.ts#L1647-L1921));
`buildPayload()` emits no structured identifier beyond it. This platform constraint shaped
the design: because a created product cannot be recognized as having come from a template,
the wizard was scoped as a creation-time affordance only. Products cannot be reopened "as a
Gold Loan", and product lists and reports cannot filter or group by template.

**Editing is Classic-only.** The `edit` route resolves to `EditLoanProductComponent`, the
existing full-field form. It follows from the limitation above — with no persisted template
identity there is nothing for an edit view to key a reduced field set from.

**Hidden defaults are compile-time constants.** `HIDDEN_DEFAULTS` and every per-profile
override are TypeScript literals. An institution whose Gold Loan should default differently
from the spreadsheet's values must change source and rebuild; there is no tenant-level
configuration for template defaults.

**Review display values are not localized.** Field *labels* pass through the `translate`
pipe, but the humanized values from `VALUE_MAP` are English literals rendered directly. The
currency map covers only INR, USD, EUR and GBP; any other currency falls back to displaying
its raw ISO code. The `delinquencyBucketId` entries are placeholder labels rather than values
resolved from the backend.

**Three product types remain stubbed.** Invoice Discounting, Merchant Cash Advance and Line
of Credit render as "Upcoming" cards with no implementation behind them.

**Fineract's Progressive schedule generator does not support grace periods.** This is an
upstream constraint, not a limitation of this work, but it directly shapes the templates: the
create API accepts grace parameters on a Progressive product and the generated schedule then
ignores them. Education is pinned to the Cumulative stack for this reason, and any future
template whose product depends on a moratorium must make the same choice.

### Future work

**Port to the new React web app.** Not started. The Mifos Initiative is moving to a React
user interface as the go-forward stack, and my mentors have asked for this feature to be
reimplemented there. The port is well positioned: the entire configuration and payload layer
in `loan-product.config.ts` is framework-independent TypeScript — plain data structures and
pure functions whose only runtime dependency is three static members of the `LoanProducts`
class (two string constants and one predicate) — so the
14 profiles, their hidden defaults, the merge rules and `buildPayload()` can move across
largely as-is, along with the 117 config specs that pin their behaviour. What must be rebuilt
is the Angular-specific layer: the `mat-stepper` shell, the reactive-forms visibility and
conditional-validation logic in the wizard component, and the five reused Classic step
components, which have no React equivalent yet and would need either porting or
reimplementation. This repository's §4 is intended to serve as the design rationale for
whoever takes that on.

**Implement the three stubbed product types.** The pattern is established and additive: a
card entry, a profile mode, a branch in `hiddenDefaultsFor()`, a route, and specs. Each of
the later templates in §5.1 followed exactly this shape.

**Make template defaults tenant-configurable**, so an institution can adjust what a template
pins without a source change.

**Localize the review step's display values**, and source the delinquency bucket and currency
labels from the backend template rather than from hard-coded maps.

**Template-aware editing**, if a product-level type field ever becomes available in Fineract
— the constraint described above is what currently rules it out.

---

## License

The upstream code contributed by this project is licensed under the
[Mozilla Public License 2.0](https://mozilla.org/MPL/2.0/), matching `openMF/web-app`.
