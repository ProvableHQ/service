# service

Reference signing and execution services for Aleo transactions, built on
[snarkVM](https://github.com/ProvableHQ/snarkVM). This repository holds a
Rust workspace with two HTTP services, a demo client, and a block-parsing
library. The services are not deployed through the standard Provable
Kubernetes or GitOps pipeline. The team runs them to validate a snarkVM
upgrade before it reaches `snarkOS`.

## Workspace layout

| Crate | Type | Purpose |
|---|---|---|
| `authorize-service` | binary (HTTP service, default port `8080`) | Generates key pairs, builds transaction authorizations, and signs or verifies arbitrary byte strings. |
| `execute-service` | binary (HTTP service, default port `8081`) | Executes an authorization against a loaded `snarkVM` process and returns a signed transaction. |
| `client` | binary (`transfer-client`) | Demo CLI. Calls `authorize-service` and `execute-service` in sequence to build and broadcast a `credits.aleo` `transfer_public` transaction on the canary network. |
| `block-parser` | library | Parses `credits.aleo` staking operations (`bond_public`, `unbond_public`, `claim_unbond_public`) out of a block and computes the resulting balance changes. |

All crates share one `snarkVM` version, pinned in the workspace
`Cargo.toml` under `[workspace.dependencies.snarkvm]`.

## Building and running

The workspace builds with a standard Cargo toolchain. The pinned
`snarkVM` version requires Rust 1.96.0 or later. An older version, for
example Rust 1.88, fails the build.

```bash
cargo build --release
```

Run each service with a `--network` flag (`mainnet`, `testnet`, or
`canary`) and an optional `--port` flag:

```bash
# Terminal 1: authorize-service, default port 8080
cargo run --release --bin authorize-service -- --network canary

# Terminal 2: execute-service, default port 8081
cargo run --release --bin execute-service -- --network canary
```

`execute-service` loads the network's proving keys at startup. Startup
takes longer than `authorize-service` and uses more memory. With the
canary command above, startup loads the testnet proving keys. The
first execution request after startup also loads these keys, so it
takes longer than later requests.

Run the demo client after both services are up. It targets the canary
network and a local node at `localhost:3033`. Before running the
client, confirm the following prerequisites:

- `authorize-service` listens on port `8080` and `execute-service`
  listens on port `8081`, the default ports above.
- A local canary devnet runs at `localhost:3033`.
- The devnet funds the client's built-in devnet account
  (`DEVNET_PRIVATE_KEY` in `client/src/main.rs`) with enough credits to
  cover the demo transfer and its fee. Broadcast fails if the account
  cannot cover both.

```bash
cargo run --release --bin transfer-client
```

### HTTP API

`authorize-service`:

| Method | Path | Body | Description |
|---|---|---|---|
| `GET` | `/keygen/:seed` | — | Derives a private key and address from a field-element seed. |
| `POST` | `/authorize` | JSON | Builds a function authorization and a fee authorization for a transaction. |
| `POST` | `/sign` | JSON | Signs an arbitrary byte string with a private key. |
| `POST` | `/verify` | JSON | Verifies a signature against an address and a byte string. |

`execute-service`:

| Method | Path | Body | Description |
|---|---|---|---|
| `POST` | `/execute` | snarkVM little-endian bytes (`ExecuteRequest`) | Executes a function and fee authorization and returns a serialized `Transaction`. |
| `GET` | `/health` | — | Liveness check. Returns `200 OK` with a plain text body. |

Every `authorize-service` response, and the `/authorize` request body,
use JSON. The `/execute` request and response use snarkVM's
little-endian byte format (`to_bytes_le`/`from_bytes_le`). The
`/health` response is plain text. A client that does not follow this
format per route sends or decodes the wrong format. Each request body
is capped at 32 KiB.

## Continuous integration

CircleCI (`.circleci/config.yml`) runs one job, `fmt`, on every push:

```bash
cargo fmt --all -- --check
cargo bench
```

`cargo bench` compiles the benchmark targets in `authorize-service` and
`execute-service`. A `snarkVM` upgrade that breaks the public API this
repository depends on fails this job, even though its name only
mentions formatting. A merge to `master` triggers this same `fmt` job.
This repository has no separate merge workflow, and no image build or
deployment step runs as part of CI.

## Keeping snarkVM current

[`ProvableHQ/snarkos-releaser`](https://github.com/ProvableHQ/snarkos-releaser)
(internal, private repository) dispatches
`.github/workflows/upgrade-snarkvm.yml` in this repository
through a manual orchestrator start. Dispatch applies to a mainnet or
testnet `snarkOS` release, not a Canary release, when that release
pins a newer `snarkVM` version than the one in this repository's
`Cargo.toml`, and no upgrade pull request already exists for that
version. The workflow opens a pull request on a branch named
`upgrade/snarkvm-v<version>` that bumps the
`[workspace.dependencies.snarkvm]` version pin.

If the new `snarkVM` version changed transaction-signing code (account
keys and signatures, requests, `authorize`/`execute`, transactions, or
transitions), the pull request title gets a `(signing changes)` suffix
and its body lists the changed files and commits. Before merging such a
pull request:

1. Confirm the `fmt` CircleCI check passes. It also compiles the
   benchmark targets, so it catches API breakage from the `snarkVM`
   bump.
2. Review `authorize-service` (`authorize`, `sign_bytes`) and
   `execute-service` against the linked `snarkVM` diff.
3. Run `transfer-client` end to end against the new `snarkVM` version
   to confirm that signing and execution still produce a valid,
   broadcastable transaction.

Merging the pull request to `master` completes the upgrade for this
repository. No further build, image, or deployment step runs
afterward; nothing in the Provable GitOps or Helm pipeline currently
consumes this repository as a dependency.

See the `provable-environments` skill's
[deployment-toolchain reference](https://github.com/ProvableHQ/skills/blob/main/infra/provable-environments/references/deployment-toolchain.md)
(internal, private repository) for how this repository fits into the
broader snarkOS release orchestration.

## License

GNU General Public License v3.0. See [LICENSE.md](LICENSE.md).
