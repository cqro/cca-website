# Patterns and Conventions

## Naming Conventions

### Project Slugs
- **Format**: lowercase-with-hyphens
- **Examples**:
  - `avenue-ostende`
  - `ilot-pasteur-mediatheque`
  - `bureaux-gildo-pastor-center`
- **Usage**: Directory names, URLs, file prefixes
- **Rule**: Must match between directory name and file prefixes

### File Naming

**Images:**
- Pattern: `<project-slug>-<number>.jpg`
- Examples:
  - `avenue-ostende-1.jpg`
  - `heliport-monaco-3.jpg`
- Use sequential numbering (1, 2, 3...)
- Lowercase only

**PDFs:**
- Pattern: `<project-slug>.pdf`
- Examples:
  - `avenue-ostende.pdf`
  - `villas-sporting.pdf`
- One PDF per project (primary document)
- Lowercase only

**Content Files:**
- Projects: `index.md` (always)
- Pages: descriptive names in lowercase
- Examples:
  - `content/cabinet.md`
  - `content/contact/_index.md`

### Front Matter Keys
- **Format**: lowercase_snake_case
- **Examples**:
  - `type_projet`
  - `youtube_video_urls`
  - Not: `typeProjet`, `TypeProjet`, `type-projet`

### CSS Class Names
- **Tailwind Utilities**: Use built-in utility classes
- **Custom Classes**: If needed, use lowercase-with-hyphens
- **Examples**:
  - `project-grid`
  - `hero-section`
  - Not: `projectGrid`, `project_grid`

## Code Style

### HTML/Template Formatting

**Indentation:**
- Use 2 spaces (not tabs)
- Consistent throughout templates

**Example:**
```html
<div class="container">
  <header>
    <h1>Title</h1>
  </header>
</div>
```

### Go Template Style

**Logic Minimization:**
- Keep templates simple
- Extract complex logic to partials
- Prefer built-in Hugo functions

**Good Example:**
```go
{{ range .Pages }}
  {{ partial "project-card.html" . }}
{{ end }}
```

**Avoid:**
```go
{{ range .Pages }}
  <!-- Don't inline complex HTML here -->
  <div>lots of markup...</div>
{{ end }}
```

**Template Variables:**
- Use descriptive names
- Use `$` prefix for context variables
- Examples: `$page`, `$site`, `$project`

### CSS/Tailwind Style

**Utility-First Approach:**
- Prefer Tailwind utilities over custom CSS
- Only create custom classes for repeated patterns
- Use `@apply` sparingly

**Ordering Convention:**
```html
<!-- Layout → Display → Sizing → Spacing → Typography → Colors → Effects -->
<div class="flex flex-col w-full p-4 text-lg font-bold text-gray-900 hover:bg-gray-100">
```

**Responsive Design:**
```html
<!-- Mobile first, then breakpoints -->
<div class="text-sm md:text-base lg:text-lg">
```

**Custom Layers:**
```css
/* In themes/cca/assets/css/styles.css */
@layer components {
  .custom-pattern {
    @apply flex items-center gap-4;
  }
}
```

### JavaScript Style
- Minimal JavaScript (if any)
- Vanilla JS preferred (no framework)
- Progressive enhancement
- Place in `static/` or theme static
- Use modern ES6+ syntax

## Content Conventions

### Markdown Formatting

**Headings:**
- Sentence case (not Title Case)
- French: proper accent marks
- Examples:
  - "Description du projet" ✓
  - "Description Du Projet" ✗

**Lists:**
```markdown
- Item one
- Item two
- Item three
```

**Emphasis:**
```markdown
Use **bold** for emphasis, not *italic* unless necessary.
```

**Links:**
```markdown
[Descriptive text](https://example.com)
```

### Front Matter Patterns

**Date Format:**
```yaml
date: 2023-01-15  # YYYY-MM-DD
```

**Arrays:**
```yaml
images:
  - image-1.jpg
  - image-2.jpg
  - image-3.jpg
```

**Boolean Values:**
```yaml
draft: false  # lowercase
```

**Strings with Spaces:**
```yaml
title: "Project Name"  # Use quotes
type_projet: "Architecture"
```

### French Language Conventions

**Typography:**
- Use proper French accents: é, è, ê, à, ù, ç
- Use « guillemets français » for quotes
- Use proper punctuation spacing (French rules)

**Examples:**
- ✓ "Hôtel de Ville"
- ✗ "Hotel de Ville"
- ✓ "Monaco — Ville"
- ✗ "Monaco - Ville"

## Directory Structure Patterns

### Project Organization
```
content/projets/<slug>/
├── index.md              # Required
├── <slug>-1.jpg         # Images numbered sequentially
├── <slug>-2.jpg
├── <slug>-3.jpg
└── <slug>.pdf           # Optional PDF
```

### Theme Organization
```
themes/cca/
├── assets/css/          # Source CSS (Tailwind)
├── layouts/
│   ├── _default/        # Base templates
│   ├── partials/        # Reusable components
│   ├── projets/         # Project-specific
│   └── index.html       # Homepage
└── static/              # Theme static files
```

