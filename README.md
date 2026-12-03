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
To add an image: open `assets/images` (create it with Add file → Upload files the first time), upload, then use `![description](/assets/images/file-name.jpg)` in the post.

## Change site settings

Edit `_config.yml`: site title, description, social links, and `kit_form_action` (paste a Kit form's action URL to show the email signup box).

## Files

- `index.html`: home page
- `about.md`: about page
- `blog/index.html`: list of all posts
- `_posts/`: one file per post
- `_layouts/`, `_includes/`, `assets/css/style.css`: design
- `CNAME`: tells GitHub Pages to use audienceownership.io
