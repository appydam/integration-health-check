# integration-health-check

CLI tool to check health status of Mission Control integrations.

## Installation

```bash
npm install -g integration-health-check
```

## Usage

```bash
# Check all integrations
integration-health-check

# Check specific integrations
integration-health-check notion slack gmail

# Show help
integration-health-check --help
```

## Supported Integrations

- notion
- slack
- gmail
- github
- hubspot
- google-calendar
- google-sheets

## Output

Generates a markdown table with:
- Integration name
- Status (Active/Inactive)
- Last tested timestamp

## Example Output

```markdown
| Integration | Status | Last Tested |
|-------------|--------|-------------|
| notion | Active | 3/4/2026, 11:47:00 AM |
| slack | Active | 3/4/2026, 11:47:00 AM |
| github | Active | 3/4/2026, 11:47:00 AM |
```

## License

MIT
