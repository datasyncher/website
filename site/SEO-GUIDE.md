# Datasyncher website: search engine guide

This guide is for whoever runs https://datasyncher.com. The client zip includes it as `SEO-GUIDE.md`.
Part 1 lists what the website already does. Part 2 lists the steps a person has to take after the site goes live.
Search engines take days or weeks to pick up a new site, so start Part 2 on the day of launch.

## Part 1: already built into the site

| What | Where | Why it matters |
|---|---|---|
| A unique title and description on every page | every page, for example "Snowflake connector \| Datasyncher" | This is what Google shows in its results |
| A canonical URL on every page | `<link rel="canonical" href="https://datasyncher.com/...">` | Tells search engines which address is the real one, so copies and `?` links don't compete with it |
| `sitemap.xml` | https://datasyncher.com/sitemap.xml (33 pages, with date and priority) | Lists every page for Google and Bing |
| `robots.txt` | https://datasyncher.com/robots.txt | Allows every page, blocks the form handler and its data folder, and points to the sitemap |
| Share image (Open Graph and Twitter) | https://datasyncher.com/og.png (1200 × 630) | A proper card when the site is shared on LinkedIn, X, Teams, Slack or WhatsApp |
| Structured data (schema.org JSON-LD) | Organization and WebSite on every page; SoftwareApplication on the home page; breadcrumbs on inner pages; TechArticle on guides | Helps Google show the company name, logo and breadcrumb trail in its results |
| Logo for search results and iPhone home screens | https://datasyncher.com/apple-touch-icon.png (180 px) | Google wants a raster logo of at least 112 px |
| One `<h1>` per page, readable text, fast static pages | the whole site | Ranking basics: no server rendering delay, and the pages work without JavaScript |
| Test copies hidden from search | builds made with `NEXT_PUBLIC_NOINDEX=1` | The client zip is indexable; test copies never compete with datasyncher.com |

To update the sitemap after content changes, rebuild with `pnpm release:client` and upload the new files. The sitemap is regenerated on every build.

## Part 2: steps to take after launch

### 1. Publish at the root, with one address
- Upload the site to the web root of `datasyncher.com`; DEPLOY.txt explains how.
- Pick one address, `https://datasyncher.com`, and make every other form redirect to it: `http://`, `www.` and `http://www.`.
  The hosting panel usually has "Force HTTPS" and "Redirect www" switches. Without them, add this at the top of `.htaccess`
  (only when the site is served directly by Apache or LiteSpeed, not behind a proxy):
  ```apache
  RewriteCond %{HTTPS} !=on [OR]
  RewriteCond %{HTTP_HOST} ^www\. [NC]
  RewriteRule ^ https://datasyncher.com%{REQUEST_URI} [R=301,L]
  ```
- Check: opening `http://www.datasyncher.com/connectors/` should land on `https://datasyncher.com/connectors/`.

### 2. Google Search Console (free, about 15 minutes)
1. Go to https://search.google.com/search-console and add a **Domain** property for `datasyncher.com`.
2. Prove ownership with the DNS TXT record Google gives you, added at the domain's DNS provider.
3. Under **Sitemaps**, submit `https://datasyncher.com/sitemap.xml`.
4. Under **URL inspection**, enter `https://datasyncher.com/` and click **Request indexing**. Do the same for the main pages:
   `/platform/`, `/connectors/` and `/platform/sap-replication/`.
5. Over the next weeks, check **Pages** for errors and **Performance** for the searches that bring visitors in.

### 3. Bing Webmaster Tools (Bing, Copilot, DuckDuckGo, Yahoo)
1. Go to https://www.bing.com/webmasters and choose **Import from Google Search Console**. That carries over the site and the sitemap.
2. Optional: turn on IndexNow there, so Bing hears about changes faster.

### 4. Check that everything reads correctly
- Rich Results Test: https://search.google.com/test/rich-results with `https://datasyncher.com/`. It should find Organization, WebSite and SoftwareApplication.
- LinkedIn Post Inspector: https://www.linkedin.com/post-inspector/. It should show the purple Datasyncher share card.
- PageSpeed Insights: https://pagespeed.web.dev/. Check both mobile and desktop.

### 5. Links from other sites (the biggest ranking factor you control)
- Link the website from the company LinkedIn page, the founders' profiles and email signatures.
- Ask partners and customers to link to the site, for example from case studies and partner pages.
- Listings: Microsoft AppSource / Azure Marketplace, Snowflake Marketplace, Databricks Partner Connect, the SAP Community and
  software directories such as G2 and Capterra.
- The documentation at https://datasyncher.com/docs/ should link back to the main site, for example from its logo and header.

### 6. Content that brings searches in
Google ranks pages that answer a question well. The site has two guides, "What is ELT?" and "What is Reverse ETL?".
Each new guide is a new way in. Good topics for Datasyncher's buyers include:
- How to replicate SAP S/4HANA data to Snowflake (also Databricks, and Microsoft Fabric)
- SAP CDS Views and extractors explained; SAP ODP and CDC options
- How to move D365 Finance & Operations data to Microsoft Fabric
- Salesforce to Snowflake: Bulk API vs. Change Data Capture
- NetSuite SuiteQL data extraction to a data warehouse
- ELT vs. ETL for ERP data; scheduling and load sequencing

Write one page per topic, with a clear title, at least 800 words, and links to the matching connector pages.
Ask the developer to add the page to `src/app/resources/articles.ts`; the sitemap picks it up automatically.

### 7. Recommended additions (not built yet)
- **Privacy policy page:** expected by Google, LinkedIn ads and visitors, all the more so because the site has contact forms.
- **Analytics:** Google Analytics 4 or a cookie-free tool such as Plausible. GA4 in Europe needs a cookie banner.
- **Google Business Profile:** only worth it if Datasyncher has a public office address.

### What not to do
- Don't buy links or use "SEO packages" that promise many backlinks. Google penalises them.
- Don't publish the same text on several pages or sites.
- Don't leave test copies indexable. They must use `NEXT_PUBLIC_NOINDEX=1`.
