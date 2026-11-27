# Privacy Policy — SeatGuard for Jira

**Effective Date:** November 2026

SeatGuard for Jira is built natively on **Atlassian Forge** and operates entirely within Atlassian's cloud infrastructure (**Runs on Atlassian**).

## 1. Data Collection & Storage
- SeatGuard reads Jira Cloud user lists, recent issue activity timestamps (assignee/reporter/creator account IDs), group memberships, and project lead metadata solely to generate license hygiene and permission audit reports inside your Jira instance.
- Audit summaries and configuration preferences are stored exclusively inside **Atlassian Forge Storage (`@forge/kvs`)**, isolated per Jira site.
- **Zero External Egress:** SeatGuard does not transmit, store, or process any Jira customer data on third-party servers.

## 2. Data Retention & Deletion
- SeatGuard keeps only the latest audit snapshot and up to 12 weekly summary entries in Forge Storage.
- Uninstalling the app removes access immediately and Atlassian automatically purges Forge Storage according to Atlassian's retention policy.

## 3. Security & Compliance
- All API calls execute via Atlassian Forge's authenticated platform runtime with least-privilege OAuth scopes.
