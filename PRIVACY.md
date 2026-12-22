# PesaDesk privacy policy

Last updated: 22 December 2026

PesaDesk is an app for Jira and Confluence that helps support teams answer "I paid but my order is still pending" tickets. It runs entirely on Atlassian Forge. It sends no data to outside servers and has no ads, analytics or tracking.

## What the app reads

- **Jira tickets:** title, description, labels, creation date and project. It uses these to find the payment and explain the problem.
- **One Confluence page:** the page titled "Refund & payment dispute policy", if you have one and have connected Confluence. It quotes this page in reply drafts.

## What the app writes

- Labels on payment tickets.
- An incident ticket, with links to the related tickets, when several payments have no record within a short time.
- A comment, only when someone on your team saves a reply. In Jira Service Management it is an internal note.

## What the app stores

Everything below is kept in Atlassian's Forge storage for your site.

- **A demo payments ledger.** Every payment, phone number and order in it is made up.
- **When a ticket quotes a payment code that has no record:** the ticket's ID and key, its project ID, the payment provider, the payment code and the time the ticket was created. This expires after 1 day.
- **When a ticket is linked to an incident:** the ticket's ID and the incident's key. This expires after 30 days.

Atlassian can take up to 48 hours to remove expired data.

The app does not store ticket text, customer names, customer phone numbers or Atlassian account details.

## Logs

The app logs the ticket key, the result (for example "duplicate payment") and any error messages. The developer can see these logs to fix problems. Atlassian keeps them for 30 days, and your site admin can turn off log access.

## Rovo and MCP

When someone uses the PesaDesk agent, Atlassian's Rovo processes their questions and the results under Atlassian's own terms. If you connect another AI tool to PesaDesk through MCP, that tool receives the results it asks for.

## Deleting data

Uninstalling the app removes its access to your site. Atlassian keeps an uninstalled app's stored data for 28 days so it can be recovered. Labels, comments and incident tickets stay in Jira until your team removes them.

## Questions

[Open an issue](https://github.com/kennethkimachia/pesadesk-support/issues). Issues are public, so please don't include payment codes, phone numbers or customer details.
