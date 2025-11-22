# Portfolio Website - Sample Project

This is a sample portfolio website project for practicing Git commits and branch management.

## Project Structure

```
.
├── index.html              # Home page
├── pages/
│   ├── about.html         # About page
│   ├── projects.html      # Projects showcase
│   └── contact.html       # Contact form page
├── styles/
│   └── main.css           # Main stylesheet
├── js/
│   └── main.js            # Main JavaScript file
├── assets/                # Images and other assets (empty for now)
└── README.md              # This file
```

## Features

- **Multi-page website** with navigation
- **Responsive design** that works on all devices
- **Hebrew RTL support** for right-to-left text
- **Contact form** with JavaScript validation
- **Modern styling** with CSS Grid and Flexbox
- **Smooth scrolling** and interactive elements

## Pages

1. **Home** (`index.html`) - Landing page with hero section and features
2. **About** (`pages/about.html`) - Information about the developer
3. **Projects** (`pages/projects.html`) - Portfolio of work samples
4. **Contact** (`pages/contact.html`) - Contact form

## How to Use

1. Open `index.html` in your browser to view the website
2. Navigate through different pages using the menu
3. Try submitting the contact form on the contact page

## Getting Started with Git

Initialize a Git repository and create your first commit:

```bash
git init
git add .
git commit -m "Initial portfolio website"
```

Create a new branch to practice:

```bash
git branch feature/add-blog
git checkout feature/add-blog
```

## Making Changes

You can practice by:
- Adding new features (e.g., blog section, testimonials)
- Modifying styles in `styles/main.css`
- Adding new pages in the `pages/` directory
- Updating JavaScript functionality in `js/main.js`

After making changes, commit them:

```bash
git add .
git commit -m "Describe your changes here"
```

Then merge back to main:

```bash
git checkout main
git merge feature/your-feature-name
```

## Browser Compatibility

This project uses modern CSS features and works in:
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)

## Future Enhancements

- Add a blog section
- Implement dark mode
- Add testimonials
- Optimize for mobile devices
- Add animations
