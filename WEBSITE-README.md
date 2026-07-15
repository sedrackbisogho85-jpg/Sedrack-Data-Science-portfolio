# Portfolio Website Guide

## Overview

This is a professional, clean portfolio website built with pure HTML, CSS, and JavaScript. No frameworks or AI icons—just clean, minimalist design.

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/sedrackbisogho85-jpg/Sedrack-Data-Science-portfolio.git
cd Sedrack-Data-Science-portfolio
git checkout website
```

### 2. Open in VS Code

```bash
code .
```

### 3. Open index.html in your browser
- Right-click on `index.html` → "Open with Live Server" (if you have Live Server extension)
- Or simply double-click `index.html` to open in default browser

---

## How to Edit Your Website

### 1. **Update Your Photo**

- Add your profile photo to the `assets/` folder
- Name it: `profile-photo.jpg`
- Make sure it's square format (e.g., 600x600px)

### 2. **Edit Personal Information in `index.html`**

Open `index.html` and find these sections to edit:

#### Hero Section
```html
<h1>Hi, I'm Sedrack</h1>
```
Replace "Sedrack" with your name.

```html
<p class="subtitle">Data Science & Analytics Professional</p>
```
Update your professional title.

```html
<p class="description">Transforming data into actionable insights through Python, SQL, and Power BI</p>
```
Update your description.

#### About Section
Find and edit:
```html
<p>My background in [ADD YOUR BACKGROUND HERE] has given me a unique perspective...</p>
```

Update the highlights:
```html
<li>Experience with [NUMBER] years in data science and analytics</li>
<li>Successfully completed [NUMBER] projects across various industries</li>
```

### 3. **Add Your Projects**

In the Projects section, there are 3 project card templates. Edit each one:

```html
<div class="project-card">
    <div class="project-header">
        <h3>Project Title 1</h3>
    </div>
    <p class="project-description">Brief description of your project...</p>
    <div class="project-tech">
        <span class="tech-tag">Python</span>
        <span class="tech-tag">Pandas</span>
        <span class="tech-tag">Matplotlib</span>
    </div>
    <div class="project-links">
        <a href="#" class="project-link">View Project</a>
        <a href="#" class="project-link">GitHub</a>
    </div>
</div>
```

**Example of how to customize:**
```html
<h3>Sales Data Analysis Dashboard</h3>
<p class="project-description">Analyzed 2 years of sales data to identify trends and optimize inventory management, resulting in 15% cost reduction.</p>
<div class="project-tech">
    <span class="tech-tag">Python</span>
    <span class="tech-tag">Pandas</span>
    <span class="tech-tag">Power BI</span>
</div>
<div class="project-links">
    <a href="https://link-to-project.com" class="project-link">View Project</a>
    <a href="https://github.com/your-repo/project1" class="project-link">GitHub</a>
</div>
```

### 4. **Update Contact Information**

Find the Contact section and update:

```html
<a href="mailto:your.email@example.com">your.email@example.com</a>
```

```html
<a href="https://linkedin.com/in/your-profile" target="_blank">linkedin.com/in/your-profile</a>
```

```html
<a href="https://github.com/sedrackbisogho85-jpg" target="_blank">github.com/sedrackbisogho85-jpg</a>
```

### 5. **Update Skills Section**

Add your actual skills:

```html
<div class="skill-category">
    <h3>Programming</h3>
    <ul>
        <li>Python</li>
        <li>SQL</li>
        <li>R</li>
    </ul>
</div>
```

---

## File Structure

```
website/
├── index.html              # Main website file (EDIT THIS)
├── WEBSITE-README.md       # This guide
├── css/
│   └── style.css          # All styling (Colors, Layout)
├── js/
│   └── script.js          # Interactive features
└── assets/
    └── profile-photo.jpg  # ADD YOUR PROFILE PHOTO HERE
