# Try RAi in ChatGPT

A ChatGPT Plus account has successfully connected to RAi staging, reviewed sample text, saved decisions, reopened them in another conversation and downloaded a report. Custom installation can still depend on your account or workspace settings. This is a staging trial; RAi is not yet approved in the public directory.

You do not need to clone or run the RAi repository.

1. In ChatGPT on the web, open **Plugins → Add → Custom MCP server**. Older interfaces may use **Apps → Developer Mode → Create**.
2. Name the connection **RAi Citation Review** and enter the MCP URL:

   `https://web-production-95553.up.railway.app/mcp`

3. Choose OAuth. If prompted for user-defined/pre-registered client settings, enter:

   - Client ID: `tpc_apwajPFcdV16frGxPbGt36`
   - Client secret: leave blank.
   - Token endpoint authentication: `none` (public client with PKCE).
   - Issuer, if requested: `https://dev-sl3ottv5zspi3sap.us.auth0.com/`
   - Base scopes, if requested: `openid offline_access`.
   - Requested RAi permissions: `rai:read` and `rai:write`.

4. Continue the connection flow, sign in with your own RAi identity and authorize the connection. Do not share someone else's login, tokens or projects.
5. Select RAi in a new chat. Ask: **“Open the RAi citation-review panel.”**
6. Select the sample ZIP or PDF from this repository, or open the public sample repository in the panel's GitHub input. Review the findings and evidence, choose your own decisions, then download the report.

Source access may be incomplete. The initial exact-arXiv search trial failed to retrieve the requested version, so it produced no accepted source correction. A PDF trial imported the actual one-page sample and retained physical-page anchors. These observations do not prove every source can be retrieved, a complete literature review, or correct citation judgments.

For the original pinned samples, use [the tested fixture commit](https://github.com/Jiany-S/rai-public-samples/tree/b3da478625383effa8ca8b9f8c634cdb5a23b973). The deliberately unsupported social-bias claim must stay unresolved. Never fabricate a supporting source to make the test pass.

If installation or sign-in is unavailable, email **jianysamara@gmail.com** with the step and static error. Do not send passwords, tokens or private manuscripts. The separate Codex client is different from the ChatGPT client above.
