# The Shanaya Diaries

A blog that turns moments from Shanaya's Instagram into practical ideas for birthdays, outfits, photos and celebrations. It shows how posts on social media can become a website of your own, with pages people can browse, share and find through search.

**Status:** working and live.

**Visit it:** https://shanaya-land-blog.asr260303.workers.dev

![An article page titled How to Plan a Birthday Celebration from Start to Finish, with a site menu at the top and a highlighted quick answer](docs/screenshot.jpg)

## What it does

- Offers 100 numbered birthday-planning articles, covering the plan, budget, venue, outfit, cake, decor, food, photos, activities and cleanup.
- Adds 8 more guides, most of them linked to particular Instagram posts.
- Lists all 100 numbered articles in one library page, with home, about and Instagram pages around it.
- Shows Instagram posts inside the pages.
- Gives each page a title image and description for link previews when shared.
- Helps search engines with a sitemap of 112 pages and structured page descriptions.
- Adjusts its layout for narrow screens.

## How it works

Every page is a ready-made HTML file with one shared stylesheet. There is no database, server code or build step.

A push to the `main` branch publishes the site through Cloudflare Workers Builds.

The pages also load Cloudflare Web Analytics to count visits, and eight of them load Instagram's script to display posts.

## Getting started

You need Git, Python 3 and a web browser.

```bash
git clone https://github.com/Atharva-Git01/shanaya-land-blog.git
cd shanaya-land-blog
python -m http.server
```

Open http://localhost:8000 to see the home page.

Links between pages leave out `.html`. The live site handles that, but this simple local server does not, so a clicked link shows "File not found". Add `.html` to the address, for example http://localhost:8000/blog/articles.html.

## Project structure

```text
index.html       home page
about.html       about the blog
instagram.html   Instagram posts
blog/            articles, guides and the library page
assets/          photos and share images
styles.css       the look of every page
sitemap.xml      list of pages for search engines
robots.txt       instructions for search engines
```

## Limits

- There is no search box, comment section or sign-up form.
- The site's address is written into the pages, the sitemap and `robots.txt`. Moving to another domain means changing all of them.
- Instagram posts need an internet connection and Instagram's service to appear.
- There are no automated tests.
