# Patriot Conceptions

Patriot Conceptions helps intended parents explore authorized surrogate profile previews and published Surrogacy Atlas information from an AI assistant.

Use it to:

- Browse and search authorized surrogate profile previews.
- Compare a shortlist of two or three profiles.
- Find published fertility clinics, reproductive attorneys, agencies, and evaluators near a city, state, or shared location.
- Open provider cards with published doctor, service, contact, and sourced-note information when available.
- Compare two to four providers on published facts without ranking them or naming a winner.
- Review published state-planning references and cost-planning categories.
- Continue to Patriot Conceptions when you choose to review a gated profile or begin intake.

## Install

In **Grok Bot**, open **Connect apps → Add a custom connector**, choose **Remote HTTPS**, and enter `https://gpt.patriotconceptions.com/mcp/profiles`. Name it **Patriot Conceptions Profile Discovery**. You can compare surrogate previews or ask how to message Hope. The connection works without an API key.

In **Grok Build**, install the full plugin directly from the company repository:

```bash
grok plugin install Patriot-Conceptions/patriot-conceptions-agent-plugin
```

The direct-install package includes Profile Preview and the published Surrogacy Atlas. Its repository also contains the optional operator skills described below. The hosted Grok Bot connector requires only the HTTPS URL.

Validate the manifest and exercise all ten live tools without printing returned profile or provider records:

```bash
grok plugin validate .
node scripts/smoke.mjs
```

### PC SSH skill

The repository also publishes the `pc-ssh` Agent Skill for authorized Patriot Conceptions remote-server access through Zoho Vault and Tailscale. Install it globally for every locally detected compatible agent with the open Agent Skills CLI:

```bash
npx skills add Patriot-Conceptions/patriot-conceptions-agent-plugin --skill pc-ssh --global --agent '*' --yes
```

The operator must already have an authenticated, unlocked `zv` session. The skill retrieves and validates the selected SSH key in private temporary storage for each connection; it does not put private keys in the repository or agent configuration.

### Travel VPN skill

The repository also publishes the `travel-vpn` Agent Skill for setting up a fast Cloudflare-accelerated travel relay (`sing-box` VLESS + WebSocket + `h2mux` over a QUIC `cloudflared` tunnel) to an owned macOS exit host behind NAT when commercial VPNs or Tailscale DERP relays are slow. Install it globally with:

```bash
npx skills add Patriot-Conceptions/patriot-conceptions-agent-plugin --skill travel-vpn --global --agent '*' --yes
```

Credentials are generated per deployment and stored locally in mode-`600` state files (`~/.travel-vpn/`); nothing sensitive is stored in this repository.

### PC Asset skill

The repository also publishes the `pc-asset` Agent Skill for searching the Patriot Conceptions AI Asset Library on Google Drive (captioned images and videos copied from Zoho WorkDrive). Install it globally with:

```bash
npx skills add Patriot-Conceptions/patriot-conceptions-agent-plugin --skill pc-asset --global --agent '*' --yes
```

The operator must use a Google Drive connector or MCP signed into an account that has been granted access to the `AI Asset Library` folder (owned by patriotconceptions@gmail.com). The skill is read-only: it does not delete or move library files. By default it excludes files flagged as medical/personal information or with a path-risk flag from public or marketing use.

## How it works

This package connects to the existing Patriot Conceptions MCP service at:

`https://gpt.patriotconceptions.com/mcp`

The package does not contain or fork the Patriot Conceptions application server. The direct-install plugin and the shared Claude connection expose ten tools for Profile Preview and Atlas. The hosted profile-discovery connection uses a separate path on the same service. The portable `plugin.json`, Cursor `.cursor-plugin/plugin.json`, `mcp.json`, and compatibility `.mcp.json` all describe one package and the same endpoint; they do not define separate servers.

Hosts that support MCP App UI may render the Profile Preview and Atlas interface. Other hosts receive a complete text result with the same structured facts.

## Boundaries

- Provider results are not quality rankings.
- Provider comparisons do not name a winner.
- State references are planning information, not legal advice.
- Cost information contains published planning categories and does not calculate a personal total or quote.
- The tools do not submit an intake or represent that a profile introduction has been made.
- Full profiles and continuation steps open on Patriot Conceptions only when the user chooses.

## Privacy and support

- [Privacy policy](https://patriotconceptions.com/privacy-policy/#chatgpt-and-claude)
- [Connected-assistant help](https://patriotconceptions.com/help/chatgpt-and-claude/)
- [Data deletion](https://patriotconceptions.com/data-deletion/)
- Support: [info@patriotconceptions.com](mailto:info@patriotconceptions.com)

## License

The package manifest and documentation in this repository are available under the MIT License. The Patriot Conceptions service, data, content, trademarks, and brand assets remain subject to their respective terms and ownership.
