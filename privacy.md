# Invariant Privacy Policy

- **Effective date:** 29 November 2026
- **Publisher:** Vithushan Visuvalingam, independent developer ("we")
- **Privacy contact:** vithushanvisuvalingam@gmail.com

## 1. Where Invariant runs

Invariant runs on Atlassian Forge and stores its data in Forge storage. The app's code sends no requests to servers run by us or by third parties, and includes no analytics or tracking.

## 2. Data read from Jira and Confluence

- **Jira configuration:** projects, workflows, statuses, transition rules, permission schemes, project roles, issue security levels, groups and their members, field names and resolutions. For accounts that a role, a permission, a rule or the project lead names directly, and for the person running a scan where no group listing includes them, a scan also reads the account's type (person, app or portal customer) and display name.
- **Jira work items**, for the issue panel and the workflow validator: key, status, security level, assignee, reporter, creator, project, links to Confluence pages, and change history. Change history can contain earlier field values; it is processed in memory and not stored. Invariant does not request summaries, descriptions, comments or attachments.
- **Confluence**, where the app has access: page titles, space identifiers, restriction states and space permissions. It does not read page content.

### When the workflow validator runs

The validator checks a transition while someone is trying to make it. For that check it uses the account ID of that person. For two kinds of reading it acts as the app, not as that person:

- **The work item's change history**, on an approval step, to see who submitted or moved the item.
- **Only for a person the last scan did not include:** that person's account type, whether the account is active, and their groups. It also reads the member lists of the project roles that the saved configuration names, which include other members' account IDs, and the project lead where a rule names that role.

What it reads this way is used for that one decision and is not saved. If the app cannot establish the person's access, it blocks the transition in enforce-closed mode, or logs the finding and allows it in audit-open mode.

## 3. Personal data stored

- **For everyone who opens the app's admin or project page, or loads a model through Rovo or MCP:** your Atlassian account ID, as the label of your own working copy and in a register used for privacy reporting. This applies even if you only view a built-in example. Viewing the issue panel alone does not store it.
- **After a live scan:** account IDs, display names, group memberships, project roles, and inferred contractor and clearance flags for the people and app accounts in the scanned configuration and for the person who ran the scan, with a label on app accounts and on people who appear only as readers of a linked page. This is kept in the working data of the person who scanned. The inferences come from group names and account types and can be wrong.
- **After a Jira administrator's complete scan:** the same model is saved per project. The workflow validator and issue panel use it.

Built-in examples contain invented people.

## 4. Where data goes

1. **Your browser**, when you use the app. The issue panel and project views show names to people who can open them.
2. **Atlassian Rovo**, when you use the Invariant agent.
3. **An MCP client you connect** (for example Claude Code or Cursor). Results of the tools you call, which can name people, go to that client. It may be outside Atlassian, and its provider's terms apply. Your site's settings govern whether this is possible.
4. **Atlassian's Personal Data Reporting service:** once a week, stored account IDs and the time their data was retrieved. No names.
5. **Application logs**, held by Atlassian. **We, as the app's developer, can view these logs**, subject to your organization's log access settings. In audit-open mode they record the work item key, status identifiers and why a transition would have been blocked, which can include the project key, transition names, status names, times and error status codes. The weekly privacy run records counts and error status codes. The app does not deliberately log account IDs or people's names, but a message can quote workflow names or error text from Jira or storage, which we do not control.

## 5. Retention and deletion

- There is no automatic age limit. Data stays until it is replaced, deleted as below, or its account is reported closed.
- **Closed accounts:** after Atlassian reports an account closed, the weekly run removes it from the app's stored data. **Updated accounts:** stored display names are replaced by the account ID.
- **Delete my stored working data** (Certificate and controls, Data and privacy) deletes your own working data. It does **not** remove you from enforced project models or other people's working data. Using the app again stores new data.
- **Purge enforced model** (Jira administrators) deletes the saved model for one project. Other projects from the same scan keep their own copy, and users' working data is unaffected.
- To remove an active person from every copy, each user who scanned must delete their working data, and an administrator must purge each affected project. Contact us for help.
- **Uninstalling** does not delete data immediately. Atlassian states that Forge storage retains app data for 28 days after uninstallation, under Atlassian's data lifecycle terms.

## 6. Your requests

Contact vithushanvisuvalingam@gmail.com. We have no database of our own, and the app does not send its stored data to us. We do not offer deletion on your behalf from outside your site: it happens through the controls above, with your Jira administrator, or through uninstallation.

## 7. Changes

We will update the effective date when this policy changes.
