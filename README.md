# Greenlight

Give an agent your Phoenix account without giving it the power to wreck it.

Greenlight is a Solana program that holds the trading rights to a trader's [Phoenix](https://phoenix.trade) perps account. An AI agent can then trade on that account, but only inside a policy the owner sets: which markets, how large, until when, and how low the account may go. Every order is followed by a margin check on chain, and an order that breaks a rule is reverted. The agent can never withdraw, and the owner can end any agent's rights at any time.

This repo holds the Greenlight skill: what an agent is given so that it can ask for those rights, trade inside them, and give them to another agent.

## Where it stands

Greenlight is an entry for the Solana Foundation's Perps and Prediction Markets hackathon, December 2026. It is on Solana mainnet as `GrEeNoD9qZvce32WPwEUGT5M8YSrn7pG5gKRcNCdMcJW`, and the website where an owner signs a policy and watches their agents is [greenlight.bot](https://www.greenlight.bot). It is new, so start with small amounts.

## Install

```bash
npx skills add greenlight-solana/skill
```

That is the [`skills`](https://skills.sh) installer. It puts the skill where Claude Code, Codex, Cursor and other agents look for skills. The installer asks for Node 22.20 or newer. The skill itself needs Node 20.

Or copy the folder by hand. It is two files, and nothing in it needs an install:

| Agent | Copy `skills/greenlight/` to |
| --- | --- |
| Claude Code | `~/.claude/skills/greenlight/`, or `.claude/skills/greenlight/` in a project |
| Codex | `~/.agents/skills/greenlight/`, or `.agents/skills/greenlight/` in a repository |
| Any other agent with a terminal | Anywhere it can read. Tell it to read `SKILL.md` and run the file beside it |

## What it needs

- **Node 20 or newer,** and nothing else. The tool is one file with everything it uses inside it.
- **The network,** to reach a Solana RPC. Set `GREENLIGHT_RPC_URL`, or put the address in the file `~/.greenlight/rpc-url`, on one line: the agent then never has to be given it. Without either, the public mainnet RPC is used, which is enough for a few orders and not for an agent that watches a position.
- **A folder that lasts,** for the agent's own key: `~/.greenlight`.

An agent with no machine of yours to run on, such as a chat in a browser or on a phone, cannot use it.

Some agents run commands in a sandbox that blocks the network and writing outside the project. Codex does. The tool then answers `no_network` or `key_folder_refused`, and the skill tells the agent to ask you. In Codex, you allow both in `~/.codex/config.toml`:

```toml
[sandbox_workspace_write]
network_access = true
writable_roots = ["/Users/you/.greenlight"]
```

That opens the network to every command Codex runs, not only this tool's, so decide with that in mind.

## What an agent does with it

| Command | Who runs it | What it does |
| --- | --- | --- |
| `keygen` | Any agent | Makes the agent's own key, once, and prints its address. Never the key |
| `propose` | An agent working for a person | Prints a link that opens the policy form, filled in with the limits it asks for. The person changes what they like and signs with their own wallet |
| `status` | An agent that was given rights | Its limits, how long they last, and the account's worth, positions and leverage. With `--wait`, it waits until the person signs a proposal or the policy changes in any other way |
| `order` | An agent that was given rights | A market order through its policy. It fills, or it is blocked and says why. With `--limit`, an order that waits on the book at a price, if the policy lets orders rest |
| `cancel` | An agent with orders resting, or the account's owner | Takes resting orders off the book |
| `grant`, `revoke`, `stop-all`, `list` | An agent that owns an account | Gives another agent rights, takes them back from one, stops every agent at once, and shows every policy on the account |

[`skills/greenlight/SKILL.md`](skills/greenlight/SKILL.md) is the page the agent reads: the rules it follows, and every command with what it prints.

## What to know before you use it

- **On mainnet it is real money.** Everything the tool prints says which network it is on.
- **The limits are enforced on chain, not by this skill.** An agent that ignores every instruction here still cannot go past its policy, and it can never withdraw.
- **A limit blocks orders. It does not close positions.** The minimum account value is checked after each order and at no other time, so a position that is already open can take the account lower. And once a policy has expired or been stopped, its agent can no longer close what it opened: the position stays on your account for you to close.
- **The agent holds its own key, never yours.** It keeps it in `~/.greenlight`, and the tool never prints it.
- **A blocked order is still sent, on purpose.** The failed transaction costs a fraction of a cent, and it is the record the account's owner sees.
- **The tool can be read.** `greenlight.mjs` is the tool's own code and the packages it uses, put into one file. It is not minified.

## Changes

The files here are built in the project's own repo and published from it. A change made here is overwritten by the next publish, so please open an issue rather than a pull request.

## Licence

MIT: see [`LICENSE`](LICENSE). `greenlight.mjs` also holds code from other packages. Their notices are at the end of that file.
