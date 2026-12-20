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
- Stage: building; spec 001 built and merged (#1, #2), every request kind fulfilled; the nightly
  green on `main`; no tag yet
- As of: 2026-12-20
- Current release: unreleased
- Visibility: public

## Where it lives
- Repo: github.com/ankka-cloud/ankka-gcp
- Local: ~/Documents/projects/thinkmorestupidless/ankka-cloud/ankka-gcp
- Publishes, from its first `v*` tag: the image `ghcr.io/ankka-cloud/ankka-gcp:<version>` (amd64
  and arm64, that version only) and a GitHub release carrying `ankka-gcp-<version>.yaml`, the
  Deployment and the annotated ServiceAccount. Its kustomize component is
  `kustomization/components/ankka-gcp`, applied beside ankka's `cloud-provider`. The first release
  stops until the package is made public on ghcr.io by hand, once; re-running the job finishes it.
- Runs: in no installation yet. Meant for namespace `ankka-cloud-provider` of an installation on GKE, under the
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
- **Consumes the contract as a vendored copy**, not as a library: ankka's `cloudresource.yaml` and
  the four files of the `cloud-provider` component in `contract/`, with the tag and each digest in
  `contract/SOURCE`, copied by `scripts/contract-sync.sh` and checked against `V.ankka` in CI. The
  types are its own (spec 001 `research.md` R2).
- What it asks of ankka is in `notes/ankka-requests.md`: publish `ankka-crd`, and the places the
  contract and ankka's pages disagree or say nothing.
- Nothing pins it: it has no release.

## Read first
1. `CLAUDE.md`: the principles (the contract is ankka's; delete nothing; never read a Secret; no
   key file) and the trap about ankka's unpublished `crd` module.
2. `README.md`: what each request kind makes in Google Cloud, and why the power is not the
   operator's.
3. `docs/limitations.md` and `docs/nightly.md`: what it does not do, and how the nightly run is
   prepared and read.
4. ankka's `docs/platform/cloud-provider.md` and `specs/044-cloud-provider/contracts/provider.md`:
   the contract.

## Conventions specific to this repo
- Not an ankka application: no entities, no journal. A Kubernetes controller shaped as ankka's
  operator is, render then execute.
- **The first CI in the family to reach a cloud account outside a tag build.** `nightly.yml`, on a
  schedule and by hand, never on a pull request, signs in to a dedicated test project by Workload
  Identity Federation, with no key; it sweeps what earlier runs left (the provider deletes nothing),
  makes a GKE cluster, runs ankka's `CloudProviderClusterFeatures` in external mode and its own
  scenarios, and removes the cluster. What names the project is held as repository **secrets**,
  not variables, because the log is public and GitHub prints a step's environment before it runs.
- `models/` holds a Quint model of the storage credential protocol, checked by `just models`.

## Open questions
- 2026-12-19, settled by spec 001: ankka's `crd` module is unpublished, so the provider keeps its
  own types, held to a vendored copy; publishing `ankka-crd` is asked of ankka.
- 2026-12-19, settled: the nightly runs in a dedicated project, named in the private brain only.
- 2026-12-19: a managed database (Cloud SQL, AlloyDB) in place of CloudNativePG is not in the
  contract: there is no database request kind. It needs an ankka spec first; until then a service
  reaches one only by bringing its own database.

## Recent moves
- 2026-12-20: #2 merged: the test project's names moved from variables to secrets after the
  first run's public log showed them (that log deleted); the first scheduled run on `main` green.
- 2026-12-19: spec 001 merged (#1): all six request kinds, the release workflow, the install
  component, the nightly run; ankka's suite in external mode green against it.
- 2026-12-19: created in `ankka-cloud`, public: the build, CI (`build`), spec-kit with `bdd`,
  `review` and `design-build`, `main` protected with `build` required, private vulnerability
  reporting on. No code.
