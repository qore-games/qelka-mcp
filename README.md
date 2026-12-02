# Qelka MCP server

Remote [Model Context Protocol](https://modelcontextprotocol.io) server for the [Qelka](https://qelka.com) API. It gives an AI agent tools to validate phone numbers, verify email addresses, look up IP addresses, and check IBANs, EU VAT numbers, VINs, LEIs, sanctions lists, domains, websites and company registries, all with one API key.

- Endpoint: `https://mcp.qelka.com/mcp`
- Transport: Streamable HTTP
- Authentication: `Authorization: Bearer <your API key>`
- Official MCP Registry: [`com.qelka/mcp`](https://registry.modelcontextprotocol.io/v0/servers?search=com.qelka)
- Docs: [qelka.com/mcp](https://qelka.com/mcp) and [qelka.com/docs](https://qelka.com/docs)

This repository holds the documentation, client configuration examples and registry manifest. The server itself is hosted by Qelka: there is nothing to install or run.

## Get an API key

1. [Create a free account](https://qelka.com/signup): 100 credits every month, no card required.
2. Create a key in the dashboard under **API keys**.

Keys start with `sk_live_` or `sk_test_`. A test key returns simulated answers and never spends credits, which is useful while you wire up a client.

## Connect a client

Replace `sk_live_your_key` with your key. More clients in [client-config.md](client-config.md).

Claude Code:

```sh
claude mcp add --transport http qelka https://mcp.qelka.com/mcp \
  --header "Authorization: Bearer sk_live_your_key"
```

Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "qelka": {
      "url": "https://mcp.qelka.com/mcp",
      "headers": { "Authorization": "Bearer sk_live_your_key" }
    }
  }
}
```

Claude Desktop (`claude_desktop_config.json`), through the `mcp-remote` bridge:

```json
{
  "mcpServers": {
    "qelka": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.qelka.com/mcp", "--header", "Authorization:${AUTH_HEADER}"],
      "env": { "AUTH_HEADER": "Bearer sk_live_your_key" }
    }
  }
}
```

The server does not support OAuth yet: a client that can only add remote servers through OAuth cannot connect until it does.

## Tools

Each call is billed in credits from the key's balance, like a REST API call. The list and costs below match `GET https://mcp.qelka.com/`, which returns the server's own description.

### Contact data

| Tool | What it does | Credits |
|---|---|---|
| `validate_phone` | Validates a phone number: formats, country, region, time zones, line type, carrier. `level: "live"` asks the network for the current carrier and porting. | 1 (basic), 3 (live) |
| `verify_email` | Checks whether an email address exists and can receive mail, without sending one. Status, reason, typo suggestion, SPF and DMARC presence. | 1 |
| `lookup_ip` | Locates an IP address and returns its ASN and Tor, VPN, proxy and datacenter flags with a risk score. | 1 |
| `check_phone_reports` | Counts consumer complaints filed with the FTC Do Not Call registry about a North American number. | 1 |
| `lookup_email_profile` | Shows what the owner of an email address made public (Gravatar profile) and classifies its domain. | 1 |

### Payments, business and compliance

| Tool | What it does | Credits |
|---|---|---|
| `validate_iban` | Validates an IBAN: checksum, formats, country, bank and branch codes, SEPA membership. | 1 |
| `check_vat` | Checks an EU VAT number against VIES. | 1 |
| `lookup_lei` | Looks up a Legal Entity Identifier in the GLEIF index. | 1 |
| `lookup_company` | Looks up a company in the official business register of its country, by registration number, VAT number or name. | 1 |
| `screen_sanctions` | Screens a person or entity name against the OFAC SDN and Consolidated lists, the EU financial sanctions list and the UK Sanctions List. | 2 |
| `lookup_bank` | Looks up a US bank in FDIC BankFind. | 1 |
| `lookup_sec_company` | Looks up a company in SEC EDGAR. | 1 |
| `lookup_cfpb_complaints` | Counts consumer complaints to the CFPB about a company. | 1 |
| `lookup_nonprofit` | Verifies a US tax-exempt organization by EIN (IRS data). | 1 |
| `lookup_npi` | Looks up a US healthcare provider in the NPI Registry. | 1 |
| `screen_oig_exclusions` | Screens a person or entity against the HHS OIG exclusion list (LEIE). | 1 |
| `lookup_federal_contracts` | Lists the US federal contracts awarded to a company. | 1 |
| `check_epa_compliance` | Returns the EPA compliance record of a company or facility. | 1 |
| `lookup_dot_carrier` | Looks up a motor carrier by USDOT or MC number. | 1 |
| `lookup_census_tract` | Geocodes a US address to its census tract. | 1 |

### Vehicles

| Tool | What it does | Credits |
|---|---|---|
| `decode_vin` | Decodes a 17-character VIN: manufacturer code and region, check digit, model year. | 1 |
| `check_vin_recalls` | Lists the safety recalls for the vehicle of a VIN. | 1 |

### Domains and websites

| Tool | What it does | Credits |
|---|---|---|
| `lookup_domain` | Returns a domain's registration (RDAP), DNS and email setup. | 1 |
| `lookup_website` | Reads the public homepage and contact pages of a website (robots.txt respected) and returns its contacts and brand. | 1 |
| `check_url` | Checks a link before it is opened: follows redirects, checks public phishing feeds, domain age and brand imitations. | 1 |
| `check_ssl` | Checks the TLS certificate of a host. | 1 |
| `detect_tech_stack` | Detects the technologies a website uses. | 1 |
| `get_brand_kit` | Gets the name, logos, colors and fonts of a company from its website. | 1 |
| `check_dns_propagation` | Compares a DNS record across public resolvers. | 1 |
| `grade_email_auth` | Grades the SPF, DKIM, DMARC, BIMI, MTA-STS and TLS-RPT setup of a sending domain. | 1 |

### Online identity and fraud

| Tool | What it does | Credits |
|---|---|---|
| `check_signup` | Scores a new sign-up for fraud from its email, phone, IP, name and user agent. | 3 |
| `check_username` | Checks whether a username is taken across public platforms. | 2 |
| `lookup_social_profile` | Reads a public Bluesky, GitHub or Mastodon profile. | 1 |
| `lookup_link_in_bio` | Lists the links of a link-in-bio page. | 1 |

### Account

| Tool | What it does | Credits |
|---|---|---|
| `get_account` | Returns the plan, credit balance, rate limits and key mode. | 0 |

## Errors

A missing or malformed key gets HTTP 401 with a JSON-RPC error and a `WWW-Authenticate: Bearer` challenge. API errors (invalid input, empty balance, rate limit) come back as tool results with `isError: true` and the API's message, so the agent can read and act on them.

## Links

- Website and MCP setup: https://qelka.com/mcp
- API documentation: https://qelka.com/docs
- REST API: https://api.qelka.com/v1
- Official MCP Registry entry: `com.qelka/mcp` ([server.json](server.json))
- Support: support@qelka.com

## License

[MIT](LICENSE), Qore Games SAS.
