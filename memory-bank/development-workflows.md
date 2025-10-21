# Development Workflows

## Initial Setup

### Prerequisites
- **Node.js**: Version 16 or higher (check `.node-version` file)
- **Hugo**: Version 0.123.8 (for consistency with Netlify)
- **Git**: For version control
- **npm or yarn**: Package manager

### First-Time Setup
```bash
# Clone the repository
git clone git@github.com:laurentqro/cca-website.git
cd cca-website

# Install dependencies
npm install

# Initialize Git submodules (for theme)
git submodule update --init --recursive
```

### Verify Installation
```bash
# Check Hugo version
hugo version

# Check Node.js version
node --version

# Verify dependencies
npm list
```

## Local Development

### Starting Development Server
```bash
# Standard development server
hugo server

# With drafts visible (recommended for development)
hugo server -D

# With drafts and without fast render (forces full rebuild)
hugo server -D --disableFastRender

# Custom port
hugo server -p 1314
```

**Development URL**: http://localhost:1313

### Development Features
- **Live Reload**: Browser automatically refreshes on file changes
- **Draft Content**: Use `-D` flag to see draft content
- **Fast Render**: Incremental rebuilds (disable with `--disableFastRender` if issues occur)

### Watching for Changes
Hugo automatically watches:
- Content files (`content/**`)
- Layout files (`themes/cca/layouts/**`)
- Static assets (`static/**`, `themes/cca/static/**`)
- CSS files (`themes/cca/assets/css/**`)
- Configuration (`config.toml`)

## Building for Production

### Clean Production Build
```bash
# Full production build
hugo --gc --minify --baseURL https://cca-mc.com

# With additional cleanup
rm -rf public resources
hugo --gc --minify --baseURL https://cca-mc.com
```

**Build Flags:**
- `--gc`: Garbage collection (removes unused cache files)
- `--minify`: Minifies HTML, CSS, JS, JSON, XML
- `--baseURL`: Sets absolute URLs for production

### Build Output
- **Location**: `public/` directory
- **Contents**: Complete static site ready for deployment
- **Size**: Optimized and minified assets

### Validating Build
```bash
# Check for missing resources or warnings
hugo --printPathWarnings

# Build with verbose output
hugo --gc --minify --baseURL https://cca-mc.com --verbose
```

## CSS Development

### Tailwind CSS Workflow
```bash
# CSS is automatically processed during Hugo server/build
# No separate watch command needed

# Input file: themes/cca/assets/css/styles.css
# Config: themes/cca/assets/css/tailwind.config.js
# Output: Generated in resources/_gen/assets/css/
```

### Adding Tailwind Utilities
1. Edit `themes/cca/assets/css/styles.css`
2. Add Tailwind classes to templates
3. Hugo server auto-rebuilds CSS
4. Browser live-reloads

### Custom CSS
Add custom styles in `themes/cca/assets/css/styles.css`:
```css
@layer components {
  .custom-class {
    @apply text-lg font-bold;
  }
}
```

## Template Development

### Template Locations
- Base templates: `themes/cca/layouts/_default/`
- Page-specific: `themes/cca/layouts/projets/`, `themes/cca/layouts/contact/`
- Partials: `themes/cca/layouts/partials/`
- Homepage: `themes/cca/layouts/index.html`

### Template Development Tips
- Keep logic minimal in templates
- Extract reusable components to partials
- Use two-space indentation
- Test with and without content

### Debugging Templates
```bash
# Enable verbose template debugging
hugo server --templateMetrics --templateMetricsHints

# Print template execution time
hugo server --debug
```

## Testing

### Manual Testing Checklist
Since there are no automated tests, manually verify:

**Build Validation:**
- [ ] Run `hugo --printPathWarnings` without errors
- [ ] Check `public/` directory is generated
- [ ] Verify CSS is compiled (check `resources/_gen/`)

**Visual Testing:**
- [ ] Homepage loads correctly
- [ ] Project grid displays all projects
- [ ] Individual project pages render
- [ ] Images load properly
- [ ] PDFs are accessible
- [ ] Contact page displays
- [ ] Cabinet/about page displays
- [ ] Mobile responsive layout works

**Functionality Testing:**
- [ ] Navigation works
- [ ] Links are not broken
- [ ] Plausible analytics script loads
- [ ] Netlify Identity (if testing CMS)

