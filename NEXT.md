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

On 2026-11-28 the sign-in went live (pull request #38 merged): WorkOS (A Rough Idea's Project, Production, the projectregister.thomasjmcleish.com app) with the registry's return address added, the MCP site's `WORKOS_*` and `ALLOWED_EMAILS` set, the demo registered as a public client (`MCP_OAUTH_CLIENT_ID`), and `CHAT_SESSION_SECRET` set. TJ signed in on the demo and it answered with a list of models. The Vercel sites were renamed the same day to `openrouter-registry-mcp` and `openrouter-registry-demo` (their addresses unchanged), and the shared OpenRouter key to `aroughidea-openrouter-registry-prod`. Also on 2026-11-28, the demo was fitted to a phone (#39) and given a default answer length of 4,096 tokens with a working per-message size check (#40); both merged.

On 2026-11-29 pull request #36 was rebased onto all of that. It adds GitHub sign-in to `/admin`, beside the password form, and renames the demo to Registry Chat at `/chat`, with `/demo` 308-redirecting there. The chat's sign-in now returns visitors to `/chat`; its registered return address (`/api/sign-in/callback`) is unchanged, so the demo's client registration and WorkOS need nothing.

## Next step

TJ reviews and merges pull request #36. GitHub sign-in stays off until `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET` and `GITHUB_ADMIN_LOGINS` are all set on `openrouter-registry-demo` (a GitHub OAuth app, callback `https://openrouter-registry.aroughidea.com/api/admin/oauth/github/callback`); the rename works without them.

## After that

- Split the shared OpenRouter key: `aroughidea-openrouter-registry-mcp-prod` for the MCP server, `aroughidea-openrouter-registry-demo-prod` for the demo's chat.
- Check the admin page's list of registered clients for service clients registered by others before 2026-11-27; they keep working until revoked.
- Check the changelog and README still match the code.
- Local dev cannot reach the database: `apps/mcp/.env.local` holds a `neondb_owner` password Neon now refuses (seen 2026-11-29; production is fine). It needs a current connection string; never rotate the role to get one, since other things share it.

## Blocked or waiting

- The MCP server's own WorkOS application (made 2026-11-29): waiting on TJ's key in `apps/mcp/.env.workos-key`, then two Vercel settings and a redeploy.
- Pull request #36: waiting on TJ's review and merge.

## Open questions

- Should Agent Design Studio's service client keep calling `semantic_search` (it spends a little, per search), or move to a person's sign-in?
