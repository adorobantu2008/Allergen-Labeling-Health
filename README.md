# Restaurant Allergen Labeling Advocacy Website

A professional advocacy website promoting mandatory allergen labeling in restaurants, built for a Health Education SSL Project.

## About

This website advocates for Maryland to follow California's lead in requiring restaurant chains to disclose allergen information on their menus. The site presents compelling statistics, addresses challenges, and provides clear calls to action for individuals, families, and government officials.

## Features

- **Modern Black Theme**: Professional dark design with green accents
- **Fully Responsive**: Works perfectly on desktop, tablet, and mobile devices
- **Smooth Navigation**: Sticky header with smooth scrolling to sections
- **Comprehensive Information**: Statistics, facts, position statements, and sources
- **Call to Action**: Clear guidance for different audiences
- **Accessibility**: Semantic HTML and readable typography

## Hosting on GitHub Pages

### Step 1: Create a GitHub Repository

1. Go to [GitHub](https://github.com) and sign in
2. Click the "+" icon in the top right and select "New repository"
3. Name your repository (e.g., `allergen-labeling-advocacy`)
4. Make it public
5. Click "Create repository"

### Step 2: Upload Your Files

#### Option A: Using GitHub Web Interface
1. In your new repository, click "uploading an existing file"
2. Drag and drop these files:
   - `index.html`
   - `styles.css`
   - `README.md`
3. Scroll down and click "Commit changes"

#### Option B: Using Git Command Line
```bash
cd /Users/andreidorobantu/ROSTOW
git init
git add index.html styles.css README.md
git commit -m "Initial commit: Restaurant allergen labeling advocacy site"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. In your repository, click "Settings"
2. Scroll down to "Pages" in the left sidebar
3. Under "Source", select "main" branch
4. Click "Save"
5. Wait a few minutes for deployment
6. Your site will be live at: `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`

## Project Structure

```
/
├── index.html          # Main HTML file with all content
├── styles.css          # All styling and responsive design
└── README.md          # This file with instructions
```

## Customization

### Colors
The color scheme is defined in CSS variables at the top of `styles.css`:
- `--accent-primary: #00ff88` - Main accent color (bright green)
- `--accent-secondary: #00cc6f` - Secondary accent
- `--bg-primary: #0a0a0a` - Main background (near black)

### Content
All content can be edited directly in `index.html`. The structure is clearly labeled with HTML comments for easy navigation.

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers

## Credits

Created as part of a Health Education SSL Project advocating for safer dining experiences through mandatory allergen labeling in restaurants.

## Sources

All statistics and facts are properly cited with MLA format. See the Sources section at the bottom of the website for complete citations.

## License

This project is created for educational purposes as part of an SSL project.
