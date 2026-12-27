# Backups, and moving to another server

A new site saves its database every night at 03:00 and keeps the last seven backups. The database holds your posts, pages, settings, users and form messages. **Pictures and other files are not in it,** and the backups are on the same server as your site. So do two things from time to time: take a backup with files, and download it.

## Take a backup and download it

1. Open **Tools**, **Backups**.
2. Tick **With files** and press **Back up now**. On a phone it is a switch.
3. When it is done, move the pointer over the new backup in the list and press **Download**. On a phone, the three dots beside it open the same choices.
4. Keep the file outside your server, for example on your computer and on a second disk. Its name begins with `citepress-backup-`.

You should see the backup at the top of the list, with "Database and files". On a phone it says "with files".

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/screenshots/backups-dark.png">
    <img src="../assets/screenshots/backups-light.png" width="100%" alt="The backups page. At the top of the list is a new backup taken by hand, with database and files; below it are the nightly ones">
  </picture>
</p>

Three things are never in it: fonts that you uploaded, files that visitors sent through a form, and the programs of your plugins. You can install the plugins again; what they stored is in the backup.

**To save the files every night as well,** switch on **Include files** under "Schedule" and press **Save schedule**. Each backup is then much larger, so look at the free space on your server. You can also choose how often it runs and how many are kept. Backups that you take by hand are never deleted by themselves. On a phone, the schedule opens with the button that begins with "Schedule".

## Keep your two keys

A downloaded backup is locked. It opens only with a key that is on your server. **Without this key nobody can open the backup, and neither can we.** So copy it now, not when the server is gone:

```
sudo grep -E '^(BACKUP_ENCRYPTION_KEY|AUTH_SECRET)=' /opt/citepress/.env
```

You should see two lines. The first opens your backups. The second is needed on a new server, or saved passwords and sign-in codes from an app no longer work there.

Keep both in a safe place outside the server, for example in a password manager. Do not send them to anybody.

## Restore a backup

**Everything that was changed since the backup is lost.**

1. Open **Tools**, **Backups**. Move the pointer over the backup and press **Restore**.
2. Leave "Take a backup of what is here now first" ticked.
3. Type the date of the backup, as the window shows it, and your password.
4. If you see "Your account is not in this backup", stop. You could not sign in afterwards. (When you [move to another server](#move-to-another-server), this is as it should be.)
5. Press **Replace everything**.

You should see that the backup was restored. Your password is now the one you had at the time of the backup.

**The backup is a file on your computer?** Press **Restore from a file**, then **Choose a file**, then **Add to the list**. Nothing has changed yet. Then go on with step 1. Your site takes only files that were made with its own key.

## Backups on the server

You can also save everything with a command. It includes the files that visitors sent through forms. Use it in addition: **you cannot bring these copies back in the admin**, somebody who knows Docker and PostgreSQL has to do it.

```
sudo citepress backup
```

You should see two files in `/opt/citepress/backups`: one that begins with `db-` and one that begins with `storage-`.

To do that every night:

```
sudo citepress backup-schedule on
```

You should see `Daily backup at 03:17 server time`. The newest seven are kept.

These files are **not** locked. Whoever has them can read everything, so keep copies in a safe place.

## Move to another server

Choose a quiet hour. From step 3 until step 8, visitors do not see your site.

**On the old server:**

1. Take a backup with files and download it, as above. Do not change anything on the site after that, because it would not come along. Files that visitors sent through forms are not in it. If you need them, keep the copy that `sudo citepress backup` makes.
2. Copy the two lines with your keys, as above.

**On the new server:**

3. Point your domain to the new server and wait until it has arrived. See [Domain and https](domain-and-https.md).
4. [Install CitePress](install.md) with the same domain and the same email address as before. Open the link and choose a password.
5. Open the settings file on the new server:

   ```
   sudo nano /opt/citepress/.env
   ```

   You should see a list of settings. Find the lines that begin with `BACKUP_ENCRYPTION_KEY=` and `AUTH_SECRET=`, and put your two old lines in their place. Save with Ctrl and O, then Enter. Leave with Ctrl and X.

6. Let CitePress read them:

   ```
   sudo citepress restart
   ```

   Then `sudo citepress status` should show `Answers: yes`.

7. Sign in to the new site and answer the first questions. The backup brings back your old answers. Open **Tools**, **Backups**, press **Restore from a file**, then **Choose a file**, then **Add to the list**. It may have up to 20 GB. Press **Restore** beside it. The window says that your account is not in this backup. Here that is right, because the accounts of your old site come back. Type the date and the password of the new site, and press **Replace everything**.
8. Sign in with your **old** password. You should see your site as it was.
9. A plugin says "Its last run failed"? Its program is missing. Open **Plugins**, **Installed**, press **Deactivate**, then **Delete**, install it again and activate it. What it had stored comes back.
10. Upload your own fonts again under **Appearance**, **Fonts**.

Keep the old server until you have looked at everything.

**Your licence:** the free licence comes by itself. If your site has CitePress Pro and got a new address, open **Settings**, **Plan**, and press **Move the key here** within 14 days.

Next: [Updates](updates.md)
