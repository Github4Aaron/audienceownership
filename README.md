# audienceownership.io

A Jekyll site hosted free on GitHub Pages. GitHub builds it automatically every time a file changes.

## Publish a blog post (about 2 minutes, in your browser)

1. Open this repository on github.com and click the `_posts` folder.
2. Click **Add file → Create new file**.
3. Name it `YYYY-MM-DD-short-title.md`, for example `2026-12-10-why-email-beats-algorithms.md`. The date sets the post date. A future date stays hidden until that day after the next rebuild.
4. Copy everything from `post-template.md` into the file, then replace the title, description and text.
5. Click **Commit changes**. The post is live in about 1 to 2 minutes at `audienceownership.io/blog/short-title/`.

To edit a post: open it in `_posts`, click the pencil icon, change it, commit.
To delete a post: open it, click the three dots, **Delete file**, commit.
To pick the photo behind a post and its card: set `image:` at the top of the post to any file in `assets/img` (upload new photos there).
To add an image inside a post: open `assets/images` (create it with Add file → Upload files the first time), upload, then use `![description](/assets/images/file-name.jpg)` in the post.

## Change site settings

Edit `_config.yml`: site title, description, social links, and `kit_form_action` (paste a Kit form's action URL to show the email signup box).

## Files

- `index.html`: home page
- `about.md`: about page
- `own/`, `riftn/`: Own Your Audience, and the Riftn tab (with the comparison chart). `alternatives/` just forwards to `riftn/`
- `_data/`: the stats, six ways and comparison-chart lists (edit these to change those sections everywhere)
- `blog/index.html`: list of all posts
- `_posts/`: one file per post
- `_layouts/`, `_includes/`, `assets/css/style.css`: design
- `CNAME`: tells GitHub Pages to use audienceownership.io

## Scheduling posts (after the switch to GitHub Actions)

1. Write the post as usual, but give the file a **future date**, for example `_posts/2026-12-15-my-post.md` with `date: 2026-12-15 06:00:00 -0500` in the front matter.
2. Commit it to `main` any time. It stays hidden until its date.
3. Every morning at about 6:17 a.m. New York time, the "Build and publish site" workflow rebuilds the site and any post whose date has arrived goes live.
4. Need it live right now? Repo → **Actions** → **Build and publish site** → **Run workflow**.

Recommended rhythm: **2 posts a week, Tuesday and Thursday mornings.** Batch-write them on the weekend and schedule ahead.

## Email signup

The **Subscribe** page lives at `/subscribe/`. Until a Kit form is connected, the form shows "Signups open soon." To turn it on:
1. In Kit (kit.com): Grow → Landing Pages & Forms → create an inline form.
2. Copy the form's `action` URL (looks like `https://app.kit.com/forms/1234567/subscriptions`).
3. Paste it into `kit_form_action` in `_config.yml` and commit. The Subscribe page, blog and posts all start collecting emails.
