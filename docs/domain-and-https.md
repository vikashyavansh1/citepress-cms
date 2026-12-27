# Domain and https

Point your domain to your server before you install CitePress. A change can take some hours until it works everywhere.

> **Do you have a website at this address today, for example with WordPress? Then stop here and do not touch its records.** Your visitors would no longer find it. Give CitePress an address of its own for now, such as `new.example.com`. In step 4 you add one record with the name `new` and leave all others as they are. The guide [Move from WordPress](move-from-wordpress.md) shows how to switch at the end.

## Point your domain to the server

1. **Decide on one address.** Your site answers only at the exact address that you give the installer. `example.com` and `www.example.com` are two different addresses. Take the one that visitors should see.
2. **Find the address of your server** in the control panel of your hosting company. It is four numbers with dots, for example `203.0.113.10`.
3. **Open the DNS settings.** They are at the company where you bought the domain, or at your hosting company. DNS is the list that says which server a name belongs to.
4. **Set an A record:**

   - **Type:** A
   - **Value:** the address of your server
   - **Name:** `@` or nothing for `example.com`, `www` for `www.example.com`, `new` for `new.example.com`

5. **Look for older records with exactly the same name.** This matters only if no website runs at this address any more. Remove another A record, and an AAAA record that belongs to another server. Otherwise some visitors end up in the wrong place. Leave all other records as they are: MX and TXT belong to your email.
6. **Check it** on your server ([this is how you sign in](install.md#1-sign-in-to-your-server)):

   ```
   getent ahostsv4 example.com
   ```

   You should see the address of your server:

   ```
   203.0.113.10    STREAM example.com
   203.0.113.10    DGRAM
   203.0.113.10    RAW
   ```

   If you see nothing, or another address, the change has not arrived yet. Wait, and ask again later.

**You want both, with and without `www`?** Many companies where you manage a domain can forward one address to the other. Set it up there.

## https

You do not have to do anything. When your domain points to the server and ports 80 and 443 are open, CitePress gets the certificate by itself. Until then the browser shows a warning, or nothing at all.

If the warning stays, see [Your site does not open](troubleshooting.md#your-site-does-not-open).

## With Cloudflare in front

CitePress works behind a service such as Cloudflare. Three things are different:

- The check above shows an address of Cloudflare and not the one of your server. That is fine. The installer only makes a note of it.
- If you let Cloudflare store whole pages, make an exception for people who are signed in: their browser has a cookie with the name `buldrr_session` (this is the CitePress sign-in cookie). Empty the store after every update of CitePress.
- If you use a bot check, leave out the addresses that begin with `/.well-known/citepress/`. Email through our server needs them.

To see whether your site knows its visitors apart, open **Settings**, **Privacy**. "The address this site sees for you" has to be your own network address and not the one of Cloudflare.

## A web server of your own

This is for people who already run a web server, such as nginx, on the same machine and know how to set it up.

1. Install CitePress without its own web server:

   ```
   curl -fsSL https://panel.citepress.org/install.sh | sudo bash -s -- --no-proxy
   ```

   At the end you should see `Note: the address works once your own web server passes https://example.com on to 127.0.0.1:3000.`

2. Let your web server pass everything for your domain to `127.0.0.1:3000`, with the headers `Host`, `X-Forwarded-For` and `X-Forwarded-Proto`.
3. Allow requests of up to 70 MB and give long ones up to 600 seconds.
4. Get the certificate for https with your web server. CitePress does not do that in this case.

## Change the address of your site later

You need this when your site was at `new.example.com` for a while and now moves to its real address. Choose a quiet hour: from step 2 until step 5, visitors of the real address see an error instead of a site.

1. Take a backup and download it. See [Backups](backups-and-moving.md).
2. Point the new address to your server, as above, and remove its record for the old server. **Leave the records for your email as they are.** Go on when the check shows your server.
3. Write the new address into the settings on your server. Replace `www.example.com` with yours, without `https://`:

   ```
   sudo sed -i 's/^DOMAIN=.*/DOMAIN=www.example.com/' /opt/citepress/.env
   ```

   This shows nothing when it worked. To look at the result:

   ```
   sudo grep '^DOMAIN=' /opt/citepress/.env
   ```

   You should see `DOMAIN=` and your new address.

4. Start CitePress with the new address:

   ```
   sudo docker compose --project-directory /opt/citepress up -d
   ```

   You should see some lines that end with `Started` or `Running`.

5. Ask for the state:

   ```
   sudo citepress status
   ```

   You should see `Site: https://www.example.com` and `Answers: yes`. If it says that CitePress is still starting, wait some minutes and ask again.

6. Open the new address and sign in with your password. Your site asks the first questions once more, such as its name. Passkeys belong to the old address, so add them again under **Users**, **Your profile**, **Security**.
7. If your site has CitePress Pro, open **Settings**, **Plan**, and press **Move the key here**. Do it within 14 days.
8. Connect your AI apps again with the new address. See [Connect Claude or ChatGPT](connect-ai-apps.md).

The old address does not lead to the new one by itself. Forward it where you manage your domain.

Next: [Install CitePress](install.md)
