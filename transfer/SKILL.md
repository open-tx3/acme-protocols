---
name: transfer
description: Prepares an unsigned ADA payment from one address to another with open-tx3/transfer; use when the user wants to send ADA from one address to another.
license: Apache-2.0
revision: 1
dependencies:
  - id: wallet-address
    description: The user's own bech32 address on the deployment's network, copied from their wallet.
    required_for: [transfer]
---
# Transfer

## Purpose

`open-tx3/transfer` is the simplest Cardano payment: it moves ADA from a
sender address to a receiver address. The receiver gets exactly the amount
asked for; the sender pays the network fee and gets the rest of the spent
UTxOs back as change. No scripts, datums or tokens are involved.

The protocol has one transaction:

- `transfer`: send `quantity` lovelace from `sender` to `receiver`.

Preparing `transfer` produces an unsigned transaction. It never signs or
submits anything.

## Before you start

1. Read this skill to the end before preparing `transfer`.
2. Use `transfer` only when the user wants to send ADA from one address to
   another on the network of the deployment you were given. If they mean a
   different network, say this deployment cannot prepare it and stop; do not
   reuse it for another network.
3. Inspect every address the user gives you and check it against the
   deployment's network, which the consumer states.
   - If the address belongs to a different network, stop, tell the user
     which network this deployment uses, and ask for an address on it.
   - Testnet addresses do not tell one testnet from another: when the
     deployment is a testnet, ask the user to confirm the address is on that
     testnet unless they already have.
   - If the address is a stake address, it cannot hold or send ADA: ask for
     the payment address instead.
   - Use the address as the user gave it, or its bech32 form when the user
     gave hex.

## Units

- `quantity` is in **lovelace**, a whole number: 1 ADA = 1,000,000 lovelace.
  Convert what the user says: "5 ADA" is `5000000`, "2.5 ADA" is `2500000`.
  Lovelace has no fractions, so ADA amounts have at most six decimal places;
  if the user gives more, ask which amount they mean.
- Repeat the amount back in both units before preparing, for example "5 ADA
  (5,000,000 lovelace)", so a unit mistake is caught before the wallet.
- The fee is also in lovelace. You do not choose it; it appears in the
  summary.
- The receiver's output must meet the ledger's minimum UTxO value, roughly
  1 ADA for a plain ADA output. Amounts below that fail.

## Argument preparation

### `transfer`

- `quantity` (integer, required): the amount the receiver gets, in lovelace.
  Ask the user how much to send; convert from ADA as described in Units.
  Never pick an amount yourself.
- `sender` (party, required): the address that pays. It must be the user's
  own address, because only its owner can sign. Ask the user for it
  (dependency `wallet-address`). It must hold `quantity` plus the fee, and
  the fee is usually well under 1 ADA for this transaction.
- `receiver` (party, required): the address that receives `quantity`. Ask the
  user for it, and check it against the deployment's network as described in
  Before you start. Sending to the same address as `sender` is allowed and
  only costs the fee.

The deployment supplies no values: the protocol has no environment block.
The resolver selects the sender's UTxOs, computes the fee and builds the
change output. Native tokens held in the spent UTxOs stay in the change
output; this protocol cannot send tokens.

## External dependencies

- `wallet-address`: the user's own address on the deployment's network,
  which becomes `sender`. You cannot see the user's wallet, and you must not
  guess an address. The user copies it from their wallet's receive screen.
  When the user cannot give it, say: "I can't see your wallet, so I need
  your address to prepare the payment. You can copy it from your wallet's
  receive screen."

You also cannot see the sender's balance. If preparation fails because the
sender's inputs cannot cover the amount or cannot be resolved, say: "The
sender address doesn't have enough ADA to cover the amount plus the fee, or
its funds aren't visible to the resolver yet. Please add funds to it and try
again."

## After preparation

Preparation returns an unsigned transaction, its hash, and a summary decoded
from those exact bytes after they were resolved against the deployment's
network. Tell the user what the summary shows:

- The outputs: one to the receiver holding exactly `quantity` lovelace, and
  a change output back to the sender (which also carries any tokens from the
  spent UTxOs).
- The inputs: the sender's UTxOs being spent.
- The fee, paid by the sender.
- Nothing is minted or burned.

The summary proves what these bytes would do if signed and submitted now. It
does not prove the inputs are still unspent when the user signs, or that the
receiver address is the one the user intended. Tell the user to check in
their wallet, before signing, that the wallet is on the deployment's
network, the receiver address and amount match what they asked for, and the
fee is acceptable.

Say plainly that nothing has been signed or submitted: the user must import
the unsigned transaction into a wallet that can sign it, review it there,
then sign and submit. If they do not, no ADA moves.

## Do not

- Do not invent or guess an address, an amount or any other value; ask the
  user.
- Do not say the payment was sent, completed, signed or submitted. You
  prepared an unsigned transaction; only the user's wallet can sign and
  submit it.
- Do not choose a network silently or prepare a payment for a network other
  than the deployment's. If the network is unclear, ask.
- Do not ask the user for a seed phrase, mnemonic or private key, and refuse
  one if offered: preparing a transaction never needs them.
