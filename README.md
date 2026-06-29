[Influencer Marketing Mcp Server](https://apify.com/alizarin_refrigerator-owner/influencer-marketing-mcp-server?fpr=data)

Model Context Protocol server for influencer marketing. Provides unified access to influencer discovery, analysis, strategy generation, and social media posting across Instagram, TikTok, YouTube, LinkedIn, and Twitter. Built by John Rippy ([https://johnrippy.link/](https://johnrippy.link/)).

**BYOK (Bring Your Own Key)** -- you provide your own API credentials.

---

## Before You Start

This actor requires your own API credentials to fetch real data.

**Where to get your key:** Your Apify API token for running actors (not required in demo mode)

You can test with **Demo Mode** first (free, no key needed) to see the output format before committing.

---

## Quick Start

### Test with Demo Mode (free, no API key needed)

```
{
  "demoMode": true
}
```

### Run with real data

```
{
  "demoMode": false,
  "apifyToken": "YOUR_API_KEY_HERE",
  "openaiApiKey": "YOUR_API_KEY_HERE",
  "anthropicApiKey": "YOUR_API_KEY_HERE",
  "defaultPlatforms": [
    "instagram",
    "tiktok"
  ]
}
```

---

## Input Parameters

| Parameter | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `demoMode` | boolean | `true` | No | Run in demo mode with sample data (no API calls made) |
| `apifyToken` | string | - | Yes* | Your Apify API token for running actors (not required in demo mode) |
| `openaiApiKey` | string | - | Yes* | For AI-powered analysis and strategy generation |
| `anthropicApiKey` | string | - | Yes* | Alternative AI provider for analysis |
| `defaultPlatforms` | array | `["instagram","tiktok"]` | No | Default platforms to search when not specified |
| `proxyConfiguration` | object | - | No | Proxy settings for scraping operations |
| `webhookUrl` | string | - | No | Optional webhook URL to receive results when server initialization completes |

*Required when Demo Mode is off.

---

## Pricing

This actor uses **pay-per-event** billing:

| Event | Description | Price |
| --- | --- | --- |
| Actor Start | Base cost charged when the MCP server starts | $0.10 |
| Discovery Run | Charged per influencer discovery operation (batch of up to 50 influencers) | $3.00 |
| Analysis Run | Charged per deep influencer profile analysis with AI insights | $1.50 |
| Strategy Generated | Charged for each AI-powered campaign strategy generation | $2.00 |
| Profile Scraped | Charged for each social media profile scraped via underlying actors | $0.10 |
| Post Published | Charged for each social media post published | $0.25 |

**Demo mode is free** -- no charges for sample data.

---

## Troubleshooting

### "API key is required"

You have Demo Mode turned **off** but didn't provide an API key. Either:

- Turn Demo Mode **on** to test with sample data
- Add your API key in the input

### "API error 403" or "Unauthorized"

Your API key is invalid, expired, or doesn't have access to this specific API endpoint. Double-check your key and account permissions.

### "API error 429" or "Rate limit"

Too many requests. Wait a minute and try again, or reduce the number of items per run.

### No results or empty dataset

Check the run log for error messages. Common causes:

- Invalid input format (check the examples above)
- API key without proper permissions
- The target data doesn't exist or is too small to track

### How do I test without an API key?

Enable **Demo Mode** in the input. This returns realistic sample data so you can verify the output format works for your workflow.

---

**Built by John Rippy | [Actor Arsenal](https://actorarsenal.com)**