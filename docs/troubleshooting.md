# Troubleshooting

Find the heading that fits. Type the commands on your server, one at a time, and replace `example.com` and `you@example.com` with your own.

- [Your site does not open](#your-site-does-not-open)
- [You cannot sign in](#you-cannot-sign-in)
- [The server was switched off during the install](#the-server-was-switched-off-during-the-install)
- [Docker without Compose](#docker-without-compose)
- [Uploads are refused, or the server is slow](#uploads-are-refused-or-the-server-is-slow)
- [Forms send no email](#forms-send-no-email)
- [Google does not find the site](#google-does-not-find-the-site)
- [An AI app does not connect](#an-ai-app-does-not-connect)
- [The admin says that your site could not get its licence](#the-admin-says-that-your-site-could-not-get-its-licence)
- [The server says "unknown command"](#the-server-says-unknown-command)

The install stopped with a message? The table is in [Install CitePress](install.md#if-the-installation-stops). A warning on the Updates page is in [Updates](updates.md#when-the-page-shows-a-warning).

## Your site does not open

**Your content is still on the server.** Delete nothing there, also not to make room, and do not follow clean-up advice for Docker from other websites. It can delete your site.

**1. Ask the server.**

```
sudo citepress status
```

You should see a line that begins with `Answers:`.

| It says | What to do |
|---|---|
| `yes` | The site works, but your browser does not reach it. Go on with step 2. |
| `not yet. CitePress is still starting` | Wait ten minutes and ask again. If it says the same, go on with step 4. |
| `not yet. CitePress stopped and was started again` | The reason is in the log. Go on with step 5. |
| `no. No release was found here` | If your site has worked before, it is still there. **Do not install again and remove nothing.** See below. |

**2. Does your domain point to this server?**

```
getent ahostsv4 example.com
```

You should see the address of your server. If you see another one or nothing, look at [your A record](domain-and-https.md#point-your-domain-to-the-server). A change can take some hours. With a service such as Cloudflare in front, another address is fine.

**3. Are ports 80 and 443 open?** Look at the firewall in the control panel of your hosting company. CitePress needs both, also to get the certificate for https.

**4. Restart CitePress.** Your content is not touched.

```
sudo citepress restart
```

When the command has ended, `sudo citepress status` should show `Answers: yes`.

**5. Look at the log.**

```
sudo citepress logs
```

You see new lines until you press Ctrl and C. If you do not find the reason, [ask us](../SUPPORT.md).

**"No release was found here" on a site that has worked before.** Look whether the disk is full:

```
df -h /
```

If you see `100%`, ask your hosting company for a larger disk. If there is room, restart the whole server in the control panel of your hosting company, wait ten minutes and ask again.

## You cannot sign in

You have lost your password, or the link from the installation is too old. On the sign-in page, "Forgotten your password?" sends you an email, but only if your site can send email. This works without email:

```
sudo citepress admin-link you@example.com
```

You should see a link. Open it and choose a new password. It works once, for one hour.

- Use the email address of an administrator. If it is wrong, the command shows you the right ones.
- The link signs this person out everywhere else and removes their passkeys.
- If you sign in with a code from an app, you still need that code. If the phone is lost, use one of your spare codes.

## The server was switched off during the install

**Only your connection was lost?** Run the install command again. It begins anew, or it says that CitePress is already installed.

**The server itself was off?** Wait ten minutes and ask:

```
curl -fsSL https://panel.citepress.org/install.sh | sudo bash -s -- status
```

- **You see `Answers: yes`:** the site is complete. Only the command `citepress` and your sign-in link are missing. This brings the command:

  ```
  curl -fsSL https://panel.citepress.org/install.sh | sudo bash -s -- update
  ```

  Then `sudo citepress admin-link you@example.com` shows you a new link.

- **You see "CitePress is not installed":** run the install command again.
- **You see something else:** see the [help page](https://citepress.org/help), "The server was switched off during the install".

## Docker without Compose

"Docker is installed here, but not its part Compose, version 2 or later" means that Docker was on the server before, but a part of it is missing. Nothing was installed.

1. On **Ubuntu**, if Docker came from Ubuntu itself, type:

   ```
   sudo apt-get update && sudo apt-get install -y docker-compose-v2
   ```

   On **Debian**, or if Docker came from another place, follow [Docker's own page](https://docs.docker.com/compose/install/linux/).

2. Look whether it worked:

   ```
   docker compose version
   ```

   You should see a version that begins with 2 or a higher number.

3. Run the install command again.

## Uploads are refused, or the server is slow

After a restart or an update, uploads are refused for a minute or two, because the virus scanner is still starting. Try again after that.

If they are always refused, or if the whole server is slow, it may have too little memory. CitePress with the scanner needs 4 GB. Take a larger server, or switch the scanner off:

```
sudo citepress scanner off
```

You should see `The virus scanner is off. Uploaded files are not checked.` To switch it on again, type `sudo citepress scanner on`.

## Forms send no email

The messages are not lost. Open **Forms**, **Submissions**.

1. Open **Settings**, **Email**. If you see "This site cannot send email yet", follow the guide [Email](email.md).
2. If a way is connected, press **Send a test email** and look in the spam folder too.
3. Look whether **Send notification emails** is switched on.
4. Open **Forms**, your form, **Emails**, and look at "Send to".

## Google does not find the site

1. Open **Settings**, **Reading**. **Let search engines list this site** has to be on. A new site has it off.
2. After you have switched it on, give the search engines some days.

## An AI app does not connect

1. Open **Settings**, **Plan**. AI apps need [CitePress Pro](licence-and-pro.md).
2. Open your site in the browser. The address has to begin with `https://`, without a warning.
3. Copy the address under **Cite MCP** again and compare it with the one in the app.
4. If the app was connected and has stopped, look at "Connected apps". If it says that the app is paused, look at what it did and press **Resume**.

## The admin says that your site could not get its licence

Until the day that it names, everything works as usual.

1. Your server has to reach `panel.citepress.org` on port 443. Look at the firewall of your hosting company, also at the rules for outgoing connections.
2. Open **Settings**, **Plan**, and press **Try again** or **Get the free licence**.
3. If it says the same, [write to us](https://citepress.org/contact) with the licence number that the admin shows and the address of your site.

## The server says "unknown command"

An update in the admin does not renew the command `citepress`. So it can be older than your site. Write the long form instead, for example:

```
curl -fsSL https://panel.citepress.org/install.sh | sudo bash -s -- status
```

You should see the same as `sudo citepress status` would show. In the same way, every other word goes at the end of the line, for example `admin-link you@example.com`.

## Nothing here helps

[Support](../SUPPORT.md) says where to ask, what to send, and what you should never send.

Next: [Questions and answers](faq.md)
