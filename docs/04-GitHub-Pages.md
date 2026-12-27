[← Git and GitHub Guide](../README.md) | [Previous: GitHub Actions](03-GitHub-Actions.md) | [Next: Package Development and Publishing →](05-Package-Publishing.md)

# GitHub Pages

GitHub Pages turns files in a repository into a public website, for free. You push HTML, CSS, and JavaScript, and GitHub serves them at an address like `https://YOUR-USERNAME.github.io`. There is no server to rent or maintain.

It suits portfolios, project documentation, landing pages, and demos.

- [How it works](#how-it-works)
- [How many sites can you have?](#how-many-sites-can-you-have)
- [Does the repository have to be public?](#does-the-repository-have-to-be-public)
- [Publish a site](#publish-a-site)
- [Use a custom domain](#use-a-custom-domain)
- [Limits](#limits)
- [Troubleshooting](#troubleshooting)

## How it works

```mermaid
flowchart LR
    A[Push files to<br/>the repository] --> B[GitHub builds<br/>the site, if needed]
    B --> C[GitHub deploys<br/>the finished files]
    C --> D[Visitors load them<br/>from github.io or<br/>your own domain]
```

GitHub Pages is a **static site host**: it sends each visitor the files exactly as they were published. It does not run code on the server, so PHP, Python, C#, and databases won't work there.

A static site can still be interactive, because JavaScript runs in the visitor's browser. For example, a page can filter a table or call a public API. Just remember that visitors can read everything you publish, so never put passwords or API keys in it.

The **publishing source** tells GitHub where the site comes from. There are two choices:

| Source | How it works | Choose it when |
| --- | --- | --- |
| **Deploy from a branch** | GitHub publishes a branch, from either its root folder or its `/docs` folder | Your files are ready to serve, or you write in Markdown |
| **GitHub Actions** | A [workflow](03-GitHub-Actions.md) uploads the files to publish | You need a build step, such as React or a documentation generator, or want control over what is published |

With a branch source, GitHub runs the files through **Jekyll**, a tool that turns Markdown into HTML pages. This is why a repository containing only a `README.md` can become a website. Plain HTML files pass through unchanged.

## How many sites can you have?

There are two types of site:

| Type | Repository name | Address | How many |
| --- | --- | --- | --- |
| **User or organization site** | Must be `YOUR-USERNAME.github.io` | `https://YOUR-USERNAME.github.io` | One per account |
| **Project site** | Anything | `https://YOUR-USERNAME.github.io/REPOSITORY-NAME` | One per repository |

So you get one main site, plus one for every other repository. An account with 20 project repositories could have 21 sites. Each organization you own is a separate account, with its own main site.

## Does the repository have to be public?

**On GitHub Free, yes.** Paid plans can also publish from a private repository:

| Plan | Public repository | Private repository |
| --- | --- | --- |
| GitHub Free (personal or organization) | Yes | No |
| GitHub Pro, Team, and Enterprise Cloud | Yes | Yes |

> **A private repository does not make the site private.** It hides the source files, but anyone on the internet can still open the website. Restricting who can view a site requires an organization on GitHub Enterprise Cloud.

If you go from a paid plan to GitHub Free, sites published from private repositories are taken offline.

## Publish a site

### 1. Create the repository and add files

1. On GitHub, select **+** in the top right, then **New repository**.
2. Enter a name. Use `YOUR-USERNAME.github.io` (in lowercase) for your main site, or any name for a project site.
3. Select **Public**, unless your plan supports private repositories, then select **Create repository**.
4. Add your files. The home page must be named `index.html` and be at the top level of the folder you publish.

If you have no files yet, start with this `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>My Site</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>Hello from GitHub Pages</h1>
  <p>This page is served straight from my repository.</p>
</body>
</html>
```

And this `style.css`, in the same folder:

```css
body {
  font-family: system-ui, sans-serif;
  max-width: 40rem;
  margin: 3rem auto;
  padding: 0 1rem;
}
```

You can drag files onto the repository page in your browser and commit them there, up to 100 at a time. For more than that, use Git or [GitHub Desktop](https://desktop.github.com/). A free HTML template, such as one from [HTML5 UP](https://html5up.net/), is a quick way to get a finished design; check its license first.

### 2. Choose a publishing source

#### Option A: Publish from a branch

This is the simplest choice for plain HTML or Markdown.

1. Open the repository's **Settings**, then select **Pages** in the sidebar.
2. Under **Build and deployment** > **Source**, select **Deploy from a branch**.
3. Select the `main` branch and the `/ (root)` folder, or `/docs` if your site is in that folder.
4. Select **Save**.

If you use a site generator other than Jekyll, add an empty file named `.nojekyll` to the top level of the published folder. It tells GitHub to skip Jekyll, which otherwise ignores files and folders whose names start with an underscore.

#### Option B: Publish with GitHub Actions

1. Open **Settings** > **Pages**.
2. Under **Build and deployment** > **Source**, select **GitHub Actions**.
3. Find the **Static HTML** suggestion and select **Configure**. GitHub opens a ready-made workflow file.
4. Commit the file. The workflow runs right away, and again on every push to the branch.

The workflow looks like this:

```yaml
name: Deploy static site to Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v7
      - uses: actions/configure-pages@v6
      - uses: actions/upload-pages-artifact@v5
        with:
          path: .
      - id: deployment
        uses: actions/deploy-pages@v5
```

- **`permissions`** lets the workflow read the code and publish to Pages. `id-token: write` lets GitHub confirm that the deployment came from this workflow.
- **`concurrency`** makes deployments take turns, so two quick pushes don't publish over each other.
- **`path`** is the folder to publish. `.` means the whole repository. If a build step creates the site, run it before the upload, and set `path` to its output folder, such as `dist`.
- **`environment`** links the deployment to the `github-pages` environment, so its address appears in the run.

### 3. Visit the site

Follow the deployment in the repository's **Actions** tab. When it finishes, return to **Settings** > **Pages** and select **Visit site**. Changes can take up to 10 minutes to appear.

To update the site, push another commit. GitHub republishes it automatically.

### Links on a project site

A project site lives in a subfolder of the address, which often breaks links that worked on your computer. A path starting with `/` begins at the domain, not at your site:

| In your HTML | Browser requests | Result |
| --- | --- | --- |
| `href="/style.css"` | `YOUR-USERNAME.github.io/style.css` | Not found |
| `href="style.css"` | `YOUR-USERNAME.github.io/REPOSITORY-NAME/style.css` | Works from the home page |

Use relative paths without the leading `/`. File names are also case-sensitive on GitHub Pages, so `Logo.png` and `logo.png` are different files, even though Windows treats them as the same.

## Use a custom domain

You can serve the site from a domain you own, such as `www.example.com`. GitHub doesn't charge for this, but you buy the domain itself from a **registrar** (a company that sells domain names), usually for a yearly fee.

The connection uses **DNS** (Domain Name System), which works like the internet's phone book: it turns a name like `example.com` into the address of a server. You add records at your DNS provider, often the registrar, that point your name to GitHub:

| Your address | Example | Record to create |
| --- | --- | --- |
| **Apex domain**: the bare name | `example.com` | Four `A` records with GitHub's IP addresses |
| **Subdomain**: a name in front of it | `www.example.com`, `blog.example.com` | One `CNAME` record pointing to `YOUR-USERNAME.github.io` |

An **A record** maps a name to an IP address. A **CNAME record** maps a name to another name.

GitHub recommends using `www`, even if you also set up the apex domain. With both in place, GitHub redirects one to the other.

> **Follow the steps in this order.** Add the domain on GitHub *before* creating the DNS records. If your DNS points to GitHub while no repository has claimed the domain, someone else could claim it and put their own site on your address. This is called a **domain takeover**.

### 1. Verify that you own the domain

This step is optional but recommended. It stops other GitHub accounts from using your domain, even if you later delete the site.

1. Select your profile picture, then **Settings**. These are your account settings, not the repository's. For an organization's site, use the organization's settings.
2. Select **Pages** in the sidebar, then **Add a domain**.
3. Enter the domain. GitHub shows a **TXT record**, which is a DNS record that holds text.
4. Add that record at your DNS provider, wait for it to take effect, then select **Verify**.
5. Keep the record in place so the domain stays verified.

### 2. Add the domain to the repository

1. Open the repository's **Settings** > **Pages**.
2. Under **Custom domain**, enter your domain, such as `www.example.com`, and select **Save**.

With a branch source, GitHub commits a file named `CNAME` containing your domain. Leave it there, and run `git pull` to get it on your computer. With GitHub Actions, no file is created or needed.

### 3. Create the DNS records

In your DNS provider's settings, add these records. `@` means the apex domain:

| Type | Name | Value |
| --- | --- | --- |
| `A` | `@` | `185.199.108.153` |
| `A` | `@` | `185.199.109.153` |
| `A` | `@` | `185.199.110.153` |
| `A` | `@` | `185.199.111.153` |
| `CNAME` | `www` | `YOUR-USERNAME.github.io` |

- The `CNAME` value never includes the repository name, even for a project site. GitHub finds the right repository from the domain you saved in step 2.
- Remove any default records your provider added for `@` or `www`, such as a "parked domain" page. They conflict with the new ones.
- To support IPv6 as well, add the `AAAA` records listed in [GitHub's documentation](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).
- Avoid **wildcard records** such as `*.example.com`. They point every possible subdomain at GitHub, which reopens the takeover risk.

### 4. Check DNS and turn on HTTPS

DNS changes often work within an hour, but can take up to 24. Check them from PowerShell:

```powershell
Resolve-DnsName example.com -Type A
```

```powershell
Resolve-DnsName www.example.com -Type CNAME
```

The first should list GitHub's four IP addresses, and the second should show `YOUR-USERNAME.github.io`. On macOS or Linux, use `dig example.com A` and `dig www.example.com CNAME`.

Then return to **Settings** > **Pages**. Once the DNS check passes, select **Enforce HTTPS**. **HTTPS** encrypts the connection between visitors and your site, and GitHub provides the certificate for free. The option can take up to 24 hours to become available.

### One domain, several sites

A custom domain on your main site also applies to your project sites. If `YOUR-USERNAME.github.io` uses `www.example.com`, then a project site in the repository `my-app` appears at `www.example.com/my-app`. To give a project its own address, such as `app.example.com`, repeat steps 2 to 4 in that repository.

## Limits

| Limit | Value |
| --- | --- |
| Published site size | 1 GB |
| Source repository size | 1 GB recommended |
| Bandwidth | 100 GB per month (soft limit) |
| Builds | 10 per hour (soft limit); doesn't apply to your own GitHub Actions workflows |
| Deployment time | 10 minutes, then it is cancelled |

A **soft limit** isn't a hard cutoff, but GitHub may slow down or contact you about a site that keeps exceeding it.

GitHub Pages is also not meant for running an online business, an online store, or a commercial service, and must not be used to collect passwords or credit card numbers. Use a regular web host for those.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| The site shows a 404 page | `index.html` is at the top level of the published folder, with that exact lowercase name. The deployment succeeded in the **Actions** tab |
| The page loads without styles or images | Paths don't start with `/`, and upper and lower case match the file names. See [Links on a project site](#links-on-a-project-site) |
| **Pages** asks you to upgrade or make the repository public | The repository is private and the account is on GitHub Free |
| An old version still appears | Wait up to 10 minutes, then refresh with <kbd>Ctrl</kbd>+<kbd>F5</kbd> |
| **Enforce HTTPS** is unavailable | DNS may still be updating, or extra records may conflict. If it stays stuck, remove the custom domain, enter it again, and save |
| The browser warns about insecure content | Change `http://` to `https://` in links to images, styles, and scripts |

## Learn more

- [How to Host a Website on GitHub Pages Free (Custom Domain Setup Included)](https://www.youtube.com/watch?v=e5AwNU3Y2es): a five-minute video by IdeaSpot showing the browser upload, GitHub Actions, and DNS steps. It creates the DNS records before adding the domain on GitHub; use the safer order above instead.
- [GitHub Pages documentation](https://docs.github.com/en/pages): the official reference.
