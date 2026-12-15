# CIBC Retail Banking — Legacy Salesforce Org (Apex)

Sample of the legacy Salesforce implementation used by the retail-banking client
operations team. This org handles **client onboarding**, **loan/mortgage
applications**, and **transaction disputes** on the Salesforce platform using
Apex, SOQL, and declarative triggers.

> This repository is the *source* system for a migration off Salesforce onto
> the bank's custom platform (**CAI**). See [`docs/MIGRATION_PLAN.md`](docs/MIGRATION_PLAN.md)
> once the planning phase lands.

## What lives here

| Area | Apex artifacts | Salesforce features used |
|------|----------------|--------------------------|
| Client onboarding & KYC | `ClientOnboardingService`, `KYCVerificationService`, `ClientSelector` | SOQL on `Account`/`Contact`, DML, custom settings |
| Loan & mortgage applications | `LoanApplicationService`, `LoanApplicationTriggerHandler`, `LoanApplicationTrigger` | Custom object `Loan_Application__c`, triggers, `Database.Savepoint`, async `@future` callouts |
| Transaction disputes | `TransactionDisputeService` | Custom object `Transaction_Dispute__c`, Cases, SLA escalation |
| Tests | `LoanApplicationServiceTest`, `TransactionDisputeServiceTest` | `@isTest`, `Test.startTest/stopTest`, mock data factories |

## Layout

```
force-app/main/default/
├── classes/        Apex services, selectors, trigger handlers, tests
├── triggers/       Record triggers delegating to handlers
└── objects/        Custom object + field metadata (Loan_Application__c, Transaction_Dispute__c)
```

## Business rules encoded in Apex (must survive the migration)

1. **Loan qualification** — gross debt service (GDS) ratio must be ≤ 39% and
   total debt service (TDS) ≤ 44%; rates are stress-tested at +2% (see
   `LoanApplicationService.qualify`).
2. **KYC gating** — no loan application may move past `Submitted` unless the
   client's KYC status is `Verified` within the last 365 days.
3. **Dispute SLA** — disputes over $500 or involving card-present fraud are
   escalated to a Case with a 48-hour SLA; all others get 10 business days.
4. **Onboarding dedupe** — onboarding matches existing clients by SIN hash +
   date of birth before creating a new `Account`.

## Getting started

### Prerequisites

- [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli) (`sf`) v2; install with `npm install --global @salesforce/cli` (needs a current Node.js LTS, e.g. Node 24).
- A Salesforce org to deploy to: a Developer Edition org, sandbox, or scratch org from a Dev Hub. Source API version is `59.0` (see `sfdx-project.json`).
- The target org must already have **Person Accounts** enabled, with a Person Account record type as the running user's default Account record type (the Apex and tests insert Accounts without a `RecordTypeId` and use `PersonBirthdate`, `PersonEmail`), and these Account fields, which this repo does not deploy: `KYC_Status__c` (picklist values `Pending`, `Verified`, `Failed`, `Error`), `KYC_Verified_Date__c` (Date, not Date/Time) and `SIN_Hash__pc` (the Person Account view of a Contact text field `SIN_Hash__c`, so create it on Contact). Without these the deploy fails Apex compilation or the Apex tests fail.
- This is a sample of the legacy org, not a complete package: the `Status__c` picklists on `Loan_Application__c` and `Transaction_Dispute__c` have no value set; before running the code in a fresh org, add these values: `Loan_Application__c.Status__c`: `Draft`, `Submitted`, `Approved`, `Declined`, `Funded`, `Cancelled`; `Transaction_Dispute__c.Status__c`: `Open`, `Escalated`. If `Case.Origin` is a restricted picklist, it also needs a `Dispute Intake` value (dispute escalation creates a Case with that origin), and KYC verification calls out to an `Identity_Provider` named credential that must exist in the org.

### Setup

```bash
git clone https://github.com/COG-GTM/apex-legacy.git
cd apex-legacy
sf org login web --alias apex-legacy --set-default   # opens a browser to sign in to your org
```

For a sandbox, add `--instance-url https://test.salesforce.com` (the project default, `sfdcLoginUrl`, is the production login). For a scratch org, skip `org login web` and create it with the same alias instead: `sf org create scratch --definition-file <your-scratch-def>.json --alias apex-legacy --set-default --target-dev-hub <dev-hub-alias>`.

### Build

There is no compile step outside Salesforce; Apex compiles on deploy. To check the source converts cleanly to a Metadata API package (no org needed):

```bash
sf project convert source --source-dir force-app --output-dir mdapi-out
```

### Run (deploy to an org)

```bash
sf project deploy start --source-dir force-app --target-org apex-legacy
```

Add `--dry-run --test-level RunLocalTests` to validate the deploy and run the tests without saving changes.

### Test

Run the Apex tests (`LoanApplicationServiceTest`, `TransactionDisputeServiceTest`) in the org after deploying:

```bash
sf apex run test --tests LoanApplicationServiceTest --tests TransactionDisputeServiceTest --code-coverage --result-format human --wait 10 --target-org apex-legacy
```

The org commands (`login`, `deploy`, `apex run test`) need a Salesforce org and credentials. CI (`.github/workflows/ci.yml`) runs `mvn -B test` in `cai-platform/` once that migration target exists, and skips otherwise.
