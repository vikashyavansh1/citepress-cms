# Get help

## Look here first

- [Guides](docs/README.md), one for each job
- [Troubleshooting](docs/troubleshooting.md), when something stopped or does not open
- [Questions and answers](docs/faq.md)

## Ask us

- **With a GitHub account,** which is free: [open an issue](../../issues/new/choose) and choose the form that fits. Look first whether somebody has [asked it already](../../issues?q=is%3Aissue). Everybody can read an issue.
- **Without one, or for anything private,** such as a purchase, a refund, a licence key or your own data: use the [contact page](https://citepress.org/contact).

For a security vulnerability, see [SECURITY.md](SECURITY.md).

We read everything, but cannot promise when we answer.

## What to write

- What you did, and what the screen said, word for word
- The version of CitePress, which the admin shows under **Dashboard**, **Updates**
- If the site does not open, what this shows on your server:

  ```
  sudo citepress status
  ```

- If the installation stopped, the end of its log:

  ```
  sudo tail -n 60 /var/log/citepress-install.log
  ```

  It has no passwords, sign-in links or email addresses in it. The name and the address of your site can be in it.

**Never send** passwords, sign-in links, licence keys, the file `/opt/citepress/.env` or a backup. If you send lines from `sudo citepress logs`, take out names and email addresses first.

## What we cannot do

- We cannot sign in to your site or your server, and we do not know your password. You can make a new sign-in link yourself. Type this on your server, with the email address of an administrator:

  ```
  sudo citepress admin-link you@example.com
  ```

- We cannot change or delete a website of somebody else, also when it was made with CitePress. It is on their server.
- We cannot open a backup if its key is lost.
