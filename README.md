# nazwell

My personal homepage and blog, built with Jekyll and hosted on Cloudflare Pages.

## Write a new blog post

1. Add a file to `_posts/` named `YEAR-MONTH-DAY-title.md`, e.g. `2027-01-05-my-trip.md`.
2. Start it with:

   ```
   ---
   layout: post
   title: "My trip"
   ---
   ```

3. Write the post below that in Markdown, then commit and push. Cloudflare rebuilds the site in about a minute.

## Where things are

- `index.html`: the homepage
- `about.md`, `contact.md`: simple pages
- `blog.html`: the list of all posts (fills itself in)
- `_layouts/`: the shared page frame (menu, styles) used by every page
- `styles.css`: the look of the site
- `_config.yml`: site title and address

## Cloudflare Pages build settings

In the Cloudflare dashboard (Workers & Pages → nazwell → Settings → Build):

- Build command: `jekyll build`
- Build output directory: `_site`
