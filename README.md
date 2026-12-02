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

The workspace builds with a standard Cargo toolchain.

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
takes longer than `authorize-service` and uses more memory.

Run the demo client after both services are up. It targets the canary
network and a local node at `localhost:3033`:

```bash
cargo run --release --bin transfer-client
```

### HTTP API

`authorize-service`:

| Method | Path | Body | Description |
|---|---|---|---|
| `GET` | `/keygen/:seed` | — | Derives a private key and address from a field-element seed. |
| `POST` | `/authorize` | raw bytes | Builds a function authorization and a fee authorization for a transaction. |
| `POST` | `/sign` | JSON | Signs an arbitrary byte string with a private key. |
| `POST` | `/verify` | JSON | Verifies a signature against an address and a byte string. |

`execute-service`:

| Method | Path | Body | Description |
|---|---|---|---|
| `POST` | `/execute` | raw bytes (`ExecuteRequest`) | Executes a function and fee authorization and returns a serialized `Transaction`. |
| `GET` | `/health` | — | Liveness check. Returns `200 OK`. |

Request and response bodies are serialized with `bincode`
(`to_bytes_le`/`from_bytes_le`) except where the table above says JSON.
Each request body is capped at 32 KiB.

## Continuous integration

CircleCI (`.circleci/config.yml`) runs one job, `fmt`, on every push:

```bash
cargo fmt --all -- --check
cargo bench
```

`cargo bench` compiles the benchmark targets in `authorize-service` and
`execute-service`. A `snarkVM` upgrade that breaks the public API this
repository depends on fails this job, even though its name only
mentions formatting.

## Keeping snarkVM current

[`ProvableHQ/snarkos-releaser`](https://github.com/ProvableHQ/snarkos-releaser)
dispatches `.github/workflows/upgrade-snarkvm.yml` in this repository
whenever a new `snarkOS` release pins a newer `snarkVM` version than the
one in this repository's `Cargo.toml`. The workflow opens a pull
request on a branch named `upgrade/snarkvm-v<version>` that bumps the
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
for how this repository fits into the broader snarkOS release
orchestration.

## License

GNU General Public License v3.0. See [LICENSE.md](LICENSE.md).
