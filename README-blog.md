# Your blog — how it works

Your site now has a real blog. You never touch HTML. You write a Markdown file, run one command, and deploy.

## Adding a new post (the whole workflow)

1. **Make a new file** in the `posts/` folder. Name it like this:

   ```
   posts/2026-09-01-my-new-post-title.md
   ```

   The date at the front sets the post's date and ordering. The rest becomes the web address
   (`gemmacwang.com/blog/my-new-post-title/`).

2. **Start the file with this header** (the part between the `---` lines):

   ```
   ---
   title: My New Post Title
   date: 2026-09-01
   category: Research
   type: Essay
   excerpt: One or two sentences that show up on the cards and previews.
   image: images/my-photo.webp
   featured: false
   ---

   Your post text starts here...
   ```

   - **title** — shows as the headline.
   - **date** — `YYYY-MM-DD`.
   - **category** — the little label (e.g. Research, Policy, Science, AI & Aging).
   - **type** — optional (Essay, Interview, etc.).
   - **excerpt** — the summary on cards, the archive, and link previews.
   - **image** — put the photo in your `images/` folder and point to it here. Optional.
   - **featured** — set `true` on the ONE post you want as the big featured card on the homepage.
     Leave the rest `false`. (If none is `true`, the newest post is featured automatically.)

3. **Write the body in Markdown.** Open the AI-care post in `posts/` for a live example of every
   option. Quick reference:

   ```
   ## Section heading        ### smaller heading
   **bold**   *italic*   [link text](https://example.com)
   - bullet list item
   1. numbered list item
   > a pulled-out quote
   ![caption text](images/photo.webp)
   ```

4. **Build it:**

   ```
   node build.js
   ```

   This regenerates every post page, the `/blog/` archive, and the homepage carousel.

5. **Deploy:**

   ```
   netlify deploy --prod
   ```

Done. New post is live, the archive updates, and it slots into the homepage carousel automatically.

## Editing or deleting a post
- **Edit:** change the `.md` file, run `node build.js`, deploy.
- **Delete:** delete the `.md` file, run `node build.js`, deploy.

## The posts already here
There are 18 posts in `posts/`, newest to oldest — all your real writing, titled, dated, and categorized. No placeholders remain.

The featured homepage post is set by `featured: true` (currently the AI-care post). To feature a different one, set `featured: true` on that post and `featured: false` on the current one, then rebuild.

**Photos & credits:** add `image: images/your-file.webp` to a post's header for a photo, and `credit: Courtesy of ...` for a caption under it. Posts without an image get a colored gradient card automatically.

Want a photo on a recovered post? Drop the image in `images/` and add an `image: images/your-file.webp` line to that post's header. Without one, the post gets a tasteful colored card automatically.

## What NOT to touch
- The `blog/` folder is **generated** — don't edit it by hand; `build.js` rewrites it every time.
- In `index.html`, leave the `<!-- BLOG:HOME:START -->` / `<!-- BLOG:HOME:END -->` markers alone.
  Everything between them is regenerated on each build. The rest of your homepage is yours to edit freely.
- Your original homepage was backed up as `index.html.bak` the first time this was installed.