## Hugo Template Patterns

### Page Types
- **Homepage**: `layouts/index.html`
- **List Pages**: `layouts/_default/list.html`
- **Single Pages**: `layouts/_default/single.html`
- **Custom Types**: `layouts/<type>/`

### Partial Usage
```go
<!-- Include partial -->
{{ partial "header.html" . }}

<!-- With custom context -->
{{ partial "project-card.html" (dict "project" . "size" "large") }}
```

### Range Patterns
```go
<!-- Projects listing -->
{{ range where .Site.RegularPages "Section" "projets" }}
  {{ .Title }}
{{ end }}

<!-- With sorting -->
{{ range .Pages.ByWeight }}
  {{ .Title }}
{{ end }}
```

### Conditional Logic
```go
<!-- Check if parameter exists -->
{{ if .Params.images }}
  <!-- Display images -->
{{ end }}

<!-- Check length -->
{{ if gt (len .Params.images) 0 }}
  <!-- Has images -->
{{ end }}
```

### Image Handling
```go
<!-- Project images -->
{{ range .Params.images }}
  <img src="{{ . | relURL }}" alt="{{ $.Title }}">
{{ end }}
```

## URL Patterns

### Internal URLs
```go
<!-- Relative URLs -->
{{ .RelPermalink }}

<!-- With relURL -->
{{ "images/logo.png" | relURL }}
```

### Asset URLs
```go
<!-- Static files -->
{{ "media/images/logo.png" | relURL }}

<!-- Processed CSS -->
{{ $css := resources.Get "css/styles.css" }}
{{ $css.RelPermalink }}
```

## Configuration Patterns

### config.toml Structure
```toml
baseURL = "https://cca-mc.com"
languageCode = "fr"
title = "Site Title"

[params]
  description = "Site description"
  author = "Author Name"
```

### Front Matter Patterns
```yaml
---
# Core metadata
title: "Project Title"
date: 2023-01-15
draft: false

# Project-specific
type_projet: "Architecture"
ville: "Monaco"
annee: "2023"

# Media
images:
  - image-1.jpg
pdfs:
  - document.pdf

# Ordering
weight: 10
---
```

## Git Commit Patterns

### Commit Message Format
```
Action verb + object

Examples:
- Add heliport project images
- Update contact page address  
- Fix responsive grid layout
- Remove deprecated CSS classes
```

### Commit Scopes
- **Content**: `Add`, `Update`, `Remove` content files
- **Layout**: `Modify`, `Fix`, `Improve` templates
- **Style**: `Update`, `Refactor` CSS/styling
- **Config**: `Change`, `Update` configuration
- **Build**: `Update` dependencies, build config

## Error Handling Patterns

### Template Safety
```go
<!-- Check before accessing -->
{{ with .Params.images }}
  {{ range . }}
    <!-- Safe to use -->
  {{ end }}
{{ end }}

<!-- Default values -->
{{ .Params.title | default "Untitled" }}
```

### Build Validation
```bash
# Always check for warnings
hugo --printPathWarnings

# Verbose for debugging
hugo --verbose
```

## Performance Patterns

### Image Optimization
- Resize before upload (1200-2000px width)
- Compress to reasonable file size (<500KB)
- Use progressive JPEGs
- Consistent aspect ratios

### CSS Optimization
- Tailwind automatically purges unused classes
- Minification in production build
- No inline styles (use Tailwind utilities)

### Build Optimization
- Use `--gc` flag in production
- Use `--minify` flag in production
- Clear `resources/` if issues persist

## Accessibility Patterns

### Semantic HTML
```html
<article>
  <header>
    <h1>Project Title</h1>
  </header>
  <main>
    <!-- Content -->
  </main>
</article>
```

### Alt Text
```go
<!-- Template with meaningful alt text -->
<img src="{{ . }}" alt="{{ $.Title }} - Image {{ add $index 1 }}">
```

### Navigation
```html
<nav aria-label="Main navigation">
  <!-- Navigation items -->
</nav>
```

## Testing Patterns

### Pre-Deploy Checklist
1. Build without errors: `hugo --printPathWarnings`
2. Visual inspection: `hugo server -D`
3. Test navigation paths
4. Verify image loading
5. Check responsive layouts
6. Test on multiple browsers

### Content Validation
1. All referenced images exist
2. All referenced PDFs exist
3. Front matter is valid YAML
4. Dates in correct format
5. French text has proper accents

## Documentation Patterns

### Code Comments
```go
{{/* Template comment - explains complex logic */}}
{{ range .Pages }}
  {{/* Process each page */}}
{{ end }}
```

```css
/* Component: Project card styling */
@layer components {
  .project-card {
    /* Define component */
  }
}
```

### README Patterns
- Keep README concise
- Link to relevant documentation
- Include quick start instructions
- Reference AGENTS.md for detailed guidelines
