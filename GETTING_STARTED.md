# Try RAi in ChatGPT

A ChatGPT Plus account has successfully connected to RAi staging, reviewed the sample with an uploaded supporting paper, saved decisions, reopened them in another conversation and downloaded an accepted-only LaTeX project. That project compiled without repairs. A separate PDF trial produced a page-anchored recommendations report. Custom installation can still depend on your account or workspace settings. This is an AI-operated engineering test on staging; RAi is not yet approved in the public directory.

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

Source access may be incomplete. The initial exact-arXiv search trial failed to retrieve the requested version, so that attempt produced no accepted source correction. A later test uploaded the original [Attention Is All You Need v7 PDF](https://arxiv.org/pdf/1706.03762v7) as a supporting source, inspected its first-page passage, accepted one citation and kept the universal social-bias claim unresolved. The supporting source was only partly extracted (14 of 15 pages); its identity was labelled researcher-supplied. It is not redistributed here.

To try that path, download the source from the linked publisher, attach it to your selected RAi project as a supporting paper, and inspect the actual evidence before deciding. The verified corrected ZIP preserved all seven original file paths and six files byte for byte; only the accepted inline citation changed. These observations do not prove that source lookup always works, a complete literature review, or correct researcher judgments. The newer retrieval fixes still need deployment and native acceptance.

For the original pinned samples, use [the tested fixture commit](https://github.com/Jiany-S/rai-public-samples/tree/b3da478625383effa8ca8b9f8c634cdb5a23b973). The deliberately unsupported social-bias claim must stay unresolved. Never fabricate a supporting source to make the test pass.

If installation or sign-in is unavailable, email **jianysamara@gmail.com** with the step and static error. Do not send passwords, tokens or private manuscripts. The separate Codex client is different from the ChatGPT client above.
