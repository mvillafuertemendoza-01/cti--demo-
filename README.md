# Acme Marketing Site

A fast, modern marketing site built with Astro and optimized for Netlify deployment. Features a blog with RSS feed, Netlify Forms integration, and full SEO optimization.

## Features

- **Static Site Generation**: Built with Astro for optimal performance
- **Blog System**: Markdown-based blog with content collections
- **RSS Feed**: Auto-generated RSS feed at `/rss.xml`
- **Netlify Forms**: Contact form with spam protection (honeypot field)
- **SEO Optimized**: Sitemap, meta tags, Open Graph, and Twitter cards
- **Responsive Design**: Tailwind CSS with mobile-first approach
- **Fast Loading**: Minimal JavaScript, optimized assets

## Pages

- **Home** (`/`) - Landing page with hero, features preview, and CTA
- **Features** (`/features`) - Detailed feature showcase with comparison table
- **Pricing** (`/pricing`) - Pricing plans with FAQ section
- **Blog** (`/blog`) - Blog index with all posts
- **Blog Post** (`/blog/[slug]`) - Individual blog post template
- **Contact** (`/contact`) - Contact form with Netlify Forms
- **Contact Success** (`/contact-success`) - Form submission confirmation

## Tech Stack

- [Astro](https://astro.build/) - Static site generator
- [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS framework
- [Netlify](https://www.netlify.com/) - Hosting and form handling

## Local Development

### Prerequisites

- Node.js 18+ (20 recommended)
- npm or yarn

### Setup

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd astro-marketing-site
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open [http://localhost:4321](http://localhost:4321) in your browser.

### Available Scripts

| Command         | Action                                       |
|-----------------|----------------------------------------------|
| `npm run dev`   | Start development server at `localhost:4321` |
| `npm run build` | Build production site to `./dist/`           |
| `npm run preview` | Preview production build locally           |

## Building for Production

```bash
npm run build
```

This generates a static site in the `dist/` directory.

## Deploying to Netlify

### Option 1: Deploy via Netlify CLI

1. Install Netlify CLI:
   ```bash
   npm install -g netlify-cli
   ```

2. Login to Netlify:
   ```bash
   netlify login
   ```

3. Initialize and deploy:
   ```bash
   netlify init
   netlify deploy --prod
   ```

### Option 2: Deploy via Git

1. Push your code to GitHub, GitLab, or Bitbucket.

2. Log in to [Netlify](https://app.netlify.com/).

3. Click "Add new site" > "Import an existing project".

4. Connect your repository.

5. Netlify will auto-detect the build settings from `netlify.toml`:
   - Build command: `npm run build`
   - Publish directory: `dist`

6. Click "Deploy site".

### Option 3: Drag and Drop

1. Build your site locally:
   ```bash
   npm run build
   ```

2. Go to [Netlify Drop](https://app.netlify.com/drop).

3. Drag the `dist` folder to deploy.

## Configuration

### Site URL

Update the site URL in `astro.config.mjs`:

```javascript
export default defineConfig({
  site: 'https://your-actual-domain.com',
  // ...
});
```

Also update `public/robots.txt` with your sitemap URL.

### Netlify Forms

The contact form is pre-configured for Netlify Forms. When deployed to Netlify, form submissions will appear in your Netlify dashboard under "Forms".

Form features:
- Spam protection via honeypot field
- Success redirect to `/contact-success`
- Fields: First Name, Last Name, Email, Company, Subject, Message

### Adding Blog Posts

Create new Markdown files in `src/content/blog/`:

```markdown
---
title: "Your Post Title"
description: "A brief description of your post"
pubDate: 2024-03-01
author: "Author Name"
image: "https://example.com/image.jpg"
tags: ["tag1", "tag2"]
---

Your content here...
```

### Customizing Colors

Edit the primary color palette in `tailwind.config.mjs`:

```javascript
theme: {
  extend: {
    colors: {
      primary: {
        50: '#f0f9ff',
        // ... customize your colors
        900: '#0c4a6e',
      }
    }
  }
}
```

## Project Structure

```
/
├── public/
│   ├── favicon.svg
│   ├── og-default.png
│   └── robots.txt
├── src/
│   ├── components/
│   │   ├── Footer.astro
│   │   ├── Header.astro
│   │   └── SEO.astro
│   ├── content/
│   │   ├── blog/
│   │   │   └── *.md
│   │   └── config.ts
│   ├── layouts/
│   │   ├── BlogPost.astro
│   │   └── Layout.astro
│   ├── pages/
│   │   ├── blog/
│   │   │   ├── index.astro
│   │   │   └── [...slug].astro
│   │   ├── contact.astro
│   │   ├── contact-success.astro
│   │   ├── features.astro
│   │   ├── index.astro
│   │   ├── pricing.astro
│   │   └── rss.xml.js
│   └── styles/
│       └── global.css
├── astro.config.mjs
├── netlify.toml
├── package.json
├── tailwind.config.mjs
└── tsconfig.json
```

## SEO Features

- **Sitemap**: Auto-generated at `/sitemap-index.xml`
- **RSS Feed**: Available at `/rss.xml`
- **Meta Tags**: Configurable per page
- **Open Graph**: Full support for social sharing
- **Twitter Cards**: Large image card format
- **Canonical URLs**: Automatically set

## License

MIT License - feel free to use this template for your own projects.
