# Shrikar Sortur's Portfolio

A modern, responsive portfolio website built with HTML, CSS, and vanilla JavaScript. Features dark/light theme toggle, typing animation, and interactive sections.

## Project Structure

```
portfolio/
├── index.html           # Main portfolio file
├── public/              # Static assets
│   └── resume.pdf       # Your resume (add your PDF here)
└── README.md           # This file
```

## Features

✨ **Modern Design**
- Clean, minimal UI with gradient accents
- Dark & Light theme toggle
- Fully responsive (mobile, tablet, desktop)

🎯 **Interactive Components**
- Typing animation for hero subtitle
- Smooth scroll navigation with active highlighting
- Hover effects on cards and buttons
- Profile photo upload support

📄 **Resume Management**
- Local storage-based resume upload
- One-click download functionality
- Profile photo customization
- Browser-based storage (no server needed)

## How to Use

### 1. Open with Live Server

In VS Code:
1. Install **Live Server** extension (if not already installed)
2. Right-click on `index.html` → **Open with Live Server**
3. Your portfolio will open in the browser

### 2. Add Your Resume

1. Place your resume PDF in the `public/` folder
2. Name it `resume.pdf`
3. Click the **Resume** button to download

Alternatively:
1. Click **⚙️ Update** button
2. Upload your resume via the modal
3. It will be saved in browser's local storage

### 3. Add Your Profile Photo

1. Click **⚙️ Update** button
2. Upload your profile photo (JPG/PNG)
3. It will be displayed in the avatar circle

## Customization

Edit `index.html` to:
- Change colors (CSS variables at top)
- Update personal information
- Add/remove projects
- Modify social links
- Edit skill badges

### CSS Variables (Color Theme)

```css
:root {
  --bg: #08080f;           /* Background */
  --accent: #8b5cf6;       /* Primary purple */
  --accent2: #06d6a0;      /* Secondary teal */
}
```

## Tech Stack

- **HTML5** - Semantic markup
- **CSS3** - Flexbox, Grid, Animations
- **Vanilla JavaScript** - No dependencies
- **LocalStorage** - Resume & photo storage

## Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari, Chrome Android)

## Tips

💡 **Smooth Scrolling** - Click nav buttons to smoothly scroll to sections

🎨 **Theme Toggle** - Click the sun/moon icon (top right) to switch themes

📸 **Photo Upload** - Supports JPG, PNG formats (recommended: square image)

📄 **Resume Upload** - Only PDF files accepted

## Next Steps

1. Add your actual resume to `public/resume.pdf`
2. Upload your profile photo via the Update button
3. Update personal information
4. Deploy to GitHub Pages or a web host

## Deploying the Portfolio

### GitHub Pages
1. Create a new GitHub repository and push the `portfolio/` folder to `main`.
2. In the repository settings, enable **GitHub Pages** from the `main` branch.
3. Set the site folder to `/` and save.
4. Your site will be available at `https://<your-username>.github.io/<repository-name>/`.

### Netlify or Vercel
1. Connect your GitHub repository.
2. Use the `portfolio/` folder as the deployment root.
3. No build command is required for this static site.
4. Set the publish directory to `/`.

---

**Ready to go live?** Your portfolio is fully functional and can be deployed to:
- GitHub Pages (free)
- Netlify (free)
- Vercel (free)
- Any static web host
