# AiSecBox Kingfisher Rules

Custom [Kingfisher](https://github.com/mongodb/kingfisher) rules repository for secret detection and security scanning, maintained by [AiSecBox](https://aisecbox.com).

## Structure

Rules are organized by **language** and **service/technology**:

```
aisecbox-kingfisher-rules/
├── en/             # English rules
│   ├── docker/
│   ├── nginx/
│   └── ...
├── es/             # Spanish rules
│   ├── docker/
│   ├── nginx/
│   └── ...
└── ...
```

Each subdirectory contains one or more `.yaml` rule files that Kingfisher loads automatically.

## Usage with aisecbox CLI

### Option 1 — Project-local rules

Clone this repo and copy (or symlink) the language folder you want into your project:

```bash
git clone https://github.com/aisecbox/aisecbox-kingfisher-rules.git
mkdir -p .aisecbox/rules/kingfisher
cp -r aisecbox-kingfisher-rules/en/* .aisecbox/rules/kingfisher/
```

Then run the scan as usual:

```bash
aisecbox-cli scan secrets
```

The CLI picks up `.aisecbox/rules/kingfisher/` automatically.

### Option 2 — Global rules (all projects)

```bash
git clone https://github.com/aisecbox/aisecbox-kingfisher-rules.git ~/.aisecbox/rules/kingfisher-templates
# Symlink the language you want
ln -s ~/.aisecbox/rules/kingfisher-templates/en ~/.aisecbox/rules/kingfisher
```

### Option 3 — Directly from GitHub (raw)

Download individual rule files on the fly:

```bash
mkdir -p .aisecbox/rules/kingfisher/nginx
curl -o .aisecbox/rules/kingfisher/nginx/cve-2026-42945.yaml \
  https://raw.githubusercontent.com/aisecbox/aisecbox-kingfisher-rules/main/en/nginx/nginx-cve-2026-42945.yaml
```

## Rule format

Each `.yaml` file contains a `rules:` list:

```yaml
rules:
  - id: rule-id
    name: "Human-readable name"
    description: |
      Detailed description of what the rule detects.
    severity: WARNING|ERROR
    languages: [generic]
    pattern: |
      <regex-pattern>
    message: |
      Message shown when a match is found.
    fix: |
      Remediation steps.
    references:
      - "https://..."
```

| Field | Required | Description |
|---|---|---|
| `id` | Yes | Unique identifier |
| `name` | Yes | Short human-readable name |
| `description` | No | Detailed explanation |
| `severity` | Yes | `WARNING` or `ERROR` |
| `languages` | Yes | Target file type (usually `[generic]` for regex) |
| `pattern` | Yes | Multiline regex pattern |
| `message` | Yes | Alert message shown on match |
| `fix` | No | Remediation guidance |
| `references` | No | External links |

## SkillSpector rule coverage

The `*/skillinspector/` rulesets port the deterministic patterns from
[NVIDIA SkillSpector](https://github.com/NVIDIA/SkillSpector) to Kingfisher
regex rules. Rule IDs keep the upstream prefix (`P9`, `AST9`, `AS1`, `DS4`, ...)
so findings can be traced back to the upstream analyzer.

Last synced with SkillSpector v2.13.7 (2026-11-25). Categories and files:

| Category | File | Rule IDs |
|---|---|---|
| Prompt Injection | `prompt-injection.yaml` | `P1`, `P2`, `P9` |
| Anti-Refusal | `anti-refusal.yaml` | `AR1`–`AR3` |
| Agent Snooping | `agent-snooping.yaml` | `AS1`–`AS3` |
| Dangerous Code | `dangerous-code.yaml` | `AST1`–`AST10` |
| Data Exfiltration | `data-exfiltration.yaml` | `E1`, `E2`, `E4`, `E5` |
| Deserialization | `deserialization.yaml` | `DS1`–`DS4` |
| SSRF | `ssrf.yaml` | `SSRF1`–`SSRF3` |
| Privilege Escalation | `privilege-escalation.yaml` | `PE4`, `PE5` |
| Excessive Agency | `excessive-agency.yaml` | `EA5` |
| Tool Misuse | `tool-misuse.yaml` | `TM4` |
| Supply Chain | `supply-chain.yaml` | `SC1`–`SC3`, `SC7`, `SC10` |
| Bundled Execution | `bundled-hooks.yaml` | `BH1`–`BH4` |
| MCP Least Privilege | `mcp-least-privilege.yaml` | `LP2`, `LP3` |
| MCP Tool Poisoning | `mcp-tool-poisoning.yaml` | `TP1`–`TP3` |
| MCP Rug Pull | `mcp-rug-pull.yaml` | `RP1`, `RP3` |

Not ported because they need file-type, manifest-diff or data-flow analysis
instead of a regex: `SC8` (shipped bytecode), `SC9` (concealed executable
artifact), `TT6` (taint to deserializer) and `RP2` (manifest permission
expansion). `TT1`–`TT5` are likewise taint flows. Upstream rules that depend on
an LLM (`TP4`, semantic analyzers) and YARA signatures (`YR1`–`YR4`) are out of
scope for this repository.

Earlier upstream rules that are still not ported: `P3`–`P8`, `PE1`–`PE3`,
`EA1`–`EA4`, `OH1`–`OH3`, `MP1`–`MP3`, `TM1`–`TM3`, `RA1`, `RA2`, `TR1`–`TR3`,
`SC4`–`SC6`, `LP1` and `LP4`.

## Contributing

1. Create a rule file under the appropriate language and service directory
2. Use a unique `id` within the same language scope
3. Test the rule with `kingfisher rules check --rules-path <dir>` and
   `kingfisher scan <fixture> --rules-path <dir> --load-builtins false`
4. Add `examples` to every new rule so `rules check` verifies the pattern
5. Open a PR

## License

See [LICENSE](LICENSE).