```

---

## Customizing Colors

Edit `css/style.css` to change the color scheme:

```css
/* Hero Section Background */
.hero {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

/* Button Colors */
.btn-primary {
    background-color: #3498db;
}
```

### Popular Color Schemes

**Professional Blue:**
- Primary: `#3498db`
- Secondary: `#2c3e50`
- Gradient: `linear-gradient(135deg, #3498db 0%, #2c3e50 100%)`

**Modern Purple:**
- Primary: `#667eea`
- Secondary: `#764ba2`
- Gradient: `linear-gradient(135deg, #667eea 0%, #764ba2 100%)`

**Tech Green:**
- Primary: `#27ae60`
- Secondary: `#1e8449`
- Gradient: `linear-gradient(135deg, #27ae60 0%, #1e8449 100%)`

**Professional Dark:**
- Primary: `#2c3e50`
- Secondary: `#34495e`
- Gradient: `linear-gradient(135deg, #2c3e50 0%, #34495e 100%)`

---

## How to Host Your Website

### Option 1: GitHub Pages (FREE & RECOMMENDED)

1. Go to your repository: https://github.com/sedrackbisogho85-jpg/Sedrack-Data-Science-portfolio
2. Click **Settings**
3. Scroll down to **GitHub Pages**
4. Select **Source**: Choose the `website` branch
5. Click **Save**
6. Your site will be live at:
   ```
   https://sedrackbisogho85-jpg.github.io/Sedrack-Data-Science-portfolio/
   ```

### Option 2: Netlify (FREE, Very Easy)

1. Go to https://netlify.com
2. Click **New site from Git**
3. Connect your GitHub account
4. Select this repository
5. Select branch: `website`
6. Click **Deploy**

### Option 3: Vercel (FREE, Optimized)

1. Go to https://vercel.com
2. Click **Import Project**
3. Import from GitHub
4. Select this repository
5. Deploy

---

## Quick Edits Checklist

Before sharing your portfolio, make sure to:

- [ ] Replace profile photo in `assets/profile-photo.jpg`
- [ ] Update name in Hero section
- [ ] Update professional title
- [ ] Update About section with your background
- [ ] Add your 3+ best projects with descriptions
- [ ] Update all project links to real projects
- [ ] Update Skills section with your actual technologies
- [ ] Update contact information (Email, LinkedIn, GitHub)
- [ ] Test all links work correctly
- [ ] Check how it looks on mobile (F12 → Toggle Device Toolbar)
- [ ] Deploy to GitHub Pages or hosting service
- [ ] Add portfolio link to your LinkedIn profile

---

## Adding More Projects

Want to add more than 3 projects? Simply copy this template and paste it in the projects section:

```html
<div class="project-card">
    <div class="project-header">
        <h3>Your Project Name</h3>
    </div>
    <p class="project-description">Your project description here.</p>
    <div class="project-tech">
        <span class="tech-tag">Tech1</span>
        <span class="tech-tag">Tech2</span>
        <span class="tech-tag">Tech3</span>
    </div>
    <div class="project-links">
        <a href="https://your-project-link.com" class="project-link">View Project</a>
        <a href="https://github.com/your-username/project-repo" class="project-link">GitHub</a>
    </div>
</div>
```

---

## Website Features

✓ **Responsive Design** - Works on mobile, tablet, desktop
✓ **Smooth Navigation** - Smooth scrolling between sections
✓ **Contact Form** - Let people reach you
✓ **Project Showcase** - Display your best work
✓ **Skills Section** - Highlight your technologies
✓ **Professional Animations** - Fade-in effects on project cards
✓ **Scroll-to-Top Button** - Easy navigation
✓ **No Dependencies** - Pure HTML, CSS, JavaScript
✓ **Fast Loading** - No external frameworks

---

## LinkedIn Integration

Once your website is live:

1. Go to your LinkedIn profile
2. Click **Edit profile**
3. Scroll to **Websites** section
4. Click the **+ icon** to add a website
5. Paste your portfolio URL:
   ```
   https://sedrackbisogho85-jpg.github.io/Sedrack-Data-Science-portfolio/
   ```
6. Click **Save**

Now people can visit your portfolio directly from your LinkedIn profile!

---

## Tips for Success

1. **Keep It Updated** - Add new projects regularly
2. **Use Professional Photos** - Quality matters
3. **Write Clear Descriptions** - Show the impact of your work
4. **Include Metrics** - "Improved efficiency by 20%" is better than "improved efficiency"
5. **Link Everything** - Connect to your GitHub repos and live projects
6. **Mobile First** - Always check how it looks on your phone
7. **Update Contact Info** - Make sure email and LinkedIn are correct

---

## Troubleshooting

### Photo not showing?
- Make sure file is named exactly: `profile-photo.jpg`
- Make sure it's in the `assets/` folder
- Make sure the image format is JPG (not PNG or other formats)

### Website not working after editing?
- Check for typos in HTML tags
- Make sure all `<div>` tags are closed
- Use VS Code's bracket matching to find unclosed tags

### Want to change colors?
- Edit `css/style.css`
- Look for color codes like `#667eea` or `#764ba2`
- Replace with your preferred color codes

---

## Need More Help?

- Check out the HTML structure in `index.html`
- Read through `css/style.css` for styling options
- All code is commented and easy to understand
- Feel free to modify anything to match your style!

---

**Your portfolio website is ready! Start editing and make it yours! 🚀**