**Cross-Browser Testing:**
- [ ] Chrome/Chromium
- [ ] Firefox
- [ ] Safari
- [ ] Mobile browsers

### Local Testing with Production Build
```bash
# Build for production
hugo --gc --minify --baseURL http://localhost:8080

# Serve from public directory
cd public
python3 -m http.server 8080
# OR
npx serve -p 8080
```

## Git Workflow

### Branch Strategy
- `main`: Production branch
- Feature branches: `feature/<name>`
- Bugfix branches: `fix/<name>`

### Commit Guidelines
- Concise, imperative commit messages
- English or French
- Group related changes together
- Examples:
  - "Add heliport project to portfolio"
  - "Update contact page address"
  - "Fix responsive grid on mobile"

### Pre-Commit Checklist
- [ ] Test locally with `hugo server`
- [ ] Build succeeds without warnings
- [ ] Visual review in browser
- [ ] No console errors
- [ ] Commit message is clear

### Pushing Changes
```bash
# Add changes
git add .

# Commit with descriptive message
git commit -m "Update office address in header"

# Push to remote
git push origin main
```

## Deployment

### Netlify Automatic Deployment
1. Push commits to GitHub `main` branch
2. Netlify webhook triggers automatically
3. Netlify runs build command from `netlify.toml`
4. Site deploys to CDN
5. Cache invalidated
6. Live at https://cca-mc.com

### Netlify Build Settings
- **Build Command**: See `netlify.toml`
- **Hugo Version**: 0.123.8 (specified in `netlify.toml`)
- **Node Version**: See `.node-version`
- **Publish Directory**: `public/`

### Deploy Previews
- **Pull Requests**: Automatic deploy previews
- **Branch Deploys**: Configure in Netlify settings
- **Preview URL**: Provided by Netlify

### Manual Deploy (if needed)
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login to Netlify
netlify login

# Deploy
netlify deploy --prod
```

### Post-Deploy Verification
- [ ] Site loads at https://cca-mc.com
- [ ] No 404 errors
- [ ] Images load correctly
- [ ] CSS styles applied
- [ ] Navigation works
- [ ] Analytics tracking active

## Updating public/ Directory

### When to Update
- Before major releases
- After significant changes
- When explicitly required

### How to Update
```bash
# Clean previous build
rm -rf public resources

# Generate fresh build
hugo --gc --minify --baseURL https://cca-mc.com

# Commit updated public directory
git add public
git commit -m "Update public directory after [change description]"
git push origin main
```

**Note**: The `public/` directory is committed for compatibility purposes.

## Troubleshooting

### Common Issues

**CSS not updating:**
```bash
# Clear Hugo cache
hugo --gc
rm -rf resources

# Restart server
hugo server -D --disableFastRender
```

**Images not showing:**
- Check file paths in front matter
- Verify files exist in project directory
- Check file name spelling and case

**Build fails:**
```bash
# Check for detailed errors
hugo --verbose

# Validate file paths
hugo --printPathWarnings
```

**Port already in use:**
```bash
# Use different port
hugo server -p 1314
```

### Getting Help
- Review Hugo documentation: https://gohugo.io/documentation/
- Check Tailwind docs: https://tailwindcss.com/docs
- Review AGENTS.md for project-specific guidelines

## Performance Monitoring

### Build Time
```bash
# Monitor build performance
hugo --templateMetrics

# Detailed timing
hugo --templateMetrics --templateMetricsHints
```

### Site Performance
- Use browser DevTools
- Check Lighthouse scores
- Monitor Plausible Analytics for load times

## Dependency Updates

### Updating npm Packages
```bash
# Check for outdated packages
npm outdated

# Update packages (carefully)
npm update

# Test thoroughly after updates
hugo server -D
```

### Updating Hugo
- Check compatibility with Hugo 0.123.8
- Test in local environment first
- Update `netlify.toml` if changing version

## Content Management via CMS

### Accessing Netlify CMS
1. Navigate to https://cca-mc.com/admin/
2. Login with Netlify Identity
3. Make content changes
4. Save (commits to Git)
5. Site rebuilds automatically

### CMS Configuration Changes
- Edit `static/admin/config.yml`
- Test locally before committing
- Document changes in commit message
