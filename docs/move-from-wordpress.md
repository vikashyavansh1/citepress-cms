# Move from WordPress

You bring your posts, pages, pictures and comments to CitePress while your old site stays online. Visitors notice nothing until you switch the domain at the end.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/gifs/from-wordpress-dark.gif">
    <img src="../assets/gifs/from-wordpress-light.gif" width="100%" alt="Importing from WordPress: choosing the export file, reading what it holds, choosing where everything goes, and the posts in CitePress">
  </picture>
</p>

## What comes with you

There are two ways to import by yourself. You need no plugin in WordPress for either. There is a third way that brings the design too: [with Claude](#or-let-claude-do-it).

| | With the export file | With the address only |
|---|:---:|:---:|
| Published posts and pages | Yes | Yes |
| Pictures and files, while the old site is online | Yes | Yes |
| Drafts and private posts | Yes | No |
| Comments | Yes | No |
| Authors with their email address | Yes | No |
| Titles and descriptions from Yoast or Rank Math | Yes | No |
| Classic menus, up to two levels | Yes | No |
| Your own kinds of content, for example "Recipes" or "Team", with their fields | Yes | Where WordPress gives them out |

**Take the export file if you can sign in to WordPress.** The address is for a site where you cannot. Private posts and posts with a password arrive as drafts, so nothing becomes public that was not public before.

Your texts keep their headings, lists, quotes and links. Pictures keep the words under them, and films from YouTube and Vimeo keep their player. **Columns stand one below the other,** because a post here has one column. Where a WordPress plugin drew something from a code in square brackets, for example `[contact-form-7]`, the code stays in the text, and the result names it with the post.

These things stay behind: your theme and its page templates, plugins and what they stored, "Additional CSS", menus and templates made in the WordPress site editor, passwords, and items in the trash.

### Or let Claude do it

Your old site is not WordPress, or you want its design here as well? Open **Tools**, **Import**, and choose **With Claude**. Claude looks at your old site in your Chrome browser and builds it here: pages, colours, fonts, header, menu and templates. Pages and posts arrive as drafts, templates are switched off, and you publish them. Menus, fields and settings are live at once.

You need [CitePress Pro](licence-and-pro.md), Claude [connected to your new site](connect-ai-apps.md), and "Claude for Chrome", which needs a paid Claude plan. The page names each of them and gives you the message for Claude to copy. When you connect Claude, also tick **Administer**: menus, templates and your own kinds of content need it, and you can disconnect it after the move. Sign in to your old site yourself: Claude never needs your password. Comments and accounts do not come this way. If you have many posts, Claude asks you to import them with the file first, and then does the rest.

**You have a WooCommerce shop?** Its products, orders and customers do not come along either. Products move with our plugin [Cite Commerce](plugins-and-themes.md#plugins-that-we-make): export them in WooCommerce, then open **Setup**, **Import & export** in the plugin. Orders and customers stay behind, so export them and keep the files. Your customers need new accounts.

## 1. Install CitePress beside your old site

Your domain still belongs to the old site, so leave its records alone. Give the new site an address of its own for now, for example `new.example.com`. Follow [Domain and https](domain-and-https.md) and [Install CitePress](install.md) with this address.

You should be able to sign in at the new address, and your old site should still open at the old one.

## 2. Save the export file in WordPress

1. Sign in to WordPress. Open **Tools**, **Export**.
2. Choose **All content** and press **Download Export File**.

You should get a file that ends with `.xml`. It holds the texts. The pictures are fetched from the old site later.

## 3. Read the file in CitePress

1. Open **Tools**, **Import**, and choose **WordPress export file**.
2. Press **Choose a file** and take the file from step 2. The page says how large it may be. If yours is larger, export it in parts: in WordPress, choose **Posts** with a start and an end date instead of **All content**, and then **Pages** in the same way. Menus come along only with **All content**.
3. Press **Read the file**.

You should see what the file holds. Nothing is written yet.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/screenshots/import-review-dark.png">
    <img src="../assets/screenshots/import-review-light.png" width="100%" alt="The import from WordPress shows what the file holds before anything is written: 24 posts, 6 pages, 24 media files, 36 comments and 2 users">
  </picture>
</p>

4. Untick what you do not want. If you want to look at everything before it is public, switch on **Bring in as drafts**.
5. Press **Continue**.

**You use the address instead?** Choose **Site address** in step 1, type the public address of your old site and press **Read the site**. Everything after that is the same. What your old site does not show to visitors stays behind, and the result names it. If your old site lets no other program read it, the page tells you where in WordPress you switch that on again (it is called "REST API").

## 4. Choose where everything goes

1. Look at the list "Their type". Posts go to posts and pages to pages. A kind of content of your own, for example "Recipes", gets a content type of its own here: **New: Recipes** is already chosen. Its fields, its groups and its addresses come with it. Fields that you made for posts and pages with Advanced Custom Fields come along too. An export file does not hold its proper name, so look at the name in the box and correct it. You can also choose something that is here already, or **Leave it out**.
2. Under "Authors", choose **Create an account for each one** or **Make me the author of everything**. New accounts are switched off, so nobody can sign in with them. To let somebody in later, open **Users**, and at the name press **Reactivate** and then **Send reset link**. They are contributors then: they write, and somebody else publishes. For more, press **Edit** and choose another role. Passwords do not come along.
3. Leave **Fetch the pictures too** and **Point old links at this site** switched on.
4. Press the **Import** button. It shows how many items come over.

You should see "Bringing your site over". You can leave this page; it keeps going. If it stops part-way, press **Resume from item** with its number. What has arrived stays. If your old site did not answer, press **Try again** a little later, or choose **Use an export file**.

## 5. Check the result

1. At the end you see how many items came over. If some pictures did not arrive, press **Try all … again**. The old site has to be online for that.
2. Press **Check every URL**. It goes through the addresses of your old posts and pages and shows which ones work here. Addresses of single pictures and of authors are not among them. A post that had a password arrives as a draft, and counts as not working until you publish it. So does everything that was public, if you brought it in as drafts. A private post is a draft too, but its address is not checked, because no visitor ever saw it. For any other, open **SEO**, **Redirects**, and send it to the right page. Then check again.
3. Open **See your posts** and look at a few posts, above all long ones and those with pictures.
4. Do you want to show comments? Open **Settings**, **Discussion**, switch on **Allow comments** and press **Save changes**. They appear under your posts, not under pages.

**You already have a page at an old address,** for example "Contact"? Yours stays there. The old one gets another address, and the result names it. The check then says "1 to look at": the address answers, but with another page than on the old site. Read what is written beside it.

**Posts that were planned in WordPress** go live here on the same day. If that day has passed since you made the export file, they are live at once.

**Your old site showed its posts on a page of its own?** At `/blog`, CitePress shows them by itself, so an empty page from there arrives as a draft. A page at another address, for example `/news`, arrives empty. Put it in the trash. Then open **SEO**, **Redirects**, and send `/news` to `/blog`.

You can run the import again, for example when you have written something new in WordPress. Choose the same places for everything as the first time. Nothing is doubled, and what you have edited in CitePress stays as it is. **New comments on posts that are already here do not come along.** So close the comments in WordPress before you import, or import shortly before you switch.

## 6. Build the parts that WordPress plugins and your theme did

- **Front page, menu and header:** [First steps](first-steps.md), steps 4 and 5. With the export file your old menu is already under **Appearance**, **Menus**, where you press **Show it in the header**.
- **Your own kinds of content:** their pages show the text, and the fields need a template. Open **Appearance**, **Templates**, and press **Add template**. Under "What it draws" choose **Single item**, and under "Use it for" **Every item of one type**. In a part with HTML, `{{ post.field.price }}` prints the field with the key `price`. The key of each field is under **Content types**.
- **Contact form:** [First steps](first-steps.md), step 6. Forms of WordPress plugins do not come along.
- **Email:** [Email](email.md)
- **Shop, courses, newsletter:** [Plugins and themes](plugins-and-themes.md)

## 7. Switch the domain

Do this when every old address is in order and the new site looks right.

1. **Look at your email first.** If your mailboxes are at the same company as the old site, they stay there as long as the contract runs. CitePress has no mailboxes. Change only the A record of your domain; the MX records belong to your email. Before you end the old contract, move the mailboxes to another company.
2. Run the import once more if something was written in WordPress since the last time.
3. Follow [Change the address of your site later](domain-and-https.md#change-the-address-of-your-site-later). Your domain then leads to CitePress.
4. Open your site with and without `www`. It answers at one of the two. Forward the other one where you manage your domain, if people use it.
5. Open some old addresses, for example from a search on Google. You should see the right page each time.
6. Open **Settings**, **Reading**, and switch on **Let search engines list this site**. Confirm the question and press **Save changes**. **Do not forget this one:** a new CitePress site is hidden from search engines.
7. Look at **SEO**, **404 monitor**, in the first days. It lists addresses that people asked for and did not find. Send each one to the right page.

Keep the old site, or a complete backup of it, for some weeks.

Next: [Email](email.md)
