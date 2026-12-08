---
name: greenlight
description: Trade on a Phoenix perps account through Greenlight, inside limits set by the account's owner, and give or take away another agent's trading rights. Use it for any trade on a Phoenix account that goes through a Greenlight policy, to ask a user for trading rights, to check what you are allowed to trade, and to grant, list or revoke a subagent's rights.
license: MIT
---

# Greenlight

Greenlight lets an agent trade on someone's Phoenix account without the power to wreck it. The account's owner, the **parent**, gives each agent, a **child**, a policy: which markets, how large, how low an order may take the account, and until when. The program checks every order on chain and refuses what the policy does not allow. A child can never withdraw, and the parent can take the rights back at any time.

Everything goes through one tool, the file beside this one. It needs Node 20 or newer and nothing else:

```bash
node <this folder>/greenlight.mjs <command>
```

- **Output:** every command prints one JSON object with a plain-words `message`.
- **Exit code:** 0 means done. 2 means the policy blocked your order. 1 means anything else went wrong.
- **Network:** set `GREENLIGHT_RPC_URL` to the RPC address. Or the person puts the address in the file `~/.greenlight/rpc-url`, on one line: every session then uses it, and the address, which can hold a key, never passes through you. Without either, the public mainnet RPC is used. The JSON says which network you are on. `"network": "mainnet"` is real money.

## Rules

- **Use only your own key,** the one `keygen` made under your name. Never ask for, read or use the parent's key or another agent's. In a new session, if you do not know the name you used, ask. A key that is already in `~/.greenlight` is yours to use only once the person says it is.
- **Check `status` before you trade,** and trade by what it reports, not by what you asked for. If you have no rights, say so and stop.
- **A blocked order is final for those values.** Do not send it again unchanged, and do not look for a way around it. Change the order, or report the reason.
- **A floor stops orders, not losses.** Your limits are checked when you send an order and at no other time. A position that is already open can lose more than `--risk` or the floor allows, and nothing closes it for you. Never tell the person otherwise.
- **Close with `--reduce-only`.** An order that can only shrink a position is let through even when the account is under a floor. Without it, a closing order is held to the floors like any other.
- **When your policy ends, you can no longer close.** Expired, stopped or revoked, it lets no order through, a closing one included, and what you opened stays open on the account. Ask for time that covers the exit as well as the entry, close before it runs out, and tell the parent what you leave open.
- **Ask for the least the task needs, and grant the least:** the fewest markets, the smallest sizes, the shortest time that still covers the exit.
- **Never make up a number.** `status` shows what the account is worth and what a market trades at, before you have any rights, and `--risk` sets the floor for you. If you still cannot work out a limit, ask. Do not propose a placeholder for the person to fix.
- **When unsure, add `--dry-run`** to `order`, `cancel`, `grant` or `revoke`. It shows what would happen and sends nothing. On an order it is also a quote: the price that size would fill at now.
- **An order that rests is not a fill.** Nothing tells you when it fills: look at your position in `status`. Cancel what you no longer want resting.
- **Look when you have something to decide, not in a loop.** Every command makes about a dozen requests at once, and the public RPC soon turns a loop away. To watch a position closely, ask the person for an RPC of their own.

## When a person owns the account

You are the child. The person signs in the Greenlight web app with their own wallet.

