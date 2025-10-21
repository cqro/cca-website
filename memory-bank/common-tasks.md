# Common Tasks

## Adding a New Project

### Step-by-Step Guide

1. **Create Project Directory**
   ```bash
   mkdir -p content/projets/nouveau-projet
   cd content/projets/nouveau-projet
   ```

2. **Create index.md with Front Matter**
   ```yaml
   ---
   title: "Nouveau Projet"
   date: 2023-01-15
   draft: false
   type_projet: "Architecture"
   ville: "Monaco"
   annee: "2023"
   surface: "250 m²"
   images:
     - nouveau-projet-1.jpg
     - nouveau-projet-2.jpg
     - nouveau-projet-3.jpg
   pdfs:
     - nouveau-projet.pdf
   weight: 10
   ---
   
   Description détaillée du projet...
   ```

3. **Add Images**
   - Optimize images (1200-2000px wide, <500KB)
   - Name them: `nouveau-projet-1.jpg`, `nouveau-projet-2.jpg`, etc.
   - Place in project directory

4. **Add PDF (Optional)**
   - Name it: `nouveau-projet.pdf`
   - Place in project directory

5. **Update Front Matter Arrays**
   - List all images in `images:` array
   - List PDF in `pdfs:` array

6. **Set Weight for Ordering**
   - Lower weight = appears first
   - Check existing projects' weights
   - Assign appropriate weight

7. **Test Locally**
   ```bash
   hugo server -D
   ```
   - Navigate to http://localhost:1313
   - Check project appears in listing
   - Click through to project detail page
   - Verify images and PDF load

8. **Commit and Push**
   ```bash
   git add content/projets/nouveau-projet/
   git commit -m "Add nouveau projet to portfolio"
   git push origin main
   ```

### Via Netlify CMS

1. Navigate to https://cca-mc.com/admin/
2. Login with Netlify Identity
3. Click "Projets" → "New Projets"
4. Fill in fields in the form
5. Upload images via media library
6. Upload PDF via media library
7. Click "Save" (commits to Git)
8. Wait for automatic rebuild

## Updating an Existing Project

### Modifying Project Content

1. **Edit index.md**
   ```bash
   # Open in editor
   code content/projets/nom-projet/index.md
   ```

2. **Make Changes**
   - Update title, description, or metadata
   - Modify front matter fields
   - Update content body

3. **Test Changes**
   ```bash
   hugo server -D
   ```

4. **Commit and Push**
   ```bash
   git add content/projets/nom-projet/index.md
   git commit -m "Update nom projet description"
   git push origin main
   ```

### Adding Images to Existing Project

1. **Add New Image Files**
   - Place in project directory
   - Follow naming convention: `nom-projet-4.jpg`

2. **Update Front Matter**
   ```yaml
   images:
     - nom-projet-1.jpg
     - nom-projet-2.jpg
     - nom-projet-3.jpg
     - nom-projet-4.jpg  # New image
   ```

3. **Test and Deploy**
   ```bash
   hugo server -D
   git add content/projets/nom-projet/
   git commit -m "Add new images to nom projet"
   git push origin main
   ```

### Removing Images from Project

1. **Delete Image File**
   ```bash
   rm content/projets/nom-projet/nom-projet-3.jpg
   ```

2. **Update Front Matter**
   ```yaml
   images:
     - nom-projet-1.jpg
     - nom-projet-2.jpg
     # nom-projet-3.jpg removed
   ```

3. **Commit Changes**
   ```bash
   git add content/projets/nom-projet/
   git commit -m "Remove image from nom projet"
   git push origin main
   ```

## Reordering Projects

### Changing Project Display Order

1. **Identify Current Weights**
   ```bash
   # Check weights in existing projects
   grep "weight:" content/projets/*/index.md
   ```

2. **Edit Project Front Matter**
   ```yaml
   weight: 5  # Lower = appears first
   ```

3. **Save and Test**
   ```bash
   hugo server -D
   ```

