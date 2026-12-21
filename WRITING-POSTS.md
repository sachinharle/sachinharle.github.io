# How to add a blog post

Posts live in the `_posts` folder. Each post is one Markdown text file. GitHub Pages turns it into a styled page, lists it on `/blog/` and on the homepage, and adds it to the RSS feed and sitemap. It usually goes live 1–2 minutes after you save.

## Add a post on github.com

1. Open https://github.com/sachinharle/sachinharle.github.io/tree/main/_posts
2. Click **Add file → Create new file**.
3. Name the file with the date and a short title, joined by hyphens, ending in `.md`:

   ```
   2027-01-15-teaching-phylogenetics-with-mega.md
   ```

   The date sets the post's date. The rest becomes the web address:
   `sachinharle.github.io/blog/2027/01/teaching-phylogenetics-with-mega/`

4. Paste this at the top of the file and fill it in:

   ```
   ---
   title: "Teaching phylogenetics with MEGA"
   description: "One sentence that appears on the blog page and in link previews."
   tags: [Teaching, Phylogenetics]
   ---

   Your first paragraph starts here.
   ```

5. Write the post below the second `---`.
6. Click **Commit changes**.

## Markdown you will use most

| You type | You get |
| --- | --- |
| `## Section heading` | A section heading |
| `**bold**` and `*italic*` | **bold** and *italic* |
| `[link text](https://example.com)` | A link |
| `- item` on each line | A bullet list |
| `1. step` on each line | A numbered list |
| `` `samtools sort` `` | Inline code |
| Three backticks on the lines above and below a block | A code block |
| `> quoted text` | A quotation |

Tables use pipes, like the accession table in the first post.

## Images

1. Upload the image to the `assets` folder (**Add file → Upload files**).
2. In the post, write:

   ```
   ![Short description of the image](/assets/your-image.jpg)
   ```

## Editing or removing a post

- **Edit:** open the file in `_posts`, click the pencil icon, change it, and commit.
- **Hide a draft:** put drafts in a `_drafts` folder instead. They are not published.
- **Publish a draft:** open the file in `_drafts`, click the pencil icon, and change the file name box at the top from `_drafts/my-post.md` to `_posts/2027-01-15-my-post.md` (today's date). Commit, and it goes live.
- **Delete:** open the file, click **⋯ → Delete file**, and commit.

## If a post does not appear

- Check the file name starts with a date in `YYYY-MM-DD` form and ends in `.md`.
- Check the top block starts and ends with `---` lines.
- A post dated in the future is not shown until that date.
- Open the repository's **Actions** tab to see whether the last build failed and why.

## Adding a publication

Papers on the Publications page come from `_data/publications.yml`.

1. Open https://github.com/sachinharle/sachinharle.github.io/blob/main/_data/publications.yml and click the pencil icon.
2. Copy an existing block (from `- year:` down to the blank line), paste it at the top of the list, and change the details. Put your own name in `**` `**` so it shows in bold. Leave out any line you don't have, such as `doi` or `pmid`.
3. Click **Commit changes**. The page updates in a minute or two.

## Adding software

Software is listed from `_data/software.yml`, on both the homepage (Research section) and the
Publications page. To add a package, copy one block in that file and edit it. Leave out lines you
don't have (for example `demo`, `install`, `package` or `download`). Use the Zenodo "all versions"
DOI, which always points to the latest release, and update `version` when you make a new release.

## Search engines (IndexNow)

After every push to `main`, the **IndexNow** workflow (`.github/workflows/indexnow.yml`) waits for
GitHub Pages to finish deploying, then tells Bing and other IndexNow search engines about every page
in the sitemap. You don't need to do anything. Leave the key file
`b70568008279d6e7488dd7fd3c32887b.txt` in place: it proves the site is yours. You can see each
run, and re-run it, in the repository's **Actions** tab.