1. Make your key once, under a name of your own: `keygen --name scout`. It prints your address.
2. Look before you ask: `status --name scout --parent <their wallet address> --market SOL`. It shows what the account is worth and what SOL trades at. If you were not told their wallet address, ask for it.
3. Propose the limits you need: `propose --name scout --market SOL:0.5:2 --risk 100 --ttl 24h --note "Buy 1.5 SOL in small orders today."` `--risk 100` sets the floor $100 under what the account is worth now, and orders that would take it lower are blocked. It is not a cap on losses: see the rules. The tool also says what your sizes come to in dollars, and refuses limits that could not work. A note is at most 140 characters. Give the person the link it prints. It opens the policy form filled in, and they can change anything before they sign, or close the page.
4. See what you were given: `status --name scout --wait 10m`. It waits until the person has signed, and returns at once if they already have. It may differ from what you proposed.
5. Trade: `order buy SOL 0.5 --name scout`. It fills at once or fails. To close: `order sell SOL 0.5 --reduce-only --name scout`.
6. To leave an order waiting at a price: `order buy SOL 0.5 --limit 148.20 --name scout`. Your policy has to allow it: ask in `propose` with `--resting 2 --order-life 10m`. `cancel <id> --name scout` takes one off the book, and `cancel --all` every one. To take a profit at a price, leave a limit order there with `--reduce-only` rather than watching the price yourself.
7. To ask for a different policy while you have one: `propose` again with the whole policy you now need, whatever changes: other markets, larger or smaller sizes, other floors, more time, resting orders. Give the person the new link and wait the same way. `status --wait` returns when your policy changes, and `"changed": true` says it did. Until then your old limits hold. What they sign replaces the old policy whole.

## When an agent owns the account

**You are the child.** Make your key with `keygen --name <the name you were given>` and report the address it prints. You may say what you think the task needs. The parent decides. Then `status`, then `order`, as above.

**You are the parent.** Your own key owns a funded Phoenix account. Greenlight does not open or fund one.

1. Start the subagent with a name of its own and your wallet's address. Never give it your key, and keep your key file where it cannot read it.
2. When it reports its address, choose its limits yourself and grant them: `grant <its address> --name main --market SOL:0.5:2 --min-free 500 --floor 1000 --ttl 24h`.
3. Give the person you work for the `dashboard` link that `grant` and `list` print. It shows the account, its agents and every order, read-only, and needs no wallet.
4. When the subagent is done, take the rights back: `revoke <its address> --name main`. In a new session, `list --name main` shows what is still open.
5. To stop every agent at once: `stop-all --name main`. One transaction, however many there are. Their policies stay on the account, stopped, and each works again only after you grant it again.
6. Orders an agent has left resting are cancelled by `revoke` and `stop-all` in the same transaction. To take them off the book and leave its rights alone: `cancel --agent <its address> --all --name main`.

## The limits

| Option | Example | Meaning |
| --- | --- | --- |
| `--market` | `SOL:0.5:2` | Market, largest order, largest position, in the market's own unit. Repeat for up to 8 markets |
| `--risk` | `100` | Sets the floor this many USDC under what the account is worth now. It blocks orders that would take the account lower. It closes nothing, so an open position can lose more |
| `--floor` | `1000` | Or name the floor yourself: account value, in USDC, that an order must not go below. Not with `--risk` |
| `--min-free` | `500` | Free collateral, in USDC, that an order must leave behind |
| `--reduce-only` | | The agent may only shrink positions. A market is then written `SOL:0.5` |
| `--ttl` | `24h`, `7d` | How long the policy lasts from the moment it is granted. Once it is over the agent cannot close what it opened |
| `--resting` with `--order-life` | `3`, `10m` | Let the agent leave up to 3 orders resting on the book at once, each for at most 10 minutes (or `2h`). Left out, it may leave none: every order fills at once or fails |
| `--fees` | `0.05` | Make sure the agent has this much SOL for network fees: only what is missing is sent. Left out, an agent with almost none is topped up to 0.005, which pays for hundreds of orders, and one with enough is sent nothing. `0` means never |

## What the commands print

Each example shows the fields that matter. Addresses are shortened here. The tool prints them whole.

**`status --name scout`**, when you have rights:

