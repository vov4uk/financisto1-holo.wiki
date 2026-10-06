

**[Home](Home)** · [Features](features) · [Notification templates](notification-templates) · [Intents](intents-and-integration) · [Currencies](currencies-and-exchange-rates) · [Reports](reports-and-budgets) · [Backup](backup-and-restore) · [Automation](automation-and-scripts) · [Changelog](changelog) · [Versions](versions-and-forks) · [Development](development) · [FAQ](faq) · [Resources](resources)


# Automation and scripts

For automation or integration, the Holo maintainer recommends working with the **backup file** instead of modifying the app. The backup is a gzipped text file of key-value database rows.

## Example scripts
Repository: [tiberiusteng/financisto-backup-to-hledger](https://github.com/tiberiusteng/financisto-backup-to-hledger)

| Script purpose | Notes |
|---|---|
| Export Financisto backups to **hledger** text format | Easy to read and search in an editor |
| Create transactions from **Taiwan EasyCard** | Region-specific |
| Import transaction logs from the **Taiwan Government Unified Invoice** system | Region-specific |

## Other automation
- [Notification templates](notification-templates) create transactions from push notifications.
- Backups can be restored through an adb intent.
- A community fork, [financisto-ai](https://github.com/yeh1518/financisto-ai), adds AI voice bookkeeping: say a sentence and an LLM parses it into a transaction form.

---

[← Back to Home](Home)
