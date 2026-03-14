# Your GitHub Pages Blog (Jekyll Template)

Welcome to your new Jekyll-based blog template! This template takes your beautiful HTML design and makes it incredibly easy to publish new blog posts, without ever having to edit messy HTML blocks.

## How It Works

This website is powered by **Jekyll**, which is built directly into GitHub Pages. Jekyll automatically takes the header, footer, and your blog design, and wraps it around simple Markdown text files you write.

## 1. How to Make a New Blog Post

You do not need to edit `blog.html` or duplicate HTML pages anymore. To write a new post, follow these exact steps:

1. Go to the `_posts` folder in your repository.
2. Click **Create a new file**.
3. **Important:** Name the file with the date and title format: `YYYY-MM-DD-your-title.md` (Example: `2026-03-20-new-ai-model.md`).
4. At the very top of the file, paste the following "front matter" to tell the website about your post:

```yaml
---
layout: post
title: "Your Post Title Here"
image: images/product2.jpg
categories: ["AI/ML","Software"]
---
```

5. Below the second `---`, write your blog post normally! You can use **Markdown** to format it (e.g., `**bold**`, `*italic*`, `[link](http://example.com)`).
6. Commit your changes. GitHub will automatically update your homepage "Recent Posts" and your `blog.html` grid with the new post!

### 📝 Adding Custom Images to Posts
For simplicity, you can reuse the existing images like `images/product1.jpg`, `images/product2.jpg`, `images/single-post.jpg`, etc.
If you want to use your own image:
1. Upload your image to the `images` folder in your repository.
2. Ensure the image is roughly **800x600 pixels** (or a similar rectangular ratio) for best results.
3. Update the `image:` line in your post's front matter to point to it (e.g., `image: images/my-new-photo.jpg`).

## 2. How to Add or Remove Pages

To add a new page (e.g., `about-me.html`):
1. Create a new file in the main/root directory called `about-me.html`.
2. Add the following at the very top:
```yaml
---
layout: default
title: About Me
---
```
3. Below that, write your page content! (You don't need to copy the navigation menu or footer; Jekyll does it for you!).

## 3. How to Work Locally (For Advanced Students using Git)

If you'd like to work on your computer:
1. Open your terminal or Git Bash.
2. Clone the repository:
   `git clone https://github.com/your-username/your-repo-name.git`
3. Enter the folder: `cd your-repo-name`
4. Add your new posts in the `_posts` folder.
5. Push your changes back to GitHub to publish:
   ```bash
   git add .
   git commit -m "Added a new blog post"
   git push origin main
   ```
   *Within a few minutes, GitHub Pages will automatically rebuild and publish your site!*