```json
{
  "ok": true,
  "has_rights": true,
  "message": "You may trade SOL, up to 0.5 per order and 2 in total, for 23 hours 58 minutes more. Your orders are blocked if they would leave less than $500 of free collateral or bring the account below $1,000. The account is worth $1,262.83, with $1,139.29 free. Its open position comes to $273.62, which is 0.22x leverage. SOL is at $182.41. You have 0.005 SOL for network fees.",
  "network": "mainnet",
  "policy": { "markets": [{ "market": "SOL", "max_order": "0.5", "max_position": "2" }], "min_free_collateral": "500", "min_account_value": "1000", "reduce_only": false, "seconds_left": 86280 },
  "account": {
    "value": "1262.83", "free_collateral": "1139.29", "unrealized_pnl": "3.315", "positions_value": "273.615", "leverage": "0.22",
    "positions": [{ "market": "SOL", "side": "long", "size": "1.5", "entry_price": "180.2", "mark_price": "182.41", "value": "273.615", "leverage": "0.22", "unrealized_pnl": "3.315" }]
  },
  "prices": { "SOL": "182.41" }
}
```

A position's `entry_price`, `mark_price` and `unrealized_pnl` say how it is doing, in USDC. They are for the account's whole position in that market, which may be more than you opened.

With `--wait 10m`, `status` waits, for 10 minutes at most, until your rights change: granted, changed, renewed, stopped, revoked or run out. After a `propose` it counts from the proposal, and returns at once if the person has already signed. Otherwise it counts from when it starts. It then prints the same as above, with `"changed": true` or `false`, and the `message` begins by saying which. It asks the chain once every 5 seconds while it waits, so a wait is not a loop.

