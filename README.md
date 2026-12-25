# Clash config auto-sync

This repository downloads the complete original Mihomo/Clash YAML on a daily schedule. It does not intentionally rewrite DNS, proxies, proxy groups, or routing rules.

## Setup

1. In **Settings → Secrets and variables → Actions**, create a repository secret:
   - Name: `ORIGINAL_SUBSCRIPTION_URL`
   - Value: the complete original subscription URL.
2. Open **Actions → Update Clash config → Run workflow** to run the first sync.
3. After a successful run, `config.yaml` appears in the repository root.

## Clash import URL

`https://raw.githubusercontent.com/Lijch47/clash-auto-config/main/config.yaml`

Add this as a remote profile URL in your Clash-compatible client.

## Schedule and safeguards

- Scheduled daily at 17:00 UTC (01:00 China Standard Time); GitHub may delay scheduled jobs.
- Failed downloads or invalid YAML do not replace the previous committed config.
- No commit is created if the downloaded file is unchanged.
- The workflow expects a Mihomo-style YAML containing top-level `proxies`, `proxy-groups`, and `rules`.

## Security

This is a public repository. Once the workflow commits `config.yaml`, node addresses and credentials in that file may be visible to anyone. Only use this setup if you accept that exposure and have permission to publish the subscription contents. Keep the source URL in the Actions secret; never commit it.
