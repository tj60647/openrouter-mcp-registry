# Next

Updated: 2026-11-29

## Where it stands

An MCP server that gives coding assistants one current list of OpenRouter models, with alias resolution and validation, plus a reference web app with a chat demo and an admin page. It answers at https://openrouter-registry.aroughidea.com/ (the docs and demo) and https://openrouter-registry-mcp.aroughidea.com/ (the MCP server).

On 2026-11-27 TJ asked for sign-in: "The demo should require workos, correct? Perhaps the mcp as well? The demo should register like any other client", with a list of addresses he keeps, and any model for those signed in. Built on `claude/graphwise-pr2-review-publish-gbkfax`:
- The MCP server's authorization endpoint sends a person to WorkOS AuthKit and issues a code only for a verified address on `ALLOWED_EMAILS`; every token carries the person and is checked against the list on each use.
- The chat lives in the demo, which owns its model (TJ: "rework 38 so the demo owns its model"): it runs on the web site's own OpenRouter key and calls the registry's tools through `/api/mcp` with the visitor's token. The MCP server's own `/api/chat` is removed, so its key pays only for sync and embeddings.
- Registering a service client needs `OAUTH_REGISTRATION_ACCESS_TOKEN`; interactive clients may still register, since they must sign in.
- The web demo is an ordinary public client of the MCP server: the visitor signs in through it, and each message goes with the visitor's own token.
The same day, sign-up was briefly closed (`OAUTH_DISABLE_REGISTRATION=true`) and reopened at TJ's word.

On 2026-11-28 the sign-in went live (pull request #38 merged): WorkOS (A Rough Idea's Project, Production, the projectregister.thomasjmcleish.com app) with the registry's return address added, the MCP site's `WORKOS_*` and `ALLOWED_EMAILS` set, the demo registered as a public client (`MCP_OAUTH_CLIENT_ID`), and `CHAT_SESSION_SECRET` set. TJ signed in on the demo and it answered with a list of models. The Vercel sites were renamed the same day to `openrouter-registry-mcp` and `openrouter-registry-demo` (their addresses unchanged), and the shared OpenRouter key to `aroughidea-openrouter-registry-prod`.

On 2026-11-29 the OpenRouter Registry got its own WorkOS application (TJ: "Give the open router registry its own workOS sign-in"), so the Project Register's WorkOS settings no longer reach it: `openrouter-registry-mcp.aroughidea.com` in A Rough Idea's Project, Production, client `client_01M8M7HNJY5EWK7A8KNVSBXVV6`, with the MCP server's callback as its one return address. TJ made its key (`aroughidea-openrouter-registry-mcp-prod`, his copy in the git-ignored `apps/mcp/.env.workos-key`); the MCP server's `WORKOS_CLIENT_ID` and `WORKOS_API_KEY` were switched together on Vercel (Production) and the MCP server republished at 18:31 UTC. Checked from outside (Registry Chat's sign-in now reaches WorkOS under the new application) and by TJ's own sign-in on Registry Chat. The MCP server's return address is off the Project Register's application, and the old shared key there, `openrouter-registry-mcp`, was expired at TJ's yes (19:05 UTC). This was done from a session in aroughidea-access; its notes are in this repository's memory folder.

## Next step

The demo fitted to a phone (TJ, 2026-11-28: "The demo needs reworked for mobile"), on `claude/graphwise-pr2-review-publish-gbkfax`: TJ looks at it on his phone, then it is merged.

## After that

- Split the shared OpenRouter key: `aroughidea-openrouter-registry-mcp-prod` for the MCP server, `aroughidea-openrouter-registry-demo-prod` for the demo's chat.
- Pull request #36 (GitHub sign-in for `/admin`, and the demo renamed to Registry Chat) touches the demo page and needs rebasing onto this work.
- Check the admin page's list of registered clients for service clients registered by others before 2026-11-27; they keep working until revoked.
- Check the changelog and README still match the code.

## Blocked or waiting

- None. (The demo's default answer length of 4,096 tokens and its per-message size check, `claude/demo-answer-length`, were merged as pull request #40.)

## Open questions

- Should Agent Design Studio's service client keep calling `semantic_search` (it spends a little, per search), or move to a person's sign-in?
