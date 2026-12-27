# Email

Your site works without email, but it cannot tell you when somebody fills in a form. This guide connects it to a mailbox.

Until then nothing is lost: the messages from your forms are in the admin under **Forms**, **Submissions**. Invitations and links for a new password that you make under **Users** are shown on your screen. If you forget your own password, the sign-in page says what to do.

## Choose a way

Open **Settings**, **Email**. You see three ways:

| | Choose it when |
|---|---|
| **Google Workspace** | Your company has its email at Google. It takes about 10 minutes. |
| **Our server** | You have no mail server and your site has CitePress Pro. The emails go through us, also what a visitor wrote in a form. |
| **Your own mail server (SMTP)** | Your email is at any other company. |

If more than one is set up, your site uses Google first, then your own mail server, then ours.

## Your own mail server

SMTP is the way in which programs hand over email. Your email company shows the details in its help, mostly under "SMTP" or "Set up a mail program".

1. At **Your own mail server (SMTP)** press **Set up**.
2. Fill in **Server**, for example `smtp.example.com`, and **Port**. Take 465 for SSL or 587 for STARTTLS, as your email company says.
3. Fill in **User name** and **Password**. Some companies want a special password for programs, often called an app password.
4. Fill in **Name people see** and **Address it sends from**. The address has to belong to this mailbox.
5. Press **Connect and send me a test**.

You should get an email from your site. If not, the page says what the mail server answered. Mostly the port, the user name or the password is wrong.

## Google Workspace

With this way your site sends as an address of your company. It can send only. It can never read a mailbox.

1. At **Google Workspace** press **Set up**.
2. Follow the seven steps on the page. They say what to press, with pictures of what you see at Google.
3. At the end press **Connect with Google**, sign in, tick **Send email on your behalf** and press **Continue**.
4. You come back to your site. Send yourself a test.

You should get the test email. If Google shows an error, look at "If Google says no" at the end of that page. It also says what is different for an ordinary Gmail address.

## Our server

This comes with [CitePress Pro](licence-and-pro.md). It sends up to 100 emails a day, to 30 different people. It is there for form messages, invitations and new passwords, not for newsletters.

## Choose what is sent

- **Which form messages reach you:** open **Forms**, your form, **Emails**. Under "Send to" you choose who gets one, and you can press **Add an address**.
- **What gets sent** on the page **Settings**, **Email** lists every kind of email.
- **Send notification emails** switches off all notices at once. Invitations and new passwords still go out.

To look at it again later, open **Settings**, **Email**, and press **Send a test email**.

## If your site could not send for a while

Notices about form messages wait for up to 3 days. When email works again, they go out. A confirmation to the visitor is not sent later. The messages themselves always stay in the admin.

Next: [Move from WordPress](move-from-wordpress.md), or [Backups](backups-and-moving.md) if your site is new
