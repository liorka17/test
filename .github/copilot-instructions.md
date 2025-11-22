# Copilot Instructions for Portfolio Website

This is a sample website project for practicing Git workflow with commits and branches.

## Project Overview

A multi-page portfolio website built with vanilla HTML, CSS, and JavaScript. Features a home page, about section, project showcase, and contact form with Hebrew (RTL) language support.

## Key Files

- **index.html** - Homepage with hero section
- **pages/** - Individual pages (about, projects, contact)
- **styles/main.css** - All styling (responsive design, RTL support)
- **js/main.js** - Form handling, smooth scrolling, navigation highlighting
- **README.md** - Complete project documentation

## Common Git Workflows to Practice

### Creating a feature branch
```bash
git branch feature/your-feature-name
git checkout feature/your-feature-name
# or: git checkout -b feature/your-feature-name
```

### Making commits
```bash
git add .
git commit -m "Feature: add new section"
```

### Merging branches
```bash
git checkout main
git merge feature/your-feature-name
```

### Viewing history
```bash
git log
git log --oneline --graph --all
```

## Suggested Practice Tasks

1. **Add a testimonials section** to the homepage
2. **Create a blog page** with sample posts
3. **Add a dark mode toggle** in JavaScript
4. **Improve mobile responsiveness** in CSS
5. **Add form validation** in JavaScript
6. **Create a sidebar navigation** for mobile

Each task should be done on a separate branch and merged to main when complete.

## Project Structure

- Responsive design using CSS Grid and Flexbox
- RTL support for Hebrew text
- Form validation with JavaScript
- Active navigation highlighting
- Scroll animations for elements

## Tips for Git Practice

- Commit frequently with descriptive messages
- Use meaningful branch names (feature/*, bugfix/*, etc.)
- Always create branches from main
- Test changes before committing
- Write clear commit messages
