# repo-intel Demo

This repo demonstrates [repo-intel](https://github.com/oxnr/repo-intel) — a GitHub Action that delivers AI-powered competitive intelligence from GitHub repos.

## How It Works

A scheduled GitHub Action runs weekly, analyzing competitor repos and creating a GitHub Issue with the full intelligence digest.

```yaml
# .github/workflows/repo-intel.yml
- uses: oxnr/repo-intel@v1
  with:
    repos: 'facebook/react,vercel/next.js,sveltejs/svelte'
    github-token: ${{ secrets.GITHUB_TOKEN }}
```

## Example Output

See the full example report: [`reports/example-report.md`](reports/example-report.md)

Here's a preview of what repo-intel produces:

```
## repo-intel Report: vercel/next.js
Period: 2026-03-05 to 2026-03-12 (7 days)

### Activity Summary
- 99 commits (↓1% vs prior period)
- 12 release(s): v16.2.0-canary.81 ... v16.2.0-canary.93
- 100 total contributors
- Issues: 10 opened, 18 closed (avg close: 2.8 days)
- PRs: 100 opened, 25 merged
- ⭐ 138,308 stars | 🍴 30,621 forks

### Strategic Signals
🔴 HIGH: 12 releases in period — rapid shipping cadence
🔴 HIGH: 25 PRs merged — very high development throughput
🟢 LOW: Issue backlog shrinking — strong bug-fixing focus

### Recommendation
Action required — Multiple high-priority signals detected for
vercel/next.js. Investigate specific changes and assess competitive impact.
```

## Try It Yourself

1. Create `.github/workflows/repo-intel.yml` in your repo
2. Add the repos you want to monitor
3. Run the workflow manually or wait for the schedule

Full docs: [github.com/oxnr/repo-intel](https://github.com/oxnr/repo-intel)

## License

MIT
