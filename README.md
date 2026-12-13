# Token Wallet

![Rust](https://img.shields.io/badge/Rust-1.99-000000?style=flat-square&logo=rust&logoColor=white)
![Internet Computer](https://img.shields.io/badge/Internet_Computer-Canister-6B4EFF?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)

A minimal fungible-token ledger as an Internet Computer canister, written in Rust.

Balances live in a `HashMap` inside one `Ledger` struct persisted to stable
memory, so the ledger survives canister upgrades. Minting is restricted to the
owner principal recorded at deploy time.

## Project structure

```
Token-Wallet-/
├── Cargo.toml          # canister crate (cdylib): candid, ic-cdk, serde
├── dfx.json            # canister definition for `dfx deploy`
├── src/
│   ├── lib.rs          # canister interface (init/update/query entry points)
│   ├── ledger.rs       # pure ledger logic + unit tests (no ic_cdk here)
│   └── token_wallet.did# Candid interface, extracted from the built wasm
├── LICENSE
└── README.md
```

All ledger math lives in `src/ledger.rs` with no `ic_cdk` dependency, so the
rules are unit-testable on the host with `cargo test`. `src/lib.rs` is the
thin canister glue: stable-memory load/save plus the `init`/`update`/`query`
entry points.

## Prerequisites

- Rust stable toolchain (`rustup`) with the `wasm32-unknown-unknown` target
  for canister builds.
- DFINITY SDK (`dfx`) for local deployment — `dfx start` runs a local replica,
  so no mainnet cycles are needed to try it out.

## Build & test

```sh
# unit tests (ledger logic, runs on the host)
cargo test

# build the canister wasm
rustup target add wasm32-unknown-unknown
cargo build --target wasm32-unknown-unknown --release
# -> target/wasm32-unknown-unknown/release/token_wallet.wasm
```

## Deploy

```sh
dfx start --background
dfx deploy token_wallet --argument '( "Demo Token", "DMT", 8, principal "<OWNER_PRINCIPAL>" )'
```

## Tests

`cargo test` runs the unit tests in `src/ledger.rs` (pure ledger logic,
no canister needed):

| Test | Covers |
|------|--------|
| `mint_only_by_owner` | minting from a non-owner principal is rejected |
| `mint_overflow_is_rejected` | minting past `u64::MAX` fails instead of wrapping |
| `transfer_happy_path` | a normal transfer moves the amount and updates both balances |
| `transfer_errors` | unknown sender, insufficient balance, and self-transfer handling |
| `burn_by_holder_and_owner` | burn works for the holder and for the owner |
| `unknown_accounts_read_zero` | `balance_of` returns `0` for accounts that never existed |
| `metadata_roundtrip` | name, symbol, decimals, and owner survive a round trip |

## Upgrades

The ledger lives in stable memory, so balances survive a canister upgrade
without a separate migration step. To verify after redeploying:

```sh
dfx deploy token_wallet
dfx canister call token_wallet balance_of '("alice")'
# -> the pre-upgrade balance, unchanged
```

`init` runs only on first install, so redeploying never resets the owner
principal or the existing accounts.

## Example session

```sh
# query metadata
dfx canister call token_wallet metadata

# owner mints 1000 DMT to alice
dfx canister call token_wallet mint '("alice", 1000)'

# alice sends 250 to bob
dfx canister call token_wallet transfer '("alice", "bob", 250)'

# check balances
dfx canister call token_wallet balance_of '("alice")'
dfx canister call token_wallet balance_of '("bob")'
```

The `mint` call only succeeds from the owner principal recorded at deploy
time — calls from anyone else fail with `"Unauthorized: … is not the token
owner"`.

## Units

All amounts (`mint`, `burn`, `transfer`, balances) are in the smallest
unit — base units, not whole tokens. `decimals` is display metadata
only; the ledger never scales amounts. With `decimals: 8`, minting
`1000` gives `1000` base units, i.e. `0.00001` DMT. Clients divide by
`10 ^ decimals` when showing whole tokens.

## API

| Method | Kind | Args | Returns |
|--------|------|------|---------|
| `init` | init | `name: Text`, `symbol: Text`, `decimals: Nat8`, `owner: Principal` | — |
| `mint` | update | `to: Text`, `amount: Nat64` | `Result<(), Text>` — owner only |
| `burn` | update | `from: Text`, `amount: Nat64` | `Result<(), Text>` — holder or owner |
| `transfer` | update | `from: Text`, `to: Text`, `amount: Nat64` | `Result<(), Text>` |
| `balance_of` | query | `account: Text` | `Nat64` (0 for unknown accounts) |
| `total_supply` | query | — | `Nat64` |
| `metadata` | query | — | `TokenMetadata` |

Error cases use descriptive messages: `"Unauthorized: … is not the token owner"`,
`"Account not found: …"`, `"Insufficient balance: … has …, tried to spend …"`,
`"Arithmetic overflow"`.

## Notes

- Single-ledger design: one `Ledger` struct holds all accounts, so every update
  rewrites the whole ledger to stable storage. Fine for a demo; a production
  token would shard or index by account (see `ic-stable-structures`).
- All balance arithmetic uses `checked_add`; overflow is rejected instead of
  wrapping.
- `transfer` to self is a no-op.
- `mint`/`burn`/`transfer` are fully synchronous: there is no `await` between
  the balance check and the balance write, so each update call executes
  atomically and no interleaving message can observe a half-applied transfer.

## Invariants

- `total_supply` always equals the sum of all account balances: `mint`
  and `burn` move both by the same amount, and `transfer` only moves
  balance between accounts, so it never changes the supply.
- A failed call changes nothing — authorization, balance, and overflow
  checks all run before any balance is written.
