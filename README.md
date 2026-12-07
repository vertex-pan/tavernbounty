# TavernBounty

**On-chain micro-bounty & quest board with native GNOT escrow for the Gnome Tavern (Gno.land Onyx Testnet).**

- **Live Realm (Onyx Testnet):** [`gno.land/r/g1frakh6ueq09ya275ymjwhvwjxwrpz234wr39xu/tavernbounty`](https://onyx.testnets.gno.land/r/g1frakh6ueq09ya275ymjwhvwjxwrpz234wr39xu/tavernbounty)
- **Deploy Block:** `1693421` (`onyx-1`)
- **Deployer:** `g1frakh6ueq09ya275ymjwhvwjxwrpz234wr39xu`

## What It Does

TavernBounty lets anyone in the Gno.land ecosystem post small tasks/quests backed by **real on-chain `ugnot` escrow** held directly by the realm:

1. **Post a Quest (`PostBounty`):** Attach `ugnot` with `-send`, pick a category (`code`, `art`, `lore`, `test`, `docs`), and publish a title + description. The realm locks the reward in escrow and emits `BountyPosted`.
2. **Submit Proof (`SubmitProof`):** Any hunter (other than the creator) submits a proof URL or hash on-chain. Status moves `OPEN` → `SUBMITTED`.
3. **Approve & Pay (`ApproveAndPay`):** The creator approves the submission; the realm automatically transfers the escrowed `ugnot` to the hunter via `chain/banker` and updates the on-chain **Top Hunters** leaderboard.
4. **Reject or Cancel (`RejectProof` / `CancelBounty`):** Creators can reject invalid proof (reopening the quest) or cancel an `OPEN` quest for a full `ugnot` refund.

## Why Pure Gno?

- **Zero external dependencies:** Built purely with Gno standard library (`chain`, `chain/banker`, `chain/runtime`, `strconv`, `strings`, `time`).
- **Native Markdown UI:** `Render(path)` serves live board stats, open/completed quests, and the Top Hunters leaderboard directly on `gno.land`.
- **Auditable state & events:** Every state transition emits structured on-chain events (`BountyPosted`, `ProofSubmitted`, `ProofRejected`, `BountyPaid`, `BountyCancelled`).

## Quick CLI Usage (`onyx-1`)

```bash
# 1. Post a quest with 5 GNOT escrow
gnokey maketx call \
  -pkgpath gno.land/r/g1frakh6ueq09ya275ymjwhvwjxwrpz234wr39xu/tavernbounty \
  -func PostBounty \
  -args "Build Onyx Status Widget" \
  -args "code" \
  -args "Lightweight status widget for Onyx testnet." \
  -send 5000000ugnot \
  -gas-fee 2000000ugnot -gas-wanted 10000000 \
  -broadcast -chainid onyx-1 \
  -remote https://rpc.onyx.testnets.gno.land:443 \
  <your_key>

# 2. Submit proof as a hunter
gnokey maketx call \
  -pkgpath gno.land/r/g1frakh6ueq09ya275ymjwhvwjxwrpz234wr39xu/tavernbounty \
  -func SubmitProof \
  -args 1 -args "https://github.com/your/proof" \
  -gas-fee 2000000ugnot -gas-wanted 10000000 \
  -broadcast -chainid onyx-1 \
  -remote https://rpc.onyx.testnets.gno.land:443 \
  <hunter_key>

# 3. Approve and release escrowed GNOT (creator only)
gnokey maketx call \
  -pkgpath gno.land/r/g1frakh6ueq09ya275ymjwhvwjxwrpz234wr39xu/tavernbounty \
  -func ApproveAndPay \
  -args 1 \
  -gas-fee 2000000ugnot -gas-wanted 10000000 \
  -broadcast -chainid onyx-1 \
  -remote https://rpc.onyx.testnets.gno.land:443 \
  <creator_key>
```

## License

MIT
