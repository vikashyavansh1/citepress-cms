# Stop using CitePress

There is no command that removes CitePress from a server. The simple way is to delete the whole server, because CitePress runs on one of its own.

**After the last step your site is gone for good.** Take your time with the first two.

1. **Save what you want to keep.**
   - Take a backup with files and download it. Copy your two keys as well. [Backups](backups-and-moving.md) shows both. A backup can only be opened by CitePress.
   - Form messages: open **Forms**, **Submissions**, and press **Export**. You should get a file that opens in a spreadsheet.
2. **Point your domain somewhere else,** where you manage it. Wait until visitors arrive there.
3. **Does the site have CitePress Pro?** Open **Settings**, **Plan**, and press **Remove**. The key stays yours, and you can use it on another site.
4. **Disconnect AI apps** under **Cite MCP**, and remove the connector in Claude or ChatGPT.
5. **Delete the server** in the control panel of your hosting company. Look whether you have to end the contract too.

**There are other things on the server that you want to keep?** Do not delete folders or anything in Docker by hand. [Ask us](../SUPPORT.md) first.

**You want to begin again with an empty site?** Let your hosting company set up the server anew, mostly called "Reinstall" or "Rebuild". It deletes everything on it. Then [install CitePress](install.md).

Next: [All guides](README.md)
