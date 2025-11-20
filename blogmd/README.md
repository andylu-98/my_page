# Blog Post Format

This folder contains all blog posts in Markdown format. Each blog post follows a specific format to ensure proper parsing and display.

## File Naming Convention

- Use lowercase letters and hyphens for file names
- File name becomes the URL slug: `my-post.md` → `/blog/post.html?slug=my-post`
- Examples: `first-post.md`, `learning-react.md`, `2025-review.md`

## Blog Post Format

Each blog post must follow this structure:

```markdown
---
title: Your Post Title Here
date: YYYY-MM-DD
author: Author Name
excerpt: A brief summary of your post (1-2 sentences, shown on blog list page)
tags: [tag1, tag2, tag3]
---

# Your content starts here

Write your markdown content below the frontmatter.
```

## Frontmatter Fields

**Required fields:**
- `title`: The post title (shown in large text)
- `date`: Publication date in YYYY-MM-DD format
- `author`: Author name
- `excerpt`: Short description (1-2 sentences)

**Optional fields:**
- `tags`: Array of tags/categories (e.g., `[javascript, tutorial, web]`)

## Supported Markdown Elements

- Headings: `#`, `##`, `###`
- Bold: `**bold**`
- Italic: `*italic*`
- Links: `[text](url)`
- Images: `![alt](image-url)`
- Code: `` `inline code` ``
- Code blocks: ` ```language ... ``` `
- Lists: `-` or `1.`
- Blockquotes: `>`
- Horizontal rules: `---`
- Tables: GitHub-flavored markdown tables

## Adding a New Blog Post

1. **Create the markdown file** in `/blogmd/` with your content
2. **Update `index.json`** with the post metadata:

```json
{
  "posts": [
    {
      "slug": "your-file-name",
      "title": "Your Post Title",
      "date": "2025-11-20",
      "author": "Your Name",
      "excerpt": "Short description",
      "tags": ["tag1", "tag2"]
    },
    ... other posts ...
  ]
}
```

3. **Test** by visiting `/blog/` to see your post in the list
4. **Click** to read the full post

## Example Post

See `welcome-to-my-blog.md` for a complete example with all markdown elements.

## Tips

- Keep excerpts short and engaging (under 150 characters)
- Use descriptive slugs that reflect the content
- Add 2-4 relevant tags per post
- Use images sparingly (they get bold pink borders!)
- Test your post locally before publishing
- Sort is automatic (newest posts appear first)

## Troubleshooting

**Post not showing up?**
- Check that the `.md` file exists in `/blogmd/`
- Verify the slug in `index.json` matches the filename (without `.md`)
- Ensure frontmatter is properly formatted with `---` markers
- Check browser console for errors

**Formatting looks wrong?**
- Make sure there's a blank line after the closing `---`
- Verify markdown syntax (especially code blocks)
- Check that tags are in array format: `[tag1, tag2]`

---

Happy blogging! 🎨
