<a href="https://yellow-water-08d0f590f.5.azurestaticapps.net/tools">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img alt="Rock Automaton · Ethan C — AI Engineering, Azure Automation &amp; Open-Source DevOps" src="./assets/banner-dark.svg" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://yellow-water-08d0f590f.5.azurestaticapps.net/tools">Demos &amp; DevOps Tools</a> &nbsp;·&nbsp;
  <a href="https://yellow-water-08d0f590f.5.azurestaticapps.net/tools#mcp">Entra MCP Demo</a> &nbsp;·&nbsp;
  <a href="https://yellow-water-08d0f590f.5.azurestaticapps.net/tools#alerts">Alerting Matrix</a> &nbsp;·&nbsp;
  <a href="https://yellow-water-08d0f590f.5.azurestaticapps.net/tools#jwt">JWT Inspector</a> &nbsp;·&nbsp;
  <a href="https://yellow-water-08d0f590f.5.azurestaticapps.net/tools#tokens">Token Cost</a>
</p>

Cloud, AI, and DevOps engineer working with Microsoft Azure, Python, Go, C#/.NET, TypeScript, Bicep, and Terraform. Sharing open-source starter templates, zero-dependency CLI utilities, and interactive browser tools.

### Open-Source Starter Kits

| Repository | Stack | What It Ships | Live Demo |
| --- | --- | --- | --- |
| [`azure-alerts-bicep-kit`](https://github.com/RockAutomaton/azure-alerts-bicep-kit) | Bicep | 17 modular Azure Monitor templates (Container Apps, Service Bus DLQ, SQL, Key Vault, AKS, Log Analytics KQL, Action Groups, workbooks) | [tools#alerts](https://yellow-water-08d0f590f.5.azurestaticapps.net/tools#alerts) |
| [`azure-entra-fastmcp-starter`](https://github.com/RockAutomaton/azure-entra-fastmcp-starter) | Python · FastMCP | Containerised FastMCP server with pure-ASGI Entra ID JWT validation, structured JSON audit logging, `/healthz`, `uv`/`ruff`/`ty`, and ACA Bicep | [tools#mcp](https://yellow-water-08d0f590f.5.azurestaticapps.net/tools#mcp) |
| [`azure-entra-mcp-dotnet-starter`](https://github.com/RockAutomaton/azure-entra-mcp-dotnet-starter) | C#/.NET | ASP.NET Core MCP server with Entra ID `JwtBearer` auth, scope/role authorization, call-tool audit filter, and ACA Bicep | [tools#mcp](https://yellow-water-08d0f590f.5.azurestaticapps.net/tools#mcp) |

### Polyglot CLI Tools

| Repository | Language | What It Does | Browser Tool |
| --- | --- | --- | --- |
| [`entra-jwt-inspect`](https://github.com/RockAutomaton/entra-jwt-inspect) | Go | Offline Entra ID JWT decoder (`tid`, `oid`, `scp`, `roles`, expiry, `--require-scope`) | [tools#jwt](https://yellow-water-08d0f590f.5.azurestaticapps.net/tools#jwt) |
| [`azure-caf-namer`](https://github.com/RockAutomaton/azure-caf-namer) | C#/.NET | Microsoft CAF resource naming across 12 types (`table`, `json`, Bicep `var` block) | [tools#caf](https://yellow-water-08d0f590f.5.azurestaticapps.net/tools#caf) |
| [`ncrontab-explain`](https://github.com/RockAutomaton/ncrontab-explain) | Python · `uv` | Explain 5-field cron & 6-field Azure Functions NCRONTAB in UTC + `Europe/London` | [tools#cron](https://yellow-water-08d0f590f.5.azurestaticapps.net/tools#cron) |
| [`llm-token-cost`](https://github.com/RockAutomaton/llm-token-cost) | TypeScript | Estimate LLM tokens, context-window %, and scaling API call costs across models | [tools#tokens](https://yellow-water-08d0f590f.5.azurestaticapps.net/tools#tokens) |

---

All starter kits and CLI utilities are MIT-licensed and built for clean, reproducible Azure and DevOps workflows.