4. **Commit Changes**
   ```bash
   git add content/projets/nom-projet/index.md
   git commit -m "Change project ordering weight"
   git push origin main
   ```

### Bulk Reordering

1. **Edit Multiple Projects**
   - Open each project's `index.md`
   - Update `weight` values
   - Maintain logical sequence

2. **Test Order**
   ```bash
   hugo server -D
   # Verify order on homepage
   ```

3. **Commit All Changes**
   ```bash
   git add content/projets/
   git commit -m "Reorder project display sequence"
   git push origin main
   ```

## Hiding/Unpublishing a Project

### Temporarily Hide Project

1. **Set Draft Status**
   ```yaml
   draft: true  # Project won't appear on site
   ```

2. **Commit Change**
   ```bash
   git add content/projets/nom-projet/index.md
   git commit -m "Set nom projet as draft"
   git push origin main
   ```

### Permanently Remove Project

1. **Delete Project Directory**
   ```bash
   rm -rf content/projets/nom-projet/
   ```

2. **Commit Deletion**
   ```bash
   git add content/projets/
   git commit -m "Remove nom projet from portfolio"
   git push origin main
   ```

## Updating Contact Information

### Modify Contact Page

1. **Edit Contact Page**
   ```bash
   code content/contact/_index.md
   ```

2. **Update Information**
   - Change address, phone, email
   - Update office hours
   - Modify contact form settings

3. **Test and Deploy**
   ```bash
   hugo server -D
   git add content/contact/_index.md
   git commit -m "Update contact information"
   git push origin main
   ```

## Updating About/Cabinet Page

1. **Edit Cabinet Page**
   ```bash
   code content/cabinet.md
   ```

2. **Modify Content**
   - Update firm information
   - Change team member details
   - Edit philosophy/approach text

3. **Test and Deploy**
   ```bash
   hugo server -D
   git add content/cabinet.md
   git commit -m "Update cabinet information"
   git push origin main
   ```

## Modifying Site Layout/Templates

### Editing a Template

1. **Identify Template Location**
   - Homepage: `themes/cca/layouts/index.html`
   - Project pages: `themes/cca/layouts/projets/`
   - Base: `themes/cca/layouts/_default/`

2. **Edit Template**
   ```bash
   code themes/cca/layouts/index.html
   ```

3. **Test Changes**
   ```bash
   hugo server -D --disableFastRender
   # Verify changes in browser
   ```

4. **Commit Changes**
   ```bash
   git add themes/cca/layouts/
   git commit -m "Update homepage layout"
   git push origin main
   ```

### Creating a New Partial

1. **Create Partial File**
   ```bash
   touch themes/cca/layouts/partials/custom-component.html
   ```

2. **Add Partial Code**
   ```html
   <!-- themes/cca/layouts/partials/custom-component.html -->
   <div class="custom-component">
     <!-- Component HTML -->
   </div>
   ```

3. **Include in Template**
   ```go
   {{ partial "custom-component.html" . }}
   ```

4. **Test and Deploy**

## Updating Styles

### Adding Tailwind Utilities

1. **Use in Templates**
   ```html
   <div class="new-utility-class another-class">
   ```

2. **Test**
   ```bash
   hugo server -D
   # CSS automatically recompiles
   ```

### Adding Custom CSS

1. **Edit Styles File**
   ```bash
   code themes/cca/assets/css/styles.css
   ```

2. **Add Custom Styles**
   ```css
   @layer components {
     .custom-style {
       @apply flex items-center gap-4;
     }
   }
   ```

3. **Test Changes**
   ```bash
   hugo server -D
   ```

4. **Commit**
   ```bash
   git add themes/cca/assets/css/styles.css
   git commit -m "Add custom CSS styles"
   git push origin main
   ```

### Modifying Tailwind Config

1. **Edit Config**
   ```bash
   code themes/cca/assets/css/tailwind.config.js
   ```

