# uWrap

[![Validate uWrap](https://github.com/rnfck88qng-a11y/uwrap-public/actions/workflows/validate.yml/badge.svg)](https://github.com/rnfck88qng-a11y/uwrap-public/actions/workflows/validate.yml)

uWrap is a folder format for packaging a piece of AI work together with its evidence, so that anyone can check the package with a deterministic validator, locally or in CI.

## Why

An AI result on its own is hard to check later. You often cannot tell what claim it answered, what evidence supported it, or whether any file changed since it was produced. A uWrap keeps the result, the evidence, a short history and a SHA-256 hash for every file in one folder. The reference validator can then confirm that the folder is complete, that the manifest matches the schema, and that no file has been changed or added since the hashes were written. It needs no network access or external services.

## What a wrap looks like

```
WRAP_001/
  manifest.json         Metadata about the wrap
  RESULT.json           Structured outcome
  evidence/             Supporting artifacts
  history.log           Append-only state log
  hashes.txt            SHA-256 per file
  TREE_HASH.txt         Root integrity hash, sha256(hashes.txt)
```

[SPEC.md](SPEC.md) defines each file, the manifest fields and the lifecycle states.

## Quick start

You need Node.js 20.11 or newer (CI uses Node 22). The validator has no dependencies beyond Node's built-in modules, so there is nothing to install.

```bash
git clone https://github.com/rnfck88qng-a11y/uwrap-public.git
cd uwrap-public
./bin/uwrap validate examples/WRAP_001
```

The last line of the output should read `RESULT: ALL 14 CHECKS PASSED`.

Other commands:

```bash
./bin/uwrap validate-json examples/WRAP_001   # same checks, JSON output
./bin/uwrap replay examples/WRAP_001          # re-derive the result from the evidence
node ci/validate_wrap.mjs examples/WRAP_001   # call the validator directly
```

## The example wrap

`examples/WRAP_001/` is a real wrap derived from an internal proof cycle. It records a regression-style comparison: a baseline version (v0.9.0) and a patched version (v0.9.1) were scored on `validation_pass_rate`, the patched version reached 0.95 against a threshold of 0.95, and `RESULT.json` records the status `PASS`. The baseline and patched results sit in `evidence/`.

`replay` reads only the files in the wrap. It checks the hash chain, recomputes the comparison from the evidence and confirms that it matches `RESULT.json`.

To see a failure, copy the example somewhere else, change one byte in an evidence file, and validate the copy. The `hash_file` check for that file fails and the validator exits with code 1. Edit a copy only: any change inside `examples/WRAP_001/` breaks its hashes and its signature.

## What the validator checks

The validator runs 14 checks in four layers:

| Layer | Checks | What it verifies |
|-------|--------|-----------------|
| Structural | 7 | Required files present, evidence non-empty |
| Schema | 2 | manifest.json is valid JSON and conforms to the schema |
| Integrity | 3 | File hashes match, TREE_HASH.txt matches, every file is listed in hashes.txt |
| Semantic | 2 | RESULT.json parses and includes a status |

Exit codes: `0` means valid, `1` means at least one check failed, `2` means a usage error such as a missing or wrong path. Add `--json` for machine-readable output.

A package is a valid uWrap only if it passes this validator. Passing shows that the wrap is complete and internally consistent. It does not show that the claim is true, that the evidence is sufficient, or that a particular issuer produced the wrap. If SPEC.md and the validator disagree, the validator is authoritative.

## How CI validates

The workflow in [.github/workflows/validate.yml](.github/workflows/validate.yml) runs on every push and pull request. It checks out the repository, sets up Node 22, validates `examples/WRAP_001` and runs the replay. A failed check makes the validator exit with code 1, which fails the job.

To validate your own wraps in CI, add a step like this after checkout:

```yaml
- name: Validate uWrap
  run: node ci/validate_wrap.mjs path/to/wrap
```

## Schemas

- [`schemas/WRAP_MANIFEST.schema.json`](schemas/WRAP_MANIFEST.schema.json)
- [`schemas/CHALLENGE_EVENT.schema.json`](schemas/CHALLENGE_EVENT.schema.json)
- [`schemas/BELIEF_UPDATE_EVENT.schema.json`](schemas/BELIEF_UPDATE_EVENT.schema.json)

## Signing (optional, experimental)

Signing is not required for v0.1 compliance. A package counts as a signed uWrap only if its `TREE_HASH.txt` has a verifiable [Sigstore](https://www.sigstore.dev/) bundle, stored as `SIGNATURE.sigstore.json`. The example wrap is signed this way.

1. Validate: `node ci/validate_wrap.mjs WRAP_001`
2. Sign: `cosign sign-blob WRAP_001/TREE_HASH.txt --bundle WRAP_001/SIGNATURE.sigstore.json`
3. Verify the signature: `cosign verify-blob WRAP_001/TREE_HASH.txt --bundle WRAP_001/SIGNATURE.sigstore.json --certificate-identity=... --certificate-oidc-issuer=...`
4. Revalidate: `node ci/validate_wrap.mjs WRAP_001`

`./bin/uwrap sign` and `./bin/uwrap verify` wrap the same cosign commands. See [docs/signing-spike.md](docs/signing-spike.md) for details.

## Other tools

uWrap only packages and validates work units. Distribution, trust and policy are left to existing tools: OCI registries for distribution, Sigstore for signing (experimental, see above) and OPA for policy, with example policies in [opa/](opa/). [docs/ecosystem.md](docs/ecosystem.md) and [docs/oci-spike.md](docs/oci-spike.md) cover the details.

## Scope

uWrap v0.1 is a packaging format with a validator. It is not a runtime governance system, a transport protocol, a signature-based trust system or an issuer trust model, and a valid wrap is no guarantee that its claim is true.

## Status

v0.1.0, the first public release. It defines the package layout and deterministic validation. Signature-based trust and issuer models are not part of v0.1.

## Related

- [AI, the Future, and Digital Legacy](https://ai-digital-legacy.pages.dev/) is a position paper on human approval for AI acting after a person's death. Its [companion page](https://ai-digital-legacy.pages.dev/sar/) shows how a signing gate works.

## License

[Apache-2.0](LICENSE)
