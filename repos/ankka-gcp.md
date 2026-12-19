# ankka-gcp

## One-liner
The cloud provider for Google Cloud of an ankka installation: one process that fulfils, in a
Google Cloud project, the `CloudResource` requests the installation's operator writes.

## Why it exists
ankka's operator holds no power in a cloud account and carries no cloud client (ankka spec 044).
What touches a cloud account runs in another process behind a resource, as databases run behind
CloudNativePG. On Google Cloud that process needs owner-equivalent power on the project, a Google
client library and a release cadence of its own, so it is its own repository and its own image,
not a module of ankka: ankka itself gains no Google dependency and no Google code.

## Status
- Stage: designing
- As of: 2026-12-19
- Current release: unreleased
- Visibility: public

## Where it lives
- Repo: github.com/ankka-cloud/ankka-gcp
- Local: ~/Documents/projects/thinkmorestupidless/ankka-cloud/ankka-gcp
- Publishes: nothing yet. Planned: one image, on a `v*` tag.
- Runs: nowhere. Planned: namespace `ankka-cloud-provider` of an installation on GKE, under the
  ServiceAccount ankka's `cloud-provider` component ships, bound by Workload Identity.

## Depends on / depended on by
- **Implements ankka's cloud provider contract** at 0.21.0: the `CloudResource` resource, the six
  request kinds (identity, secret access, secret sync, bucket, bucket credential, wrapping key),
  the grant in the `cloud-provider` component, and the scenarios in ankka's
  `features/cloud-provider/`, which ankka's `CloudProviderClusterFeatures` runs against a real
  provider in its external mode.
- **ankka waits on it** for the one scenario its own repository cannot make green (spec 044's
  SC-007, the gate on Secret Manager and Google Cloud Storage being usable), and its public docs
  (`platform/cloud-provider.md`, `platform/install-gke.md`, `platform/secrets.md`) already name it.
- Nothing pins it: it has no release.

## Read first
1. `CLAUDE.md`: the principles (the contract is ankka's; delete nothing; never read a Secret; no
   key file) and the trap about ankka's unpublished `crd` module.
2. `README.md`: what each request kind makes in Google Cloud, and why the power is not the
   operator's.
3. ankka's `docs/platform/cloud-provider.md` and `specs/044-cloud-provider/contracts/provider.md`:
   the contract.

## Conventions specific to this repo
- Not an ankka application: no entities, no journal. A Kubernetes controller shaped as ankka's
  operator is, render then execute.
- The suite against a real Google Cloud project will be the first CI in the family to reach a
  cloud account outside a tag build; how it authenticates is spec 001's to decide, and
  `../conventions.md` ("CI never holds a cloud credential except...") changes with it.

## Open questions
- 2026-12-19: ankka's `crd` module is not published (`publish / skip := true`), though spec 044's
  installation contract says the provider "pins the `crd` artefact's version". Either ankka
  publishes `ankka-crd` in its next release or the provider keeps its own types for the resource.
- 2026-12-19: which Google Cloud project the nightly suite runs against, and who pays for it.
- 2026-12-19: a managed database (Cloud SQL, AlloyDB) in place of CloudNativePG is not in the
  contract: there is no database request kind. It needs an ankka spec first; until then a service
  reaches one only by bringing its own database.

## Recent moves
- 2026-12-19: created in `ankka-cloud`, public: the build, CI (`build`), spec-kit with `bdd`,
  `review` and `design-build`, `main` protected with `build` required, private vulnerability
  reporting on. No code.