When you have none, `has_rights` is false and `reason` says why: `no_policy`, `policy_expired`, `policy_stopped` (the owner stopped every agent, and your policy is still there: ask for it to be granted again), `access_revoked` (Greenlight does not hold the account's trading rights now) or `no_phoenix_account`. `account` and `prices` are there all the same. `prices` covers the markets you may trade, and any you name with `--market SOL`.

`leverage` says how large the account's open positions are: what they come to together, `positions_value`, over what the account is worth. `"0.22"` is positions worth 0.22 times the account. A position's own `leverage` is its share of that. Every position on the account counts, whoever opened it, and a short as much as a long.

**`order buy SOL 0.5 --name scout`**, filled:

```json
{
  "ok": true,
  "message": "Bought 0.5 SOL at $182.41. The position is now 0.5 SOL long. The account is worth $1,262.61, with $1,139.21 free.",
  "filled": "0.5",
  "price": "182.41",
  "position": { "market": "SOL", "side": "long", "size": "0.5" },
  "signature": "5SXx…BQzmE"
}
```

**`order buy SOL 0.5 --limit 148.20 --name scout`**, a limit order. What crosses the book fills at once, and the rest waits:

```json
{
  "ok": true,
  "message": "Your buy of 0.5 SOL rests on the book at $148.20 for about 10 minutes at most, until it fills or you cancel it. Its id is 148200-18446744073709551606: `cancel 148200-18446744073709551606` takes it off. Nothing tells you when it fills: `status` shows your position. There is no SOL position. The account is worth $1,262.61, with $1,131.80 free.",
  "filled": "0",
  "limit_price": "148.2",
  "resting": { "id": "148200-18446744073709551606", "size": "0.5", "price": "148.2", "seconds_left": 600 },
  "position": { "market": "SOL", "side": "flat", "size": "0" },
  "signature": "2mRt…v8QnD"
}
```

- **How long it waits:** the longest your policy allows, or less with `--for 90s`. It never outlives your policy. When its time is up it is gone, without a word.
- **What it counts for:** a resting order counts against your position limit as if it had filled, and Phoenix sets margin aside for it. A filled order stays on your list, and keeps counting, until its time is up or you cancel it.
- **`status` lists them** as `"resting_orders"`, each with its `id`, `size`, `price` and `seconds_left`. `"policy"` has `max_resting_orders` and `max_order_minutes`.

**`cancel 148200-18446744073709551606 --name scout`** takes that order off the book and prints it under `"cancelled"`. `cancel --all` takes every one. You can only cancel your own, and you still can after your policy has expired or been stopped.

**`order buy SOL 3 --name scout`**, blocked, exit code 2:

```json
{
  "ok": false,
  "blocked": "order_too_large",
  "message": "3 SOL is over this policy's 0.5 SOL per-order limit.",
  "signature": "3nJw…pY7Lk"
}
```

`blocked` is one of `order_too_large`, `position_too_large`, `market_not_allowed`, `below_min_free_collateral`, `below_account_floor`, `reduce_only`, `policy_expired`, `policy_stopped`, `no_policy`, `access_revoked`, `resting_orders_not_allowed` (your policy lets no order rest) and `too_many_resting_orders`. A blocked order is still sent, on purpose: the failed transaction is the record the parent sees. `--worst-price 185` sets the worst price an order accepts, and `--reduce-only` makes it one that can only shrink a position. When a refusal ends by telling you to send the order again with `--reduce-only`, do: it was a closing order, and those are not held to the floors.

**`grant <agent address> --name main --market SOL:0.5:2 --min-free 500 --floor 1000 --ttl 24h`**:

```json
{
  "ok": true,
  "message": "Agent 4MMd…fTtM may now trade SOL, up to 0.5 per order and 2 in total, for 1 day. Its orders are blocked if they would leave less than $500 of free collateral or bring the account below $1,000. It cannot withdraw. 0.005 SOL was sent to it for network fees. SOL is at $182.41, so that is about $91.20 per order and $364.82 in total.",
  "replaces_existing": false,
  "takes_trading_rights": true,
  "signature": "4q2F…i5DaM"
}
```

Granting again to the same agent replaces its policy, and sends it SOL again only if it is short. Read the `message` of a grant to the end: if the account's trading rights were not with Greenlight, the grant brings them back, and it says which older policies can trade again because of that.

**`list --name main`**:

```json
{
  "ok": true,
  "message": "2 policies on this account: 1 can trade, 1 expired.",
  "access_enabled": true,
  "policies": [{ "agent": "4MMd…fTtM", "can_trade": true, "stopped": false, "markets": [{ "market": "SOL", "max_order": "0.5", "max_position": "2" }], "seconds_left": 86100 }]
}
```

**`revoke <agent address> --name main`** closes that agent's policy. Its rights end with that transaction, and no later grant brings them back.

**`stop-all --name main`** stops every agent that can trade and prints their addresses as `"stopped"`. It closes no policy: `list` then shows each with `"stopped": true`, and a new `grant` to an agent lets that one trade again. Nothing else does.

**`keygen --name scout`** prints `"address"` and whether the key was `"created"` now or was already there.

**`propose`** prints the `"link"`, and what you asked for as `"proposed"`, with the floor it worked out and each size in dollars. `"fees"` says what SOL the grant would bring you. You need not ask for any: an agent that is nearly out is topped up when the person signs. Limits that would block every order are refused with `"error": "limits_block_everything"`, and the `message` says what to change.

## Other things to know

- **A wallet that is not a key file:** `grant`, `revoke`, `stop-all`, `order` and `cancel` take `--unsigned --wallet <address>`. They then print the transaction in base64 for that wallet to sign and send within about a minute.
- **A key file from somewhere else:** `--key <path>` in place of `--name`.
- **The parent is remembered:** after `status` or `propose` with `--parent`, later commands under the same `--name` do not need it again.
- **No SOL for fees:** `order` says so and sends nothing. Ask the parent to send a little to your address. Every order you send costs about 0.000005 SOL, a blocked one too.
- **No price history:** the tool gives what a market trades at now and nothing older. For anything older use another source, and say which.
- **An RPC that refuses:** `rpc_refused` means the RPC's key is wrong, or works only from certain addresses or websites. Trying again changes nothing: ask the person for one that works from this machine.
- **A sandbox may refuse the tool.** It needs the network, and it keeps your key in `~/.greenlight`. If a command fails with `key_folder_refused` or `no_network`, ask the person to allow it. Do not keep the key somewhere else to get round it.
- **Errors** look like `{"ok": false, "error": "no_network", "message": "…"}` with exit code 1. The `message` says what to do.
