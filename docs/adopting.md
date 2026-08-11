# Adopting Slipway in another repository

The claim this repository makes is simple: a second application can reach a live URL by
filling in one file and following a reproducible deployment flow.

This is that file, and this is the path.

**Copy, do not reference.** Terraform can load a module straight from a git URL, but that
creates a hidden dependency on this repository's `main` branch. One bad change here can
break multiple deployments at once. Copying means a small manual update later, but it keeps
projects independent and predictable.

## Before you start

You need four basics first:

- An AWS account with billing enabled and MFA on the root account
- A GitHub repository for the app you are deploying
- Terraform, `gh`, and `uv` installed locally
- A region chosen up front, ideally `us-east-1`

If you do not already have the AWS identity setup, do that first. The project assumes the
account is already usable and that GitHub Actions can assume an IAM role through OIDC.

## What to copy

From the root of your application repository:

```bash
mkdir -p infra scripts docker

cp -r /path/to/slipway/terraform/modules   infra/modules
cp -r /path/to/slipway/terraform/stacks    infra/stacks
cp    /path/to/slipway/scripts/*.py        scripts/
cp    /path/to/slipway/docker/Dockerfile.* docker/
cp    /path/to/slipway/template/slipway.yaml .
cp -r /path/to/slipway/.github/workflows   .github/workflows
```

Then edit `slipway.yaml` and only that file. It is the single source of truth for the app's
name, AWS region, image settings, and environment differences.

## The one file

```yaml
name: my-app
region: us-east-1

image:
  repository: my-app
  dockerfile: docker/Dockerfile.fastapi
  context: app
  static_dir: app/static

compute:
  target: lambda # or apprunner
  memory: 1024
  timeout: 30

environments:
  dev:
    cdn: false
    observability: true
    log_retention_days: 7
```

There are no `*.tfvars` files. The scripts read this file and generate Terraform variables,
so a value exists in exactly one place.

## What your application must provide

Your app only needs to do two things:

1. **Run an HTTP server on `$PORT`**. Any framework is fine. No Lambda-specific code is needed.
2. **Expose `/healthz` and return 200**. This is the app contract used by readiness checks and
   smoke validation.

If your app streams responses, nothing extra is required in the application code. The required
three streaming settings are already handled by the infrastructure layer.

## Fastest path: local first, then cloud

Do the deploy path in this order:

```bash
# 1. Provision the account plumbing once
cd infra/stacks/00_bootstrap
cp terraform.tfvars.example terraform.tfvars
terraform init && terraform apply

# 2. Point the app stack at the state bucket created above
cd ../20_app
cp backend.hcl.example backend.hcl
terraform init -backend-config=backend.hcl

# 3. Run locally before cloud
cd ../../..
uv run python scripts/run_local.py

# 4. Deploy the dev environment
uv run python scripts/deploy.py dev
uv run python scripts/smoke.py dev
```

Then, importantly, clean up the environment once you are done:

```bash
uv run python scripts/destroy.py dev
```

If you cannot destroy the environment confidently, it is a sign the deployment is not yet in a
safe operating shape.

## Continuous deployment

`00_bootstrap` creates the GitHub OIDC role and the state bucket. Read the values out of
Terraform output:

```bash
terraform -chdir=infra/stacks/00_bootstrap output github_actions_role_arn
terraform -chdir=infra/stacks/00_bootstrap output state_bucket_name
```

Then store them as repository secrets:

```bash
gh secret set AWS_ROLE_ARN --body "$(terraform -chdir=infra/stacks/00_bootstrap output -raw github_actions_role_arn)"
gh secret set TF_STATE_BUCKET --body "$(terraform -chdir=infra/stacks/00_bootstrap output -raw state_bucket_name)"
```

Add a required reviewer to the `prod` environment in GitHub's environment settings. The approval
logic lives there, not inside the workflow file itself.

No `AWS_SECRET_ACCESS_KEY`. Ever. That is the whole point of the OIDC role.

## Why your first deploy will be tagged `-dirty`

Images are tagged with the git commit SHA. If the working tree is dirty, `deploy.py` appends
`-dirty` because that image does not correspond to a clean, traceable commit.

Editing `slipway.yaml` is itself an uncommitted change, so the very first deploy of a new
adopter is typically `<sha>-dirty`. Commit the config and the next deploy is clean.

## Minimum viable setup checklist

Use this checklist when adopting the repo:

- [ ] AWS account ready and MFA enabled
- [ ] Terraform installed
- [ ] `gh` installed and authenticated
- [ ] `uv` installed
- [ ] `slipway.yaml` updated for your app
- [ ] app serves on `$PORT`
- [ ] `/healthz` returns 200
- [ ] bootstrap stack applied once
- [ ] `deploy.py dev` succeeds
- [ ] `smoke.py dev` succeeds
- [ ] `destroy.py dev` works without leftovers

## What has been tested

This project has been exercised in a clean clone with a different application name and a new
environment. It deployed, passed the smoke test, and then destroyed cleanly.

That does not prove every custom app layout, Dockerfile, or domain setup will behave the same
way. Real projects always find one or two edges the example app never touches.

## Things that will bite you

Each of these has already bitten this repository, and the fix is in the code:

- **`--platform linux/amd64`.** An image built on Apple Silicon dies on Lambda with
  `Runtime.InvalidEntrypoint`, which gives no architecture clue.
- **`--provenance=false --sbom=false`.** Docker 28 adds attestations by default, which can
  force the push into a manifest index that Lambda rejects.
- **Streaming needs three settings aligned**: `AWS_LWA_INVOKE_MODE=response_stream` in the
  image, `invoke_mode = "RESPONSE_STREAM"` on the Function URL, and `compress = false` on the
  CloudFront behavior. Miss any one and the response still arrives, but it is not streamed.
- **Deleting a Lambda by hand leaves its log group and IAM role behind.** Terraform-managed
  environments do not do this. Console deletes often leave debris behind.
- **The GitHub OIDC subject claim now carries numeric IDs**. If you write your own trust
  policy, read the real claim from CloudTrail rather than guessing.

## The core idea

The project is not trying to make your application special. It is trying to make the
deployment path boring, repeatable, and cheap to tear down.

If your app can listen on a port and answer `/healthz`, Slipway gives you the rest: image
builds, Terraform deployment, smoke checks, environment isolation, and a clean destroy path.
