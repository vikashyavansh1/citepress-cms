# Updates

The first installation of a site is free, and it is always the newest version. **Every later update needs [CitePress Pro](licence-and-pro.md), also one that closes a security hole.** Without Pro your site stays at its version and goes on working.

## Look for a new version

Open **Dashboard**, **Updates**. Your site looks by itself twice a day, and **Check now** looks at once.

You should see "You have the newest version", or that a new one is out. "What is new" says what has changed.

**Without Pro** you see this as well, with **Get Pro** and **I have a key** beside it. If a version is important for you, for example because it closes a security hole, you can switch on Pro that day and install it at once.

Nothing is installed by itself. You choose the moment.

## Install an update

1. Open **Dashboard**, **Updates**.
2. Leave "Take a backup first" ticked.
3. Press **Update to** with the number of the new version, and confirm the question.
4. Wait. Your site is away for a few seconds at the end.

You should see "You now run CitePress" and the new number. After an update, uploads can be refused for a minute or two, until the virus scanner has started.

**It says "The update did not start" or "The install stopped"?** Read the reason below it and press **Try again**.

### On the server

When your site has a key and the admin does not open, or if you look after many servers, type this on the server. It asks no questions:

```
sudo citepress update
```

It saves the database and the uploaded files first. At the end you should see a line that begins with `Updated` and shows the old and the new number. If there is nothing to do, you see `Already on` and your version.

## Go back to the version before

**After an update in the admin:** open **Dashboard**, **Updates**, and look at "Go back to an earlier version". Press **Go back** and confirm it. This brings back the program and not your content: posts, pages and settings stay as they are now. The site is away for about a minute.

You need the content from before as well? Open **Tools**, **Backups**, and restore the backup that was taken before the update. Everything written since then is lost.

**After an update with the command, or when the admin does not open,** type this on your server:

```
curl -fsSL https://panel.citepress.org/install.sh | sudo bash -s -- rollback
```

It says what it is going to do and asks you to type the number of the version. Nothing happens before that. **Read it before you type:** after an update with the command it also brings back the database as it was before the update. Pages, form messages, settings and users from after that moment are then lost. Uploaded files stay.

At the end you should see a line that begins with `Rolled back`.

## When the page shows a warning

| It says | What to do |
|---|---|
| "The update server did not answer" or "No news about updates since" and a date | Your site works as usual. Press **Try again** later. |
| "The updates could not be checked, so none is offered" or "The file on offer is not the one we published" | Nothing was changed. Do not install CitePress from anywhere else. Press **Check now** later. |
| "could not reach panel.citepress.org, which gives each site the key of this version" | Nothing was changed, and your site works as usual. Try again in a few minutes. If it says the same, [your server cannot reach us](troubleshooting.md#the-admin-says-that-your-site-could-not-get-its-licence). |
| "something between this server and the CitePress server turned it away" or "something on the way to the CitePress server turned this site away" | A firewall or a protection against robots stopped the question before it reached us. Nothing was changed, and your licence is fine. Try again later. If it stays like this, [write to us](https://citepress.org/contact) and tell us the IP address of your server. |
| "Updates are switched off on this server" or "This server cannot install it by button yet" | If your site has a key, use `sudo citepress update` as above. |

If a warning stays, [ask us](../SUPPORT.md).

## Plugins

Later versions of plugins need Pro too. See [Update a plugin](plugins-and-themes.md#update-a-plugin).

What is new in each version of CitePress is in the [changelog](../CHANGELOG.md).

Next: [Troubleshooting](troubleshooting.md)
