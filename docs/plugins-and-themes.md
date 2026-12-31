# Plugins and themes

A plugin adds something that CitePress does not have. A theme changes the look. A new site comes without either: forms, texts for search engines, redirects, backups and menus are already built in.

## Add a plugin

1. Open **Plugins**, **Add new**.
2. Look through the list or use **Search plugins**. **Details** says more about one.
3. Press **Install** and confirm the question. The plugin is checked first, and nothing in it runs yet.
4. Open **Plugins**, **Installed**, and activate it. Before it starts, you see what it may do and what the check has found. Press **Activate** if you agree.

You should see the plugin as active in the list. Many plugins then have a page of their own in the menu.

**You have the plugin as a file?** Press **Upload plugin** and choose the `.zip` file. The rest is the same.

## Only from makers you trust

A plugin can read everything on your site, and it runs on your server. The check tells you what looks unusual. It cannot promise to find everything. So install a plugin only if you know who made it, and take a [backup](backups-and-moving.md) before.

## Plugins that we make

You find them in the list under **Plugins**, **Add new**.

| Plugin | What it does |
|---|---|
| **Cite Commerce** | A shop with products, stock, orders and coupons. Your customers pay with Stripe, PayPal or Razorpay, by bank transfer or on delivery |
| **Cite LMS** | Courses, enrolments and certificates |
| **Cite Directory** | The answers of a form as a public list people can search. You choose what is shown and what stays private |
| **Cite Newsletter** | Newsletters from your own email account |
| **Cite Google Kit** | Google Analytics, Search Console, PageSpeed and AdSense on one page |
| **Cite Reviews** | Your Google reviews on your site |
| **CiteLink** | Suggests links between your pages. You approve each one |
| **CiteAlgo** | Suggests to your visitors what to read next |
| **Leads Bot** | A chat assistant that answers from your pages and collects contacts |

## Update a plugin

The first installation of a plugin is free. Later versions need [CitePress Pro](licence-and-pro.md).

With Pro, open **Plugins**, **Installed**, and press **Update to** with the number of the new version. You should see the new number in the list.

## Switch a plugin off, or remove it

1. Open **Plugins**, **Installed**.
2. Press **Deactivate**. The plugin stops at once, and its data stays.
3. To remove it, press **Delete** after that.

What the plugin had stored is kept under "Left from removed". It comes back when you install the plugin again. To get rid of it, press **Delete for good** there.

## Change the look

You do not need a theme. A new site has a plain look of its own, not the one of the demo shop in our pictures. You change it under **Appearance**:

- **Styles:** colours, type and spacing
- **Fonts:** your own fonts
- **Templates:** the header, the footer and every kind of page. [First steps](first-steps.md#5-add-a-menu) shows how to make a header.
- **Menus:** the links in them

You can build a template from blocks or write it as HTML or React.

## Add a theme

You can upload a theme that you have as a `.zip` file, for example one that somebody made for you.

1. Open **Appearance**, **Themes**, and press **Upload theme**.
2. Choose the file. Installing does not change your site.
3. Press **Activate** and read the question. It says what stays as it is. Confirm it with **Activate**.

Visitors see the new look at once. If you do not like it, press **Switch off** in the menu of the theme.

## Write a plugin yourself

The guide for developers is in your admin: open **Plugins**, **Add new**, and press **Develop a Plugin**.

Next: [Backups, and moving to another server](backups-and-moving.md)
