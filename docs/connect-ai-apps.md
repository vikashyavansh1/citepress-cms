# Connect Claude or ChatGPT

You tell the AI app what you want, and it does the work on your site. It works from its own app, not inside the admin.

You need

- **CitePress Pro** for this site. See [Licence and Pro](licence-and-pro.md).
- a site that opens with `https://`
- an account at Claude or ChatGPT that lets you add a connector of your own. The account is between you and its maker; it is not part of CitePress.

**Look before you buy Pro:** open the settings of your account and find the place where you can add a custom connector. ChatGPT asks for its developer mode for that. In a company, the person who looks after the workspace may have to allow it.

## Connect it

1. In your admin, open **Cite MCP** at the bottom of the menu. MCP is an open standard with which an AI app can use a program.
2. Press **Copy** beside the address. It looks like this: `https://example.com/api/mcp`
3. Add the address in your app:

   - **Claude:** press **Open Claude**. It opens the settings for connectors. Add a custom connector and paste the address.
   - **ChatGPT:** press **Open ChatGPT**. Switch on its developer mode, add a custom connector and paste the address.
   - **Claude Code,** for developers: type this in the terminal of your own computer, not on the server, with your own address:

     ```
     claude mcp add --transport http citepress https://example.com/api/mcp
     ```

     It should confirm that `citepress` was added. Then type `/mcp` in Claude Code to sign in.

4. Your site opens and asks whether you want to connect the app. Sign in if it asks you to. Look at the name and the address, choose what the app may do, and press **Allow**.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/screenshots/connect-ai-app-dark.png">
    <img src="../assets/screenshots/connect-ai-app-light.png" width="100%" alt="The question before an AI app connects. Read and Write are chosen; Publish, Moderate comments and Administer are off">
  </picture>
</p>

You should see the app under **Cite MCP**, "Connected apps".

## What the app may do

An app can never do more than your own account. Inside that, you choose:

| Permission | What it means | At first |
|---|---|:---:|
| **Read** | See everything that your account can open, also drafts and form messages | On |
| **Write** | Create, edit and delete drafts. Upload, describe and delete files. Change categories and tags. Answer feedback. Prepare code snippets, and switch off or delete one that is live. It cannot publish a page, or change the text of a live one. **A deleted file is gone for good, also from the pages that show it** | On |
| **Publish** | Put pages and code snippets live, change them there and take them down. Visitors see it at once | Off |
| **Moderate comments** | Approve comments, mark them as spam or delete them | Off |
| **Administer** | Change settings, menus, templates, forms and the roles of users, at once and on the live site. Only [these things](#what-an-ai-app-cannot-do) are left to you. Give it only to an app that you would trust with your password | Off |

What the app reads goes to the company that makes it. Think of that if people send you private things. If the app should not see form messages, or not delete files and categories, connect it with an account that cannot do it either, for example one with the role **Author**.

To choose other permissions later, disconnect the app and connect it again.

**An app can report a limit of CitePress to us.** With **Write** it can send us a short text, for example that something is missing. It has to show you the text first and wait for your yes. Its text, your name and e-mail address, and the title and address of your site come to us. A site can send five a day.

**A plugin can have tools of its own for AI apps.** No app sees them until you allow them: open **Plugins**, **Installed**, press **Details** beside the plugin, open **Tools for AI apps** and press **Allow tools**. The app sees them after it connects again.

## Try it

Say it in your own words. For example:

| You say | It needs |
|---|---|
| "Write a post about our autumn opening hours and keep it as a draft." | Write |
| "Write a search description for every post that has none." | Read, Write |
| "Work through the open feedback and answer each note." | Read, Write |
| "What did people write to us this week?" | Read |
| "Publish the post on Monday at 9." | Publish |
| "Add the new page to the main menu." | Administer |

## See a change before it goes live

Without **Publish**, an app cannot change a live page. Its new version waits.

1. Your dashboard says that the app changed a page. Press **Review**.
2. Compare "On the site now" with "With the changes".
3. Press **Publish this page**, **Edit first** or **Discard**.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/screenshots/changes-dark.png">
    <img src="../assets/screenshots/changes-light.png" width="100%" alt="A change made by an AI app, before it goes live: the page on the site now beside the page with the changes, with Discard, Edit first and Publish this page">
  </picture>
</p>

An app with **Publish** or **Administer** can change the site at once.

## Undo a change

1. Open **Cite MCP** and look at "What they did". It lists what an app has deleted or overwritten. Everything else is under **All activity** there.
2. Press **Undo** beside the change and confirm it. Anything changed there since then is lost.

You should see "Already undone" there. For the text of a page or post there is no Undo here: open it in the editor and take an earlier version under **History**.

**These do not come back:** files, comments, and posts that were deleted for good. A deleted category comes back without its posts. Before you give an app a big task, take a [backup with files](backups-and-moving.md#take-a-backup-and-download-it).

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/screenshots/cite-mcp-dark.png">
    <img src="../assets/screenshots/cite-mcp-light.png" width="100%" alt="The Cite MCP page: the address for AI apps, the connected app and what it may do, and a list of what it did, with Undo where it is possible">
  </picture>
</p>

If an app deletes very much in a few minutes, CitePress pauses it. Look at what it did, and press **Resume** if it was right.

## End a connection

Open **Cite MCP** and press **Disconnect** beside the app. It stops at once.

## An app that cannot sign in

Some other apps support MCP but cannot open the question above. For them, make an access code:

1. Open **Cite MCP** and press **New access code**.
2. Type a **Name**, choose what it may do and when it stops working. Press **Create access code**.
3. Copy the code now. It is shown only once. Then press **I have copied it**.
4. Paste the address and the code into the app.

Treat the code like a password. To end it, disconnect it in the list.

## What an AI app cannot do

It cannot update CitePress, install plugins, make or delete accounts, bring in a WordPress site, or touch your backups and your licence. You do these things yourself in the admin.

Next: [Backups, and moving to another server](backups-and-moving.md)
