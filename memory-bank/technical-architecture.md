# Technical Architecture

## Core Technology Stack

### Static Site Generator
- **Hugo**: Version 0.123.8 (specified in `netlify.toml`)
- Static site generator written in Go
- Fast build times and excellent performance
- Template-driven content rendering

### Frontend Framework
- **Tailwind CSS**: Utility-first CSS framework
- **PostCSS**: CSS processing pipeline
- No JavaScript framework (vanilla JS where needed)
- Responsive, mobile-first design

### Content Management
- **Netlify CMS**: Git-based headless CMS
- Configuration: `static/admin/config.yml`
- Provides user-friendly interface for content editors
- Changes committed directly to Git repository

## Project Structure

```
cca-website/
├── content/              # Markdown content files
│   ├── projets/         # Project portfolio entries
│   ├── cabinet.md       # About page
│   └── contact/         # Contact page
├── themes/cca/          # Custom Hugo theme
│   ├── assets/css/      # Tailwind/PostCSS sources
│   ├── layouts/         # Go templates
│   └── static/          # Theme-specific assets
├── static/              # Global static assets
│   ├── admin/          # Netlify CMS config
│   └── media/          # Uploaded media files
├── public/             # Generated site output
├── resources/_gen/     # Auto-generated assets (Hugo pipes)
├── config.toml         # Hugo configuration
└── netlify.toml        # Netlify deployment config
```

## Build Pipeline

### Local Development
1. **Dependencies**: Node.js 16+ with npm/yarn
2. **PostCSS Pipeline**: Processes Tailwind CSS
   - Input: `themes/cca/assets/css/styles.css`
   - Config: `themes/cca/assets/css/tailwind.config.js`
   - Output: Optimized CSS in `resources/_gen/`
3. **Hugo Server**: Live reload with draft support
4. **Hot Module Replacement**: CSS changes reflect immediately

### Production Build
1. **Dependency Installation**: `npm install`
2. **Hugo Build**: `hugo --gc --minify --baseURL https://cca-mc.com`
   - `--gc`: Garbage collection of unused cache files
   - `--minify`: Minifies HTML, CSS, JS, JSON, XML
   - Output directory: `public/`
3. **Asset Pipeline**:
   - CSS: PostCSS → Tailwind → Minification
   - Images: Copied as-is (no processing)
   - HTML: Go templates → Minified HTML

## Hosting & Deployment

### Netlify Configuration
- **Platform**: Netlify
- **Build Command**: Specified in `netlify.toml`
- **Hugo Version**: 0.123.8 (pinned)
- **Node Version**: See `.node-version` file
- **Deploy Context**: Production from main branch
- **Domain**: cca-mc.com

### Continuous Deployment
1. Push to GitHub repository
2. Netlify webhook triggers build
3. Hugo generates static site
4. Deploy to CDN
5. Cache invalidation
6. SSL/HTTPS automatic

## Analytics & Monitoring
- **Plausible Analytics**: Privacy-friendly analytics
- Integrated via script in base template
- No cookies, GDPR compliant

## Authentication
- **Netlify Identity**: User authentication for CMS
- OAuth integration for Git commits
- Role-based access control

## Browser Support
- Modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile responsive design
- Progressive enhancement approach

## Performance Optimizations
- Static HTML pre-generation
- CSS purging via Tailwind (removes unused classes)
- Minification of all assets
- CDN delivery via Netlify
- Image optimization manual (not automatic)

## Dependencies

### Runtime Dependencies
- Node.js packages in `package.json`
- Hugo binary (managed by Netlify)

### Development Dependencies
- PostCSS and plugins
- Tailwind CSS
- Autoprefixer

## Git Configuration
- **Remote**: git@github.com:laurentqro/cca-website.git
- **Submodules**: Theme managed as Git submodule (`.gitmodules`)
- **Ignored Files**: See `.gitignore`

## Docker Support
- `Dockerfile` present for containerized builds
- `.hugo-onbuild.sh` for build hooks
- Optional for local development
