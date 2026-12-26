# Source of taylor-hht.github.io

This branch (`source`) holds the Hexo source of the website. The generated site
lives on the `main` branch, which GitHub Pages serves at https://taylor-hht.github.io.

## Structure

- `source/index.md`: the home page (About Me)
- `source/_posts/`: blog posts (Markdown)
- `source/images/`: images used by the posts
- `custom/styles.styl`: custom styles (background, header colour, line spacing, publication list)
- `custom/footer.swig`: footer word count
- `_config.yml`: site settings; `_config.next.yml`: theme settings
- `themes/next/`: the NexT theme (Gemini scheme)
- `archive/zh/`: the original Chinese text of the older posts, kept for reference (not published)

## Build

    npm install
    npx hexo clean && npx hexo generate

The site is written to `public/`. To publish, replace the contents of the `main`
branch with the contents of `public/` and push.

## Writing a new post

Add a Markdown file to `source/_posts/` with a front matter like:

    ---
    title: My New Post
    date: 2027-01-01 10:00:00
    categories: Papers
    tags:
      - MSA
    description: One-line summary shown on the blog list.
    ---

Math can be written as `$...$` or `$$...$$`.
