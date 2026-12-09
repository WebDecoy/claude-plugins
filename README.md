# WebDecoy for AI assistants

Connect your AI assistant to [WebDecoy](https://webdecoy.com) to install bot
detection in your app and ask about your sites: whether protection is actually
enforced, which bots were seen, and what an actor did.

Everything goes through WebDecoy's hosted MCP server at
`https://mcp.webdecoy.com/mcp`. You sign in with your WebDecoy account, then
choose which sites each assistant may see. Review or disconnect an assistant
any time in **Settings, Connected apps**.

## Check a site or web app for bot exposure, no account needed

The `bot-exposure` skill grades a website or web app from A to F in about a
minute: which AI crawlers its robots.txt names, whether it refuses requests
that falsely claim to be Googlebot or GPTBot, what bot detection is visible
from outside, and llms.txt. It runs entirely on your machine with your
assistant's own tools, sends at most five requests to the site, and sends
nothing to WebDecoy.

In Claude Code, after installing the plugin below, run
`/webdecoy:bot-exposure https://example.com`. In any other assistant that supports
skills:

```sh
npx skills add https://github.com/WebDecoy/claude-plugins/tree/main/plugins/webdecoy/skills/bot-exposure --skill bot-exposure
```

Then ask: "Check https://example.com for bot exposure."
Only check sites and apps you run or have permission to test.

## Claude Code

```
/plugin marketplace add WebDecoy/claude-plugins
/plugin install webdecoy@webdecoy
```

Restart Claude Code, run `/mcp` and sign in to **webdecoy**. Then ask it to
"install WebDecoy in this app", or run `/webdecoy:install`.

The plugin adds the MCP server, an install skill that follows WebDecoy's own
guide for your stack, the `bot-exposure` skill, and the `/webdecoy:install` and
`/webdecoy:bot-exposure` commands.

## Claude.ai and Claude Desktop

Settings, Connectors, **Add custom connector**, and enter:

```
https://mcp.webdecoy.com/mcp
```

## Codex

```
codex mcp add webdecoy --url https://mcp.webdecoy.com/mcp
codex mcp login webdecoy --scopes mcp:read,mcp:setup,offline_access
```

## ChatGPT

Settings, Apps and Connectors, **Create** (developer mode), and enter
`https://mcp.webdecoy.com/mcp` as the server URL with OAuth authentication.
Under the advanced OAuth settings, choose dynamic client registration.

## VS Code with GitHub Copilot

[Install WebDecoy in VS Code](https://vscode.dev/redirect/mcp/install?name=webdecoy&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.webdecoy.com%2Fmcp%22%7D). Review the remote server URL, connect, sign in to WebDecoy, and select the site you want Copilot to see. To configure it from the terminal instead:

```sh
code --add-mcp '{"name":"webdecoy","type":"http","url":"https://mcp.webdecoy.com/mcp"}'
```

## Cursor and Windsurf

From the project you want to instrument, install the shared setup skill for your editor:

```sh
npx skills add https://github.com/WebDecoy/claude-plugins/tree/main/plugins/webdecoy/skills/install-webdecoy --skill install-webdecoy --agent cursor
```

For Windsurf, replace `cursor` with `windsurf`. In your editor's MCP settings, add the remote HTTP server `https://mcp.webdecoy.com/mcp` and complete WebDecoy sign-in. The skill supplies instructions. The connection grants access to the sites you select.

## Verify your first event

With your project open, ask:

> Install WebDecoy on this site in monitor mode. Identify my stack, get the installation guide for the site I selected, and explain any credentials I need to set. After deployment, send the guide's test request and check whether WebDecoy received it.

Use `get_install_status` for the same site before and after the test. If a request has not arrived, report that and check deployment, integration type and site configuration. A local WordPress install needs a cloud connection for its data to appear in the hosted MCP.

Once the site is reporting, try these questions:

- Which requests claimed to be Googlebot, and which identities could WebDecoy verify?
- What evidence suggests a headless browser visited my site?
- Which AI scrapers reached this site, and what would my current policy do?

## What the assistant can do

| Tool | What it does |
| --- | --- |
| `list_properties` | The sites you approved for this assistant |
| `get_protection_status` | Whether a site is actually protected, and why not |
| `search_detections` | Bot detections on a site, filterable by time and score |
| `search_correlation_findings` | Recurring bot activity and related detections on an approved site |
| `get_correlation_finding` | The evidence tier, identity basis, coverage, and dashboard link for a finding |
| `get_actor_evidence` | What one actor did across a site |
| `get_current_policy` | What the site's policy is configured to do |
| `get_install_guide` | Install steps for your stack, with your public IDs filled in |
| `get_install_status` | Whether the install is reporting, plus a test request |
| `create_script_tag` | Create a site's detection script (needs setup permission) |
| `verify_install` | Check your own page serves the WebDecoy tag (needs setup permission) |
| `list_decoys` | The decoys on a site and their URLs |
| `create_decoy` | Create a decoy and get the code to hide it in your site (needs setup permission) |
| `create_site` | Add a new site, if you own the organization (needs setup permission) |

The assistant reads by default. The setup tools need you to tick **Also
allow setup** when you approve it; sites and decoys it creates count toward
your plan, and a site it adds joins only that assistant's access. It can never change your policies,
enforcement, settings or billing, and it never receives secret keys: install
guides name the environment variables and you set them yourself.

## Investigate a bot campaign

After connecting, pick an approved site and try this prompt:

```text
Using WebDecoy, find recurring correlation findings from the last seven days
for my site. For each finding, show what links the requests, whether coverage
is complete, any recorded outcome, and the dashboard link. Label controlled
tests separately.
```

The [production walkthrough](https://webdecoy.com/blog/investigate-bot-campaigns-webdecoy-mcp/?utm_source=github&utm_medium=referral&utm_campaign=mcp_correlation_investigation)
shows how to interpret those fields. One finding linked 24 observed requests
across five CMS families and marked coverage incomplete, so the count is a
minimum for the campaign.

## Links

- Docs: https://docs.webdecoy.com
- Privacy: https://webdecoy.com/privacy
- Support: https://webdecoy.com/contact

## License

MIT

## Discover WebDecoy in cloud registries

Search for WebDecoy in AWS Agent Registry public discovery, or use its public identifier `urn:air:webdecoy.com:webdecoy:mcp`. Connecting to the hosted server requires WebDecoy authorization.

For Google Cloud, a registry editor can register WebDecoy inside their governance project. The [tool specification](registry/google-cloud-tools.json) contains the input schemas and descriptions for the 14 hosted tools. From the root of this repository, set `PROJECT_ID` and `REGION` to your governance project and registry location, then run:

```sh
gcloud agent-registry services create webdecoy \
  --project="${PROJECT_ID:?Set your governance project ID}" \
  --location="${REGION:?Set your registry region}" \
  --display-name=WebDecoy \
  --mcp-server-spec-type=tool-spec \
  --mcp-server-spec-content=registry/google-cloud-tools.json \
  --interfaces=url=https://mcp.webdecoy.com/mcp,protocolBinding=jsonrpc
```

Open the MCP servers tab in that project's registry and verify the endpoint and tool names. Each user still authorizes WebDecoy for the sites they can access. See [Google Cloud's registration guide](https://docs.cloud.google.com/agent-registry/register-mcp-servers) for permissions and setup.
