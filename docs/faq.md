# Questions and answers

## Before you start

**Can I use CitePress on my shared web hosting?** No. It needs a server of its own with full rights, for example a rented one (a VPS). See [What your server needs](requirements.md).

**Can I install it on my own computer or on a small ARM board?** Not on ARM. It is not meant for a home computer either: it needs a domain, and ports 80 and 443 have to be open to the internet.

**Can I put several sites on one server?** Plan one server for each site. The licence allows as many sites as you like. **Who looks after the server?** [You, or somebody you ask](requirements.md#who-looks-after-the-server).

**Which systems can I use?** Ubuntu and Debian. We have not tried others.

**Do I need to know how to code?** No. You type one command for the installation. Everything after that is in the admin. If you can write HTML or React, you can use it for templates and pages.

**Do I need an AI app?** No. Everything can be done by hand.

## Your site

**Does it come with ready-made designs?** No. A new site has a plain look; the shop in our pictures is a demo that we built. You make it your own with colours, fonts, menus and templates, or upload a theme that you have. CitePress has no collection of themes yet. See [Plugins and themes](plugins-and-themes.md).

**Can my WordPress theme or plugins be used?** No. Your posts, pages, pictures and comments move, your theme and plugins do not. With CitePress Pro, Claude can rebuild the look of your old site here. See [Move from WordPress](move-from-wordpress.md).

**Can I have pages in several languages?** Yes. You write the translations, and CitePress tells search engines which pages belong together. Open a page, then **Language** in the page settings, and choose a language under **Add a language**: you get a copy as a draft, and write the translation there. For visitors, add the block **Language switcher** to your header under **Appearance**, **Templates**. The admin itself is in English.

**Can I open a shop?** Yes, with our plugin Cite Commerce. Your customers pay with Stripe, PayPal or Razorpay, by bank transfer or on delivery. You need an account of your own at the payment company. You can bring in products from [WooCommerce](move-from-wordpress.md#what-comes-with-you).

**Do I need a cookie notice?** Not for CitePress itself: it sets no cookies for people who only read your site. If you add something that follows visitors, such as Google Analytics, you may need one. There is no ready-made notice in CitePress.

**Why can nobody find my site on Google?** A new site is hidden until you switch on **Let search engines list this site** under **Settings**, **Reading**.

**Can readers write comments?** Yes, under your posts. Switch on **Allow comments** under **Settings**, **Discussion**, and press **Save changes**. By default a new comment waits until you approve it.

**Can a client look at the site and leave notes?** Yes. Open **Users**, **Roles**, **Viewer**, and switch on **Leave feedback on any page**. Switch off **See the activity log** there too, or the client sees who signed in, with the email addresses. Then invite the client with the role **Viewer**. They sign in, open your site, press **Feedback** at the top, click on the page and write what should change. They cannot change anything themselves.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/screenshots/feedback-dark.png">
    <img src="../assets/screenshots/feedback-light.png" width="100%" alt="Feedback from the team, grouped by the page it was left on">
  </picture>
</p>

## Free and Pro

**What is free?** The whole CMS, for any number of sites, with no end date. Updates after the first installation, AI apps and email through our server come with Pro. See [Licence and Pro](licence-and-pro.md).

**What does Pro cost?** See the [price page](https://citepress.org/pricing).

**What happens without updates?** Your site goes on working at its version. You get no fixes, including security fixes.

**Does Pro include Claude or ChatGPT?** No. You need your own account there. Pro lets the app work on your site.

**May I build sites for clients?** Yes, and you may charge for it. A site that you hand over keeps its free licence. A Pro key may move with it.

## For agencies

What you should know before you plan ten sites:

- **Servers:** one for each site, with 4 GB of memory.
- **Screens:** each site has an admin of its own. There is no single screen for all of them.
- **Updates:** each site with Pro has a button for them. On the server, `sudo citepress update` does the same and asks no questions, so a script can run it.
- **Keys:** one for each site with Pro. One order can hold several, and [more cost less each](https://citepress.org/pricing). Up to three test copies of a site need no key of their own.
- **Watching and backups:** we do not watch your sites, and we do not keep backups for you.
- **Support:** we read everything, but promise no answer, also with Pro.
- **Your own name:** not in the admin. The public pages do not have to mention CitePress.
- **Age:** CitePress has been open to everybody since 1 January 2027. Begin with one small site.

## Safety and data

**Where is my content?** On your server. Nobody can sign in to your site unless you give them an account. Services that you connect, for example an AI app, see what you let them see.

**Does CitePress save my site by itself?** The database, every night, on the same server. Pictures and files only if you switch them on. Download a copy from time to time. See [Backups](backups-and-moving.md).

**What does my site send to you?** Technical details, not your content. The full list is in [Licence and Pro](licence-and-pro.md#what-your-site-sends-to-us).

**Are plugins checked?** Before you activate one, CitePress looks through it and shows what is unusual. That is no guarantee. A plugin can read everything on your site, so take only those from makers you trust.

**Can an AI app break my site?** At first it cannot publish or change the text of a live page. But it can delete files, also those that a live page shows, and they do not come back. You decide what it may do, and you can undo most of the rest. See [Connect Claude or ChatGPT](connect-ai-apps.md).

## Help

**Where can I ask?** [Support](../SUPPORT.md) shows the ways. We read everything, but cannot promise when we answer.

Next: [All guides](README.md)
