# Free Raw WHOIS API

Get the original WHOIS text for any domain name with the WhoisDataCenter Raw WHOIS API.

The API returns the full raw WHOIS record exactly as stored, without converting it into structured fields.

## Endpoint

```http
GET https://api-v1.whoisdatacenter.com/api/v2/domain/whois/raw
```

## Parameters

| Parameter | Required | Description |
|---|---|---|
| domain | Yes | Domain name to look up, such as `marketxy.com` |
| format | No | Response format: `json`, `xml`, or `csv`. Default is `json` |

## Example Request

```bash
curl -X GET "https://api-v1.whoisdatacenter.com/api/v2/domain/whois/raw?domain=marketxy.com" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Accept: application/json"
```

## Get Your Free API Key

Create your free WhoisDataCenter account and get your API key:

https://app.whoisdatacenter.com/sign-up

## Authentication

Use your API key as a Bearer token:

```text
Authorization: Bearer YOUR_API_KEY
```

Never publish your real API key on GitHub or in public code.

## Example API URL

```text
https://api-v1.whoisdatacenter.com/api/v2/domain/whois/raw?domain=marketxy.com
```

## Example Raw WHOIS Response

```text
{
  "execution_time_ms": 2078,
  "status": true,
  "data": {
    "domain_name": "example.com",
    "query_time": "2026-06-21 11:20:54",
    "create_date": null,
    "update_date": null,
    "expiry_date": null,
    "domain_registrar_id": "",
    "domain_registrar_name": "",
    "domain_registrar_whois": "whois.iana.org",
    "domain_registrar_url": "",
    "registrant_name": "",
    "registrant_company": "",
    "registrant_address": "",
    "registrant_city": "",
    "registrant_state": "",
    "registrant_zip": "",
    "registrant_country": "",
    "registrant_email": "",
    "registrant_phone": "",
    "registrant_fax": "",
    "administrative_name": "",
    "administrative_company": "",
    "administrative_address": "",
    "administrative_city": "",
    "administrative_state": "",
    "administrative_zip": "",
    "administrative_country": "",
    "administrative_email": "",
    "administrative_phone": "",
    "administrative_fax": "",
    "technical_name": "",
    "technical_company": "",
    "technical_address": "",
    "technical_city": "",
    "technical_state": "",
    "technical_zip": "",
    "technical_country": "",
    "technical_email": "",
    "technical_phone": "",
    "technical_fax": "",
    "billing_name": "",
    "billing_company": "",
    "billing_address": "",
    "billing_city": "",
    "billing_state": "",
    "billing_zip": "",
    "billing_country": "",
    "billing_email": "",
    "billing_phone": "",
    "billing_fax": "",
    "name_server_1": "",
    "name_server_2": "",
    "name_server_3": "",
    "name_server_4": "",
    "domain_status_1": "",
    "domain_status_2": "",
    "domain_status_3": "",
    "domain_status_4": ""
  }
}
```

The exact raw WHOIS text can be different for every registrar, registry, and domain extension.

## Why Use Raw WHOIS?

Raw WHOIS is useful when you need the original WHOIS record without changing or restructuring the data.

It can help with:

- WHOIS parsing
- Cybersecurity investigations
- Threat intelligence
- OSINT research
- Domain forensics
- Legal research
- Historical comparison
- Building custom WHOIS parsers
- Data validation
- Registrar research

## Raw WHOIS vs Parsed WHOIS

| Raw WHOIS | Parsed WHOIS |
|---|---|
| Original WHOIS text | Clean structured data |
| Registrar-specific format | Standard JSON structure |
| Best for custom parsing | Best for application integration |
| Human-readable text block | Easy-to-use fields and objects |

## Credits

Each Raw WHOIS lookup uses 1 API credit.

## For Support

https://whoisdatacenter.com/contact-us/

## Official Documentation

https://whoisdatacenter.com/api-docs/#raw-whois

## About WhoisDataCenter

WhoisDataCenter provides Live WHOIS Lookup, Historical WHOIS, WHOIS Timeline, Parsed WHOIS, Raw WHOIS, Reverse WHOIS, newly registered domain feeds, updated domain feeds, expired domains, expiring domains, dropped domains, and other domain intelligence APIs.

Website: https://whoisdatacenter.com
