# Barely An Opinion

A minimal, aesthetic blog for books, culture, and literary works. Inspired by professional blog templates with a clean, modern design.

## Features

### Design Elements
- **Featured Post Section**: Highlight your best content with a large hero card
- **Grid Layout**: Beautiful card-based grid for post listings
- **Category Tags**: Organize posts with color-coded category badges
- **Featured Images**: Eye-catching imagery for each post
- **Author Section**: Personalized about widget with avatar
- **Newsletter Integration**: Built-in newsletter signup form
- **Social Links**: Integrated social media icons in navigation and sidebar
- **Sticky Navigation**: Professional navbar that stays visible while scrolling
- **Dark Mode**: Automatic dark mode based on system preferences
- **Fully Responsive**: Looks great on mobile, tablet, and desktop

### Technical Features
- **Pure HTML/CSS**: No frameworks or dependencies
- **Optimized Images**: Lazy loading for better performance
- **Semantic HTML**: Proper SEO and accessibility
- **Fast Loading**: Minimal CSS, optimized assets
- **Clean Code**: Well-organized and documented

## Structure

```
.
├── index.html              # Homepage with featured post, grid, and sidebar
├── style.css              # Comprehensive styling with responsive design
├── posts/
│   ├── _template.html     # Template for new posts
│   └── welcome.html       # Sample blog post
├── .nojekyll              # GitHub Pages configuration
├── LICENSE                # MIT License
└── README.md             # This file
```

## Adding New Posts

### 1. Create the Post File

Copy `posts/_template.html` to create a new post:

```bash
cp posts/_template.html posts/your-new-post.html
```

Edit the file with your content:
- Update the `<title>` and meta description
- Change the `<h1>` heading
- Update the `<time>` datetime and display text
- Add your content in the `.post-content` div

### 2. Add Post to Grid

Add a new post card to the grid in `index.html` inside `<div class="grid">`:

```html
<article class="post-card">
    <div class="post-image">
        <img src="https://images.unsplash.com/photo-YOUR-IMAGE?w=800&h=500&fit=crop" alt="Post cover" loading="lazy">
    </div>
    <div class="post-content">
        <div class="post-meta">
            <span class="category">Essays</span>
            <time datetime="2025-01-20">Jan 20, 2025</time>
        </div>
        <h3><a href="posts/your-new-post.html">Your Post Title</a></h3>
        <p>A brief description of your post.</p>
    </div>
</article>
```

### 3. Update Featured Post (Optional)

To feature a post in the hero section, update the `.featured-post` section in `index.html`:

```html
<section class="featured-post">
    <article class="featured-card">
        <div class="featured-image">
            <img src="YOUR-IMAGE-URL" alt="Cover" loading="lazy">
        </div>
        <div class="featured-content">
            <div class="post-meta">
                <span class="category">Your Category</span>
                <time datetime="YYYY-MM-DD">Month Day, Year</time>
            </div>
            <h2><a href="posts/your-post.html">Post Title</a></h2>
            <p>Post description...</p>
            <a href="posts/your-post.html" class="read-more">Read More →</a>
        </div>
    </article>
</section>
```

## Customization

### Update Social Links

Edit the navigation and footer social links in both `index.html` and post templates:

```html
<a href="https://twitter.com/yourusername">Twitter</a>
<a href="https://github.com/yourusername">GitHub</a>
<a href="mailto:your@email.com">Email</a>
```

### Change Author Info

Update the About widget in `index.html`:

```html
<div class="author-avatar">
    <img src="YOUR-AVATAR-URL" alt="Author">
</div>
<p>Your bio text here...</p>
```

### Modify Colors

Edit CSS variables in `style.css`:

```css
:root {
    --accent: #2563eb;        /* Primary color */
    --accent-hover: #1d4ed8;  /* Hover state */
    /* ... other variables ... */
}
```

### Category Colors

Categories use the `--accent` color by default. To customize individual categories, add specific classes:

```css
.category.reviews { background: #10b981; }
.category.culture { background: #f59e0b; }
.category.books { background: #8b5cf6; }
```

## Finding Images

Free, high-quality images for your posts:
- [Unsplash](https://unsplash.com) - Free stock photos
- [Pexels](https://pexels.com) - Free stock photos and videos
- [Pixabay](https://pixabay.com) - Free images and videos

Use the Unsplash URL pattern in the examples to get optimized images:
```
https://images.unsplash.com/photo-ID?w=WIDTH&h=HEIGHT&fit=crop
```

## Newsletter Integration

The newsletter form currently uses `action="#"`. To integrate with a real newsletter service:

**Mailchimp:**
```html
<form action="https://YOUR-DOMAIN.us1.list-manage.com/subscribe/post?u=XXX&id=YYY" method="post">
```

**Substack:**
```html
<form action="https://YOURNAME.substack.com/subscribe" method="post">
```

**ConvertKit:**
```html
<form action="https://app.convertkit.com/forms/YOUR-FORM-ID/subscriptions" method="post">
```

## Local Development

Run a local server to preview your site:

```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Then visit `http://localhost:8000` in your browser.

## Deployment to GitHub Pages

1. **Commit your changes:**
```bash
git add .
git commit -m "Update blog content"
```

2. **Push to GitHub:**
```bash
git push origin main
```

3. **Enable GitHub Pages:**
   - Go to repository Settings
   - Navigate to Pages
   - Select source: Deploy from branch `main`
   - Save

Your site will be live at `https://barely-an-opinion.github.io`

## Design Philosophy

This blog embraces minimalism without sacrificing functionality. Every element serves a purpose:
- Clean typography for easy reading
- Strategic use of whitespace
- Subtle animations enhance without distraction
- Dark mode for comfortable night reading
- Fast loading with no external dependencies
- No tracking, no analytics, no distractions

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome)

## License

MIT License - See [LICENSE](LICENSE) file for details.

---

Built with care, designed for readers.
