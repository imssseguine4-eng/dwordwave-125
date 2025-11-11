# Meadow - Static Blog

This is a simple, clean, and responsive static blog website built with pure HTML and CSS. It's designed to be easily hosted on free static hosting platforms like Netlify, Vercel, GitHub Pages, etc.

## Blog Details

*   **Blog Name:** Meadow
*   **Theme:** GreenSoul
*   **Language:** English
*   **Font:** Inter (Sans-Serif)
*   **Tone of Voice:** Friendly & Casual

## Features

*   **Fully Responsive:** Mobile-first design that adapts to all screen sizes using CSS Flexbox and Grid.
*   **SEO Optimized:** Clean, semantic HTML structure with proper use of header tags, meta descriptions, and keywords.
*   **Pure HTML & CSS:** No JavaScript, frameworks, or external dependencies. This ensures fast loading times and simplicity.
*   **Multi-Page Structure:** Includes a homepage, offers, about, contact, and individual article pages.
*   **Easy to Customize:** The entire styling is contained in a single `styles.css` file, making it easy to change colors, fonts, and layouts.

## File Structure

```
/
├── index.html                # Homepage
├── offers.html               # Offers landing page
├── about.html                # About page
├── contact.html              # Contact page
├── styles.css                # All CSS styles
├── categories/
│   ├── checkers.html         # Checkers category page
│   ├── shoprite.html       # Shoprite category page
│   ├── pick-n-pay.html     # Pick n Pay category page
│   ├── woolworths.html     # Woolworths category page
│   └── spar.html           # Spar category page
└── articles/
    ├── checkers-smart-shopping-guide.html
    ├── mastering-shoprite-weekly-deals.html
    ├── navigating-pick-n-pay-specials.html
    ├── woolworths-quality-savings.html
    └── your-community-spar-savings.html
```

## How to Deploy

1.  Clone or download this repository.
2.  Choose a static hosting provider (e.g., Netlify, Vercel, GitHub Pages).
3.  Drag and drop the entire project folder into the provider's deployment interface, or connect your Git repository for automatic deployments.
4.  Your site will be live in minutes!

## Customization

*   **Content:** Edit the `.html` files to change the text, articles, and page information.
*   **Styling:** Open `styles.css` to modify the color scheme, fonts, spacing, and other visual elements. The CSS variables at the top of the file make it easy to change the core theme colors.
