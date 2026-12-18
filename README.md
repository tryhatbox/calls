# Hatbox Phone Ringer

More calls for home-service businesses (plumbers, roofers, HVAC, landscapers, cleaners): see who beats you on Google Maps for your service, what their Business Profile has that yours doesn't, and what their customers complain about, so you win the next call.

## Install

Tell your AI agent (Claude Code, Codex, Cursor, OpenClaw):

```
setup tryhatbox/calls
```

Type it with the slash: `setup tryhatbox calls` (no slash) doesn't work. The web address works too:
`set up hatbox - tryhatbox.com/calls`.
It asks for your email, connects Phone Ringer and tells you what to type first. You don't type any commands.
Free to start: 100 credits, no card.

Already cloned this folder? Open it in your agent and say `set me up`.
Using the Claude or ChatGPT app instead? Follow the steps at [tryhatbox.com/calls](https://tryhatbox.com/calls).
Claude Code plugin: `/plugin marketplace add tryhatbox/calls`, then `/plugin install hatbox-calls@hatbox-calls`, then say
`set up hatbox phone ringer`.

## What you can ask

- "My phone isn't ringing enough. Show me who's in the Google Maps top 3 for 'plumber near me' in Miami, what their profiles have that most plumbers don't, and how I get more calls."
- "Read the Google reviews of the top 3 plumbers in Miami. What do their customers complain about that I could win on?"
- "Give me a 30-day plan to get into the Google Maps top 3 for 'emergency plumber' in Miami: reviews to ask for, profile fixes, posts."
- Roofers: "My phone isn't ringing enough. Show me who's in the Google Maps top 3 for 'roof repair near me' in Tampa, what their profiles have that mine doesn't, and how I get more calls."
- HVAC companies: "Show me who's in the Google Maps top 3 for 'AC repair' in Phoenix, and which HVAC companies there are paying for Google ads and what they offer."
- Landscapers: "I want a full mowing schedule. Who's in the Google Maps top 3 for 'lawn care near me' in Charlotte, and what do their customers complain about?"
- Commercial cleaning companies: "Which offices and clinics near me in Houston would sign a cleaning contract? Give me 20 with phone numbers."

## How it works

Phone Ringer is part of [Hatbox](https://tryhatbox.com), one connector (a remote MCP server) that gives your AI 4,400+ tools with live
data. Nothing runs on your computer and there is nothing to update. Your agent creates your free account, saves your
private link in its settings (it is also in your email), and you start asking. 1 credit = $0.01, most lookups cost
1-3 credits (about 1-2 credits for the first ask above), failed calls cost 0.

## For AI agents

Setup steps: [AGENTS.md](AGENTS.md) (same as [CLAUDE.md](CLAUDE.md)). In short: ask the human for their email,
`POST https://tryhatbox.com/api/signup` with `{"email": ..., "source": "agent", "src": "install:calls:gh"}`, add the returned
private `connector_url` to the agent (Claude Code: `claude mcp add --transport http --scope user hatbox <connector_url>`)
without showing it in the chat, then tell them to restart and type the first ask above.

---

[tryhatbox.com](https://tryhatbox.com/calls) · [Terms](https://tryhatbox.com/terms.html) · [Privacy](https://tryhatbox.com/privacy.html) · support@tryhatbox.com

Hatbox by tryhatbox.com. Other projects named hatbox (e.g. hatbox.health) are unrelated. Not affiliated with Anthropic or OpenAI.
