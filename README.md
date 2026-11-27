# SeatGuard — License Hygiene & Permission Auditor for Jira Cloud

**SeatGuard** is a native Atlassian Forge app (**100% Runs on Atlassian**, zero external data egress) that helps Jira Cloud administrators eliminate wasted license spend and reduce security risks from dormant privileged accounts.

## Key Features
- **Inactive License Detection:** Automatically scans active Jira Cloud users against configurable inactivity windows (30, 60, 90, or 120 days) and estimates monthly and annualized license savings.
- **Privileged Group & Admin Risk Audit:** Flags dormant accounts inside high-privilege groups (`site-admins`, `administrators`, `jira-admins`, etc.) and highlights orphaned projects led by inactive users.
- **One-Click CSV Export:** Download an audit-ready `.csv` report directly from your browser for Finance, IT, or SOC 2 / ISO 27001 reviews.
- **Weekly Automated Scans & Native Jira Alerts:** Runs automatically every week and can optionally open a summary Jira Task in your governance project when waste or admin risks are detected.

## Getting Started
1. Install **SeatGuard** from the Atlassian Marketplace.
2. In Jira Cloud, go to **Settings (gear icon) → Apps → SeatGuard — License & Permission Audit**.
3. Click **Run Audit Now** to run your first scan.
4. Open the **Automation Settings** tab to customize your inactivity threshold, estimated seat cost, and optional weekly Jira Task alerts.

## Privacy & Security
SeatGuard runs exclusively on Atlassian Forge infrastructure and does not transmit, store, or process customer data outside Atlassian Cloud. See our [Privacy Policy](./PRIVACY_POLICY.md) for full details.

## Support
Need help, found a bug, or have a feature request? Open a ticket on our [Support Portal (GitHub Issues)](https://github.com/SEU-USUARIO/seatguard-support/issues).
