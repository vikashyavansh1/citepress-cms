# Install CitePress

This guide goes from a new server to your first sign-in. You need

- a server that fits. See [What your server needs](requirements.md).
- a domain that points to it. See [Domain and https](domain-and-https.md).

You can read first [what the installer does to your server](#what-the-installer-does-to-your-server).

**You would rather not type commands?** [Let Claude install it](#let-claude-install-it).

## 1. Sign in to your server

Open the program **Terminal** on your computer, on Windows **PowerShell**. Type this with the address of your server:

```
ssh root@203.0.113.10
```

The first time you are asked whether you want to continue connecting. Type `yes`. Then type the password that your hosting company gave you. You do not see it while you type. Some servers ask you to choose a new one at the first sign-in: type the old one once more, then the new one twice.

You are in when the line begins with the name of your server, for example `root@my-server:~#`. Some companies give you another name than `root`; it is in their email or their control panel.

## 2. Start the installer

Copy this line, paste it into the window and press Enter. In PowerShell you paste with a right click, on a Mac with Cmd and V, on Linux with Ctrl, Shift and V.

```
curl -fsSL https://panel.citepress.org/install.sh | sudo bash
```

You should see the first question.

- **`curl: command not found`**: run this first, then the line above again.

  ```
  sudo apt-get update && sudo apt-get install -y curl
  ```

  It ends without an error, and `curl` is there.

- **`sudo: command not found`**: leave out the word `sudo` in every command. You can do that because you are signed in as root.

## 3. Answer the questions

**Less memory than CitePress needs?** You see this question only on a small server:

```
This server has 1.9 GB of memory. (...)
Install without the scanner? (yes/no)
```

With `yes` the installation goes on, and uploaded files are not checked for viruses. With `no` it stops, and nothing is installed.

**The terms of use:**

```
CitePress is free, for any number of sites. Terms of use: https://citepress.org/licence
Do you accept them? (yes/no)
```

Read them, then type `yes`. Without a yes, nothing is installed.

**Your domain:**

```
Domain for this site (e.g. example.com):
```

Type the address exactly as visitors should see it, with or without `www`. Your site answers only at this one. **You are moving from WordPress?** Type the new address, for example `new.example.com`, not the one of your old site.

**Your email address:**

```
Administrator email (where password resets go):
```

You sign in with this address. Check it before you press Enter.

**The sign-in link by email:**

```
Shall we e-mail you the sign-in link? (...) (yes/no)
```

With `yes`, your email address, the domain and the link go once to our mail server. With `no`, nothing is sent. The link is on the screen in both cases.

You may then see a line that begins with `Note:` and names your domain. It says that the domain does not point to this server yet, or that it points to a service in front of it. The installation goes on. If you use no such service, look at [your A record](domain-and-https.md#point-your-domain-to-the-server) afterwards.

## 4. Wait

The installer says what it is doing:

```
==> Downloading the current release from https://panel.citepress.org
==> Installing Docker
==> Downloading the programs that CitePress needs. This can take some minutes
==> Creating the administrator
```

Docker is the program in which CitePress runs. You do not need to know it.

On a new server you may also read `This server is updating itself. Waiting until it is done.` That is normal and can take up to ten minutes.

It is done when you see this, with your own address and link:

```
==> CitePress 1.0.0 answers

  Your site is ready: https://example.com. (...)

  Choose your password here (the link works once, for 24 hours):
  https://example.com/login/reset?token=...
```

**You see "CitePress is still starting" instead?** Nothing is wrong and nothing was removed. A small server needs longer. Keep the link that is shown, wait some minutes, and ask:

```
sudo citepress status
```

When you see `Answers: yes`, go on. If it still does not answer after ten minutes, see [Your site does not open](troubleshooting.md#your-site-does-not-open).

## 5. Choose your password

1. Mark the whole link with the mouse and copy it, in PowerShell with a right click, on a Mac with Cmd and C, on Linux with Ctrl, Shift and C. Open it in your browser. Do not give it to anybody.
2. Choose a password and save it.
3. Sign in with your email address and the new password. The address is `https://example.com/login`.

You should see the page **About your site**. That is the first of a few short questions, and the next guide begins there.

**The browser shows a warning or nothing?** Your domain does not reach the server yet. See [Your site does not open](troubleshooting.md#your-site-does-not-open). The link stays good for 24 hours.

**The link is too old or lost?** Make a new one on the server:

```
sudo citepress admin-link you@example.com
```

You should see a new link. It works once, for one hour.

## Let Claude install it

Claude Code can do steps 1 to 4 for you. It is the Claude that may run commands on your computer; the normal chat cannot reach your server. You need a Claude account that includes it. CitePress Pro is not needed for this.

Take a new, empty server, because Claude works there with full rights.

1. [Install Claude Code](https://code.claude.com/docs/en/setup) on your computer, not on the server.
2. Let your computer sign in to the server with a key. Claude cannot type a password there. Many hosting companies let you add a key in their control panel. Or do it yourself with the address of your server. The first line makes a key, if you have none yet:

   ```
   ssh-keygen -t ed25519
   ```

   Then on a Mac or Linux:

   ```
   ssh-copy-id root@203.0.113.10
   ```

   On Windows, in PowerShell:

   ```
   type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh root@203.0.113.10 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
   ```

   Now `ssh root@203.0.113.10` should open without the password of the server. Type `exit` to leave it.
3. Start Claude Code and send it this, with your own server, domain and email address:

   ```
   Hey Claude, please deploy CitePress CMS on my VPS.
   Follow this guide: https://github.com/vikashyavansh1/citepress-cms/blob/main/docs/install.md
   My server: ssh root@203.0.113.10
   My domain: example.com
   Email address of the administrator: you@example.com
   Check first that the server fits and that the domain points to it.
   Ask me whether I accept the terms of use before you install.
   At the end, show me the link to choose my password.
   ```

4. Claude Code asks you before it runs a command. Read it, then allow it. When it asks about the [terms of use](https://citepress.org/licence), read them and answer yourself. It then runs the command under [Install without questions](#install-without-questions).
5. Open the link that it shows and [choose your password](#5-choose-your-password) right away. The link works once, and it stands in your chat until you have used it. Do not tell Claude your new password.

**It stops?** Claude sees the same messages as you would. They are in the table under [If the installation stops](#if-the-installation-stops).

Later, Claude can also work on the site itself, for example write posts. That is another connection, and it needs CitePress Pro: [Connect Claude or ChatGPT](connect-ai-apps.md).

## What the installer does to your server

It runs with full rights, so you may want to know. It installs Docker, if it is not there, from Docker's own website. In Docker it starts four programs: CitePress, the database PostgreSQL, the web server Caddy, which gets the certificate, and the virus scanner ClamAV.

- Only the web server can be reached from outside, on ports 80 and 443.
- Your site is in `/opt/citepress` and in Docker, the command is `/usr/local/bin/citepress`, and the log is `/var/log/citepress-install.log`.
- It checks that the download is the one we published.
- It does not change your firewall or the way you sign in.

To read it before it runs:

```
curl -fsSL https://panel.citepress.org/install.sh -o install.sh
less install.sh
sudo bash install.sh
```

Leave `less` with the key Q.

## If the installation stops

You see `The install did not finish:` and the reason, or a line that begins with `error:`. What the installer had created is removed again, only Docker stays. **You can run the same command again as often as you like.**

| It says | What to do |
|---|---|
| `ports 80/443 are in use` | Another program uses them, mostly a web server. Take a new, empty server, or see [a web server of your own](domain-and-https.md#a-web-server-of-your-own). |
| `CitePress releases are built for x86_64` | This server has an ARM processor. Take one with Intel or AMD. |
| `CitePress needs at least 15 GB` | There is too little free disk. Make the disk larger, or take another server. |
| `not a domain` | Type a name such as `example.com`, not the number of the server. |
| `CitePress is already installed` | There is a site on this server. Look at it with `sudo citepress status`. |
| `Docker is installed here, but not its part Compose` | See [Docker without Compose](troubleshooting.md#docker-without-compose). |
| `could not reach panel.citepress.org` | Your server has to reach this address on port 443. Look at the firewall of your hosting company, also at the rules for outgoing connections. Then run the same command again. |
| `something between this server and panel.citepress.org turned it away`, or `curl: (22) The requested URL returned error: 403` | A firewall or a protection against robots stopped your server before it reached us. Nothing is wrong with your site or your licence. Run the same command again in a few minutes. If it says the same, [write to us](https://citepress.org/contact) and tell us the IP address of your server. |
| `Downloads are paused while we repair a problem` | Nothing on your server was changed. Try again later. |
| Something else | Run the same command again. If it stops again, look at the end of the log: |

```
sudo tail -n 60 /var/log/citepress-install.log
```

You should see the last steps and the error. The log has no passwords, sign-in links or email addresses in it. The name and the address of your site can be in it. If it does not help you, [ask us](../SUPPORT.md) and send these lines.

**Your connection was lost, or the server was switched off?** See [The server was switched off during the install](troubleshooting.md#the-server-was-switched-off-during-the-install).

## Install without questions

For people who set up servers with a script. The answers go into the command:

```
curl -fsSL https://panel.citepress.org/install.sh | sudo bash -s -- \
  --domain example.com --email you@example.com \
  --accept-licence --no-welcome-mail
```

You should see the same lines as above, without the questions.

- `--accept-licence` says that you have read the [terms of use](https://citepress.org/licence) and accept them. The first administrator is asked once more at the first sign-in.
- `--no-welcome-mail` sends no email. The link is on the screen.
- `--no-scanner` installs without the virus scanner. A server with less than 3.5 GB of memory needs it.
- The command ends with the code 0 when the site answers, 2 when it is still starting, and 1 when the installation did not finish.

Next: [First steps](first-steps.md)
