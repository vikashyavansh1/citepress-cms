# What your server needs

CitePress runs on a server of your own. Plan one server for each site. A rented one is fine; many hosting companies call it a VPS (virtual private server). Simple shared web hosting is not enough, because CitePress needs full rights on the machine.

| | You need |
|---|---|
| **Rights** | A command line and full rights (root) |
| **System** | Ubuntu or Debian, ideally a fresh install |
| **Processor** | Intel or AMD, 64 bit. ARM servers do not work |
| **Memory** | 4 GB. With less, you can install without the virus scanner |
| **Free disk** | At least 15 GB, better 25 GB |
| **Network** | A public IPv4 address, with ports 80 and 443 open and not used by another program |
| **Domain** | A domain, or a subdomain such as `new.example.com`, that points to the server |

You do not have to install a database, a web server or anything else first. The installer brings all of it.

## Order a server

1. Choose a server with at least 4 GB of memory and 25 GB of disk.
2. Choose Ubuntu or Debian as the system, without extra software such as a control panel. If you can choose a version, take Ubuntu 24.04 LTS.
3. If the company asks for the kind of processor, take Intel or AMD, not ARM. ARM is also called `aarch64` or `arm64`.
4. Look whether there is a firewall in the control panel of the hosting company. If so, open ports 80 and 443 there. Visitors reach your site through them.
5. The company may ask how you want to sign in. A password is the simple way. Take an SSH key only if you know how to use one.
6. Note the address of the server. It is four numbers with dots, for example `203.0.113.10`.

## Who looks after the server?

You do, or somebody you ask. Three things come back again and again:

- **Pay for it.** When the contract ends, the site is gone.
- **Keep Ubuntu or Debian up to date.** A new CitePress version does not do that.
- **Keep backups somewhere else.** See [Backups](backups-and-moving.md).

If you do not want to do this yourself, look for a hosting company that offers a managed VPS and gives you full rights on it, or ask the person who looks after your computers.

## Check a server that you have

[Sign in to the server](install.md#1-sign-in-to-your-server) and type these commands, one at a time.

**The processor:**

```
uname -m
```

You should see `x86_64`. If you see `aarch64`, CitePress does not run on this server.

**The memory:**

```
free -h
```

Look at the first number in the line `Mem:`. A server with 4 GB shows a little less, for example `3.8Gi`.

**The free disk:**

```
df -h /
```

The number under `Avail` should be `15G` or more.

**The two ports:**

```
sudo ss -ltn '( sport = :80 or sport = :443 )'
```

You should see one line with headings and nothing below it. If there are more lines, another program uses these ports, mostly a web server. Take a new, empty server, or see [a web server of your own](domain-and-https.md#a-web-server-of-your-own).

## Less than 4 GB of memory

CitePress checks uploaded files for viruses. The scanner alone takes about 3 GB. On a smaller server the installer asks whether you want to go on without it.

- Your site works without the scanner, but uploaded files are not checked.
- Files over 10 MB that visitors send through a form are then refused, and so are technical drawings.
- You can switch the scanner on later, when the server has more memory:

  ```
  sudo citepress scanner on
  ```

  At the end you should see `The virus scanner is on.`

## If a firewall controls what goes out

Your server has to reach the internet. Besides the usual downloads, it needs `panel.citepress.org` and `downloads.citepress.org` on port 443. CitePress gets its free licence, the key for its program files and its updates from there. Without that key a new site cannot start.

Next: [Domain and https](domain-and-https.md)
