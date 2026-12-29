# 3omdaughh's Room

## Introduction
Welcome to my Room, this is personal website/blog, hosted on GitHub Pages. The website features a clean, simple and fast loading times.
Check out [The blog-announcement](https://3omdaughh.github.io/Blog-Announcement.html) for more information about the project.

## Features
- Minimalist and clean design, dark mode only
- Fast loading times with no frameworks and no external requests
- Easy maintenance using a C program and shell scripts
- Plain-text writing workflow for blog posts
- Static webpages for improved security and performance
- RSS and Atom feeds
- Self-hosted fonts with no ads and no trackers

## Tech Stack
- HTML
- CSS
- C
- Shell

No frameworks or blogging services were used, ensuring instant loading times. A C program (`c2html.c`) creates posts, updates the section index and the homepage, and adds an item to the RSS and Atom feeds, while a Shell script automates the uploading process. As a result, the website is fully automated, allowing me to quickly write and publish blogs or update content effortlessly.

The site is dark-mode only, typeset in a self-hosted JetBrains Mono (no external requests, no trackers), with a few lines of optional inline JS on the homepage for the uptime counter — everything degrades gracefully without it.

## Sections
- `tech/` — technical writing (systems, security, CTF writeups). Own feeds: `tech/feed.xml` (RSS), `tech/atom.xml` (Atom).
- `BlogChapters/` — the personal log. Shown as "log" in the nav.

`feed.xml` / `atom.xml` at the root carry everything; the ones in `tech/` are tech only.

## Writing a post
1. Build the generator once from the repo root: `gcc -o output c2html.c`
2. Put the post body in `tech/blog.txt` or `BlogChapters/blog.txt`
3. From the repo root run `./output tech` or `./output log`, then enter the title and a one-line feed description (leave it empty to reuse the title) — the post page, section index, homepage list, and feed(s) are all updated
4. Run `./dep.sh` to publish

In `blog.txt`, lines are raw HTML joined with `<br>`. `` `inline code` `` is escaped into `<code>`, and lines between ```` ``` ```` fences (optionally ```` ```c ````) become an escaped `<pre><code>` block.

## Usage
Feel free to reuse any part of this code for your own projects. The source code is meant to be simple and easy to understand, not optimized for reusability.

## License
This project is licensed under the terms of the GPL-3 license. See the LICENSE file for more information.
