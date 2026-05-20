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
git clone https://github.com/ARANOVA/aisecbox-kingfisher-rules.git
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
git clone https://github.com/ARANOVA/aisecbox-kingfisher-rules.git ~/.aisecbox/rules/kingfisher-templates
# Symlink the language you want
ln -s ~/.aisecbox/rules/kingfisher-templates/en ~/.aisecbox/rules/kingfisher
```

### Option 3 — Directly from GitHub (raw)

Download individual rule files on the fly:

```bash
mkdir -p .aisecbox/rules/kingfisher/nginx
curl -o .aisecbox/rules/kingfisher/nginx/cve-2026-42945.yaml \
  https://raw.githubusercontent.com/ARANOVA/aisecbox-kingfisher-rules/main/en/nginx/nginx-cve-2026-42945.yaml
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

## Contributing

1. Create a rule file under the appropriate language and service directory
2. Use a unique `id` within the same language scope
3. Test the rule with `kingfisher scan`
4. Open a PR

## License

See [LICENSE](LICENSE).
