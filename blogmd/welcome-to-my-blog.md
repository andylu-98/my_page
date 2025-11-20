---
title: Welcome to My Blog
date: 2025-11-20
author: Andy Lu
excerpt: This is my first blog post! Learn about the brutalism-style blog system and how to add your own posts.
tags: [welcome, tutorial, brutalism]
---

# Welcome to My Brutalism Blog!

This is a **brutalism-style blog** built with pure HTML, CSS, and JavaScript. It features vibrant colors, bold typography, and a raw aesthetic that breaks conventional design rules.

## Features

- **Markdown Parsing**: Write your posts in simple markdown format
- **Dynamic Loading**: Posts are automatically loaded from the `/blogmd` folder
- **Brutalism Design**: Bold borders, vibrant colors, asymmetric layouts
- **No Build Process**: Pure static HTML with client-side rendering

## How to Add a New Blog Post

Creating a new blog post is simple! Just follow these steps:

### 1. Create a Markdown File

Create a new `.md` file in the `/blogmd` folder with a unique slug name (e.g., `my-awesome-post.md`).

### 2. Add Frontmatter

Start your file with YAML frontmatter between `---` markers:

```markdown
---
title: Your Post Title
date: 2025-11-20
author: Your Name
excerpt: A short description of your post (shown on the blog list page)
tags: [tag1, tag2, tag3]
---
```

### 3. Write Your Content

After the frontmatter, write your content in markdown:

```markdown
# Main Heading

This is a paragraph with **bold** and *italic* text.

## Subheading

- List item 1
- List item 2

> This is a blockquote

[Link to something](https://example.com)
```

### 4. Update index.json

Add an entry to `/blogmd/index.json`:

```json
{
  "posts": [
    {
      "slug": "your-post-slug",
      "title": "Your Post Title",
      "date": "2025-11-20",
      "author": "Your Name",
      "excerpt": "Short description",
      "tags": ["tag1", "tag2"]
    }
  ]
}
```

## Markdown Formatting Examples

Here are all the supported markdown elements:

### Text Formatting

You can use **bold text**, *italic text*, and ***bold italic*** text.

### Lists

Unordered list:
- First item
- Second item
- Third item

Ordered list:
1. First step
2. Second step
3. Third step

### Links and Code

Check out [my website](/) for more information.

Inline code: `const greeting = "Hello World!"`

Code block:
```javascript
function greet(name) {
  return `Hello, ${name}!`;
}

console.log(greet("World"));
```

### Blockquotes

> "Design is not just what it looks like and feels like. Design is how it works."
> — Steve Jobs

### Horizontal Rules

You can add dividers:

---

### Tables

| Feature | Status |
|---------|--------|
| Markdown | ✅ |
| Brutalism | ✅ |
| Vibrant Colors | ✅ |
| Dynamic Loading | ✅ |

## The Brutalism Aesthetic

This blog embraces **brutalism** in web design:

- **Bold Borders**: Thick, prominent borders everywhere
- **Vibrant Colors**: Hot pink, electric cyan, bright yellow, lime green
- **High Contrast**: Black backgrounds with bright text
- **Raw Typography**: Monospace fonts, uppercase text
- **Asymmetry**: Slight rotations and unconventional layouts
- **Honest Materials**: No gradients or subtle effects—just pure, bold design

## What's Next?

Start writing your own posts! The system will automatically:
- Fetch all posts from `/blogmd/`
- Display them on the blog list page
- Parse markdown into beautiful HTML
- Apply the brutalism styling

**Happy blogging!** 🎨
