# JigWell MCP server

**82 science and field tools for AI apps, at one address: `https://jigwell.site/mcp`**

JigWell gives Claude, ChatGPT, Cursor, VS Code and other apps that support the Model Context Protocol (MCP) tools
for the questions that come up in the field and the lab. When does the sun set here? How far away did that lightning
strike? Which soil class is 40% sand, 40% silt and 20% clay? How do you balance this reaction? Each answer is worked
out by tested code, with its units and method, instead of being guessed by the model.

This repository holds the connection details, examples and the registry entry. The server runs at
[jigwell.site](https://jigwell.site); its code is not in this repository.

## Connect

1. Create a free account at [jigwell.site](https://jigwell.site). You get 1,000 free credits and an API key. No card
   is needed.
2. Add JigWell to your app:

| App | How |
|---|---|
| Claude, ChatGPT and other apps that sign in with OAuth | Add a custom connector with the address `https://jigwell.site/mcp`, then approve with your API key when asked. In Claude: Settings, then Connectors, then Add custom connector. |
| Claude Code | `claude mcp add --transport http jigwell https://jigwell.site/mcp --header "Authorization: Bearer YOUR_API_KEY"` |
| Cursor and other apps with an `mcp.json` | See [examples/mcp.json](examples/mcp.json) |
| VS Code | Copy [examples/vscode-mcp.json](examples/vscode-mcp.json) to `.vscode/mcp.json`. VS Code asks for your key when it starts the server. |

**A shorter tool list.** The full list of 82 tools takes up room in the model's context. Connect to
`https://jigwell.site/mcp?profile=core` to list only the 30 or so tools used most across the sciences. Every other
tool can still be called by name.

## Tools

82 tools across 10 categories. Each tool's description ends with its price.

- **Navigation & sky (15):** `celestial_fix`, `compass`, `constellation_info`, `convert_coordinates`, `geo_distance`,
  `horizon_distance`, `map_points`, `map_scale`, `moon`, `place_info`, `planet_info`, `position_fix`, `star`, `sun`,
  `tide_times`
- **Math & statistics (11):** `calculus`, `evaluate_math`, `fit_curve`, `logic`, `matrix_calculator`,
  `number_toolkit`, `plot`, `polynomial`, `probability`, `solve_equation`, `statistics`
- **Data & files (10):** `analyze_data`, `color_info`, `estimate_tool_context_cost`, `field_report`, `generate_ids`,
  `generate_spreadsheet`, `inspect_file`, `text_toolkit`, `time_toolkit`, `transform_data`
- **Earth science (9):** `earth_material`, `earthquake`, `geologic_time`, `sediment`, `slope`, `specific_gravity`,
  `stereonet_plot`, `stream_discharge`, `structural_geology`
- **Physics & radiation (8):** `circuit`, `convert_units`, `cosmic_dose`, `radiation_dose`, `radioactive_decay`,
  `radon`, `sound_level`, `wavelength`
- **Field biology & survey (8):** `biodiversity`, `biome_info`, `convert_geodata`, `gps_track`,
  `population_estimate`, `sampling_design`, `specimen_record`, `tree_height`
- **Reference & web (8):** `ask`, `country_info`, `element_info`, `fetch_url`, `field_guide`, `physical_constant`,
  `reference_scale`, `species_info`
- **Chemistry & lab (6):** `acid_base`, `compound_info`, `dna_analysis`, `ideal_gas`, `reaction`, `solution`
- **Weather & survival (6):** `altitude_pressure`, `exposure`, `humidity`, `lightning_distance`, `signaling`,
  `water_ration`
- **Account (1):** `account_balance`

The [catalog on jigwell.site](https://jigwell.site) describes each tool, with an example request to give your AI.

## How it behaves

- **Read-only.** Every tool is marked read-only and non-destructive, so apps can decide what to approve on their own.
  `fetch_url` is the only tool that reaches the internet, and it is marked with `openWorldHint`.
- **Structured answers.** Every answer is an object with named fields and units. Answers that depend on the date
  carry `as_of`, and the date can be set.
- **Errors say what to change**, for example which value is out of range and what range is allowed.
- **Failed calls are refunded** automatically.
- **Sign-in.** OAuth 2.1 with PKCE and dynamic client registration, or an API key sent as a Bearer header. Keys are
  stored only as hashes.

## Pricing

Most tools cost 1 to 3 credits a call, about 0.6 to 3 cents. `account_balance` is free.

| Pack | Price | Per credit |
|---|---|---|
| 500 credits | $5 | 1.0¢ |
| 2,500 credits | $20 | 0.8¢ |
| 10,000 credits | $60 | 0.6¢ |

New accounts start with 1,000 free credits. Credits never expire, and Stripe handles payment.

## No AI app? Use the free app

The same tools run in the free JigWell app for Windows, with no internet, no account and no credits:
[jigwell.site/download](https://jigwell.site/download).

- **JigWell ML** adds species and subject suggestions from photos and recordings, worked out on your own computer.
  It is free for 7 days, then $15 once.
- **JigWell Scope** for Android keeps a field log that a team can sync between devices without the internet:
  [jigwell.site/download#scope](https://jigwell.site/download#scope).

## Registry

JigWell is listed in the official MCP Registry as `site.jigwell/jigwell`. [server.json](server.json) matches the
published entry.

```bash
curl "https://registry.modelcontextprotocol.io/v0.1/servers?search=jigwell"
```

## Privacy and security

- Privacy: [jigwell.site/privacy](https://jigwell.site/privacy)
- Reporting a security problem: [jigwell.site/.well-known/security.txt](https://jigwell.site/.well-known/security.txt)

## License

The files in this repository are under the [MIT License](LICENSE). The JigWell service and the JigWell apps are not
covered by it.
