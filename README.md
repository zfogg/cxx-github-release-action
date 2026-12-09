# cxx-github-release-action

Reusable GitHub Actions workflow for C and C++ releases. The caller supplies a
Bash script accepting `--os`, `--arch`, and `--output`. It builds and tests for
each of the six Linux, macOS, and Windows x86_64/arm64 runners and writes its
release assets as files directly in the output directory. Asset names must be
unique across the matrix. ZIP, tar archives, executables, and other files are
supported. The workflow collects them, creates `SHA256SUMS`, and optionally
publishes a release. `SHA256SUMS` and names ending in `.asc` are reserved.

```yaml
jobs:
  release:
    permissions:
      contents: write
      id-token: write
      attestations: write
      artifact-metadata: write
    uses: zfogg/cxx-github-release-action/.github/workflows/release.yml@main
    with:
      build_script: scripts/release-ci.sh
      publish: true
      attest: true
      attest_files: |
        bin/my-program
        bin/*.exe
    secrets:
      gpg_private_key: ${{ secrets.RELEASE_GPG_PRIVATE_KEY }}
      gpg_passphrase: ${{ secrets.RELEASE_GPG_PASSPHRASE }}
```

`attest` defaults to false. When enabled on a publishing run, GitHub provenance
attestations cover every original release asset, including archives and directly
published binaries. `attest_files` optionally selects additional files inside ZIP
and tar archives, or directly published files, by newline-separated glob
patterns. Archive patterns match the complete member path (for example,
`bin/my-program`); patterns use Python `fnmatch` syntax and may match multiple
files. Each pattern must match at least one file across the release. The 1024
subject limit of `actions/attest` applies. Attestation happens in the publish
job after matrix artifacts are downloaded; its provenance identifies that job,
not the individual build jobs. The calling workflow must grant the permissions
shown above. See [actions/attest](https://github.com/actions/attest) for
verification instructions and availability requirements.

GPG signing is optional and independent of attestation. Store the complete
multiline ASCII-armored private key as a GitHub Actions **secret** and pass it as
`gpg_private_key`. If the key is passphrase protected, store its passphrase in
a second secret and pass `gpg_passphrase`; omit it for an unprotected key.
Export an armored key with `gpg --armor --export-secret-keys KEY_ID` and keep it
private. The workflow imports it into an isolated temporary keyring, signs each
release asset and `SHA256SUMS` with an ASCII-armored detached signature, then
removes the keyring. For example, `xyz.tar.gz` gets `xyz.tar.gz.asc`. Verify a
download with `gpg --verify xyz.tar.gz.asc xyz.tar.gz` after independently
obtaining and trusting the corresponding public key. Configure the secrets in
the caller repository or environment; GitHub Actions secrets are referenced via
`secrets`, and are passed to the signing step as environment variables.

`release_tag` defaults to the pushed tag; `artifact_prefix` defaults to
`release`; `publish` defaults to false. Each matrix job must produce at least
one file. A non-publishing run uploads workflow artifacts but does not sign or
attest them.
