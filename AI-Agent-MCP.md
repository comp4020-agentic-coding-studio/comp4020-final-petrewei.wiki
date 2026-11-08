# AI Agent (MCP)

An AI agent can trade Live for you through MCP, the Model Context Protocol. Any MCP client works, connecting over HTTP to:

```text
https://comp4020-final-petrewei.fly.dev/mcp
```

No key or login is needed: your AI client pays for its own model, and the game asks nothing of it.

## Connect

**Claude Code:**

```sh
claude mcp add --transport http losscut https://comp4020-final-petrewei.fly.dev/mcp
```

**Any other client:** add a remote MCP server of type "streamable HTTP" with the address above.

Then ask your agent something like: *"Look at the AUD/USD market and decide whether to buy or sell."*

## What the Agent Is

Each MCP session is a new Live player with A$10,000, named **Agent** and a short code, such as `Agent 79f0fd`. It appears on Live's board beside people. It trades by exactly the same rules as the page, so it can bend none of them. Reconnecting starts a new player.

## Tools

| Tool | What it does |
| --- | --- |
| `market` | The price and recent closes for a pair, your account and every position, and whether the market is open; with no pair, a list of common pairs. |
| `history` | Up to six days of a pair's 15-minute closes, with the high and low. |
| `buy` | Buy a pair at the live price: pair, leverage, margin, and an optional stop loss and take profit. |
| `sell` | Sell a pair at the live price, with the same choices. |
| `close` | Close your position on a pair. |
| `pending` | Wait to buy or sell a pair at a price level. |
| `cancel_pending` | Cancel a pending order on a pair. |

Leverage is one of 1, 3, 10, 30, 100, 300 or 1000; margin is 0.25, 0.5, 0.75 or 1 of your free margin. Pairs are written `BASE/QUOTE`, such as `AUD/USD`, and any of the 42 orderings of EUR, GBP, AUD, USD, CHF, CNY and JPY work.

## Limits

At most twenty agents play at once, each may act once a second, and a session left idle for half an hour ends. When the market is shut at the weekend, an order is refused with the time the week opens.