2. **Make Changes**
   ```javascript
   module.exports = {
     theme: {
       extend: {
         colors: {
           'custom': '#123456'
         }
       }
     }
   }
   ```

3. **Restart Server**
   ```bash
   # Stop server (Ctrl+C)
   hugo server -D
   ```

## Updating Dependencies

### Check for Updates

```bash
# Check outdated packages
npm outdated

# Check for security vulnerabilities
npm audit
```

### Update Packages

```bash
# Update all packages (careful!)
npm update

# Update specific package
npm install package-name@latest

# Test after updates
hugo server -D
```

### Commit Dependency Changes

```bash
git add package.json package-lock.json
git commit -m "Update npm dependencies"
git push origin main
```

## Troubleshooting Common Issues

### CSS Not Updating

```bash
# Clear Hugo cache
rm -rf resources

# Restart server
hugo server -D --disableFastRender
```

### Images Not Loading

1. **Check File Paths**
   - Verify file exists in project directory
   - Check filename matches front matter exactly
   - Ensure lowercase naming

2. **Check Front Matter**
   ```yaml
   images:
     - correct-filename.jpg  # Must match actual file
   ```

3. **Rebuild**
   ```bash
   hugo server -D
   ```

### Build Fails

```bash
# Get detailed error information
hugo --verbose

# Check for path warnings
hugo --printPathWarnings

# Validate YAML front matter syntax
# Use online YAML validator if needed
```

### Port Already in Use

```bash
# Use different port
hugo server -p 1314

# Find and kill process using port 1313
lsof -ti:1313 | xargs kill -9
```

## Backing Up the Site

### Manual Backup

```bash
# Create backup directory
mkdir -p ~/backups/cca-website-$(date +%Y%m%d)

# Copy entire project
cp -r . ~/backups/cca-website-$(date +%Y%m%d)/
```

### Git-based Backup

```bash
# Git already serves as backup
# Ensure all changes are committed and pushed

git status  # Check for uncommitted changes
git add .
git commit -m "Backup commit"
git push origin main
```

## Creating a Staging Environment

### Using Netlify Branch Deploys

1. **Create Branch**
   ```bash
   git checkout -b staging
   ```

2. **Make Changes**
   ```bash
   # Edit files
   git add .
   git commit -m "Staging changes"
   git push origin staging
   ```

3. **Configure in Netlify**
   - Enable branch deploys in Netlify settings
   - Access staging via Netlify URL

### Local Production Build

```bash
# Build as production would
rm -rf public resources
hugo --gc --minify --baseURL http://localhost:8080

# Serve from public directory
cd public
python3 -m http.server 8080
```

## Monitoring Site Health

### Check Build Status

1. Visit Netlify dashboard
2. Review recent deployments
3. Check for build errors

### Monitor Analytics

1. Access Plausible Analytics
2. Review traffic patterns
3. Check for errors or issues

### Performance Audit

```bash
# Use browser DevTools
# Run Lighthouse audit
# Check PageSpeed Insights
```

## Emergency Rollback

### Revert to Previous Version

```bash
# View commit history
git log --oneline

# Revert to specific commit
git revert <commit-hash>

# Or reset to previous commit (careful!)
git reset --hard <commit-hash>
git push origin main --force
```

### Netlify Rollback

1. Go to Netlify dashboard
2. Navigate to "Deploys"
3. Find successful previous deploy
4. Click "Publish deploy"

## Exporting Content

### Generate Static Backup

```bash
# Build site
hugo --gc --minify

# Archive public directory
tar -czf cca-backup-$(date +%Y%m%d).tar.gz public/

# Copy to safe location
cp cca-backup-*.tar.gz ~/Documents/backups/
```

### Export Project List

```bash
# List all projects
ls -1 content/projets/

# Export project metadata
for dir in content/projets/*/; do
  echo "Project: $(basename $dir)"
  grep "title:" $dir/index.md
done > project-list.txt
