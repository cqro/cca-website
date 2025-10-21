# Memory Bank - CCA Website

This memory bank contains comprehensive documentation about the CCA Monaco architecture portfolio website. These files provide context and guidance for AI agents and developers working on the project.

## Purpose

The memory bank serves as a knowledge repository that helps maintain continuity across development sessions and provides essential context for understanding the project architecture, workflows, and conventions.

## Files Overview

### 1. [project-overview.md](project-overview.md)
**What it covers**: High-level project information
- Project purpose and business context
- Target audience
- Key features and capabilities
- Success metrics
- Stakeholder information

**Use when**: You need to understand the project's goals, audience, or business requirements.

### 2. [technical-architecture.md](technical-architecture.md)
**What it covers**: Technical stack and infrastructure
- Hugo static site generator configuration
- Tailwind CSS and PostCSS pipeline
- Build and deployment processes
- Netlify hosting setup
- Project file structure
- Dependencies and tooling

**Use when**: You need to understand how the site is built, deployed, or how different technical components work together.

### 3. [content-management.md](content-management.md)
**What it covers**: Content structure and organization
- Content directory structure
- Front matter schema for projects
- Image and PDF management
- Netlify CMS integration
- Content guidelines and validation
- Multilingual considerations

**Use when**: You need to add, modify, or manage content, images, or understand the content organization system.

### 4. [development-workflows.md](development-workflows.md)
**What it covers**: Development processes and procedures
- Initial setup and prerequisites
- Local development commands
- Production build process
- CSS and template development
- Testing procedures
- Git workflow and deployment
- Troubleshooting common issues

**Use when**: You need to set up the development environment, make changes, test, or deploy the site.

### 5. [patterns-and-conventions.md](patterns-and-conventions.md)
**What it covers**: Coding standards and conventions
- Naming conventions (files, slugs, classes)
- Code style (HTML, CSS, Go templates)
- Hugo template patterns
- French language conventions
- Git commit patterns
- Performance and accessibility patterns

**Use when**: You need to ensure consistency with existing code, understand naming patterns, or follow established conventions.

### 6. [common-tasks.md](common-tasks.md)
**What it covers**: Step-by-step guides for frequent tasks
- Adding/updating/removing projects
- Reordering projects
- Updating contact information
- Modifying templates and styles
- Updating dependencies
- Troubleshooting specific issues
- Backup and rollback procedures

**Use when**: You need practical, actionable instructions for completing specific tasks.

## How to Use This Memory Bank

### For AI Agents

1. **Starting a New Task**: Begin by reading `project-overview.md` to understand the project context.

2. **Technical Questions**: Refer to `technical-architecture.md` for infrastructure and technical details.

3. **Content Work**: Use `content-management.md` for content-related tasks.

4. **Development Tasks**: Follow `development-workflows.md` for setup and development processes.

5. **Code Consistency**: Check `patterns-and-conventions.md` before writing code to maintain consistency.

6. **Specific Tasks**: Use `common-tasks.md` as a reference for step-by-step instructions.

### For Human Developers

- Read the relevant files based on your immediate needs
- Use this README as an index to find information quickly
- Refer to `AGENTS.md` in the root directory for additional project guidelines
- Keep these documents updated as the project evolves

## Maintenance

### When to Update

Update memory bank files when:
- Project architecture changes significantly
- New patterns or conventions are established
- Common tasks change or new ones are added
- Technical stack is upgraded
- Business requirements shift

### How to Update

1. Identify which file(s) need updating
2. Make changes to the relevant file(s)
3. Keep information accurate and concise
4. Update this README if file purposes change
5. Commit changes with clear commit messages

## Related Documentation

- **[AGENTS.md](../AGENTS.md)**: Repository guidelines and module organization
- **[README.md](../README.md)**: Project README
- **Hugo Documentation**: https://gohugo.io/documentation/
- **Tailwind CSS Documentation**: https://tailwindcss.com/docs

## Project Information

- **Website**: https://cca-mc.com
- **Repository**: git@github.com:laurentqro/cca-website.git
- **Hugo Version**: 0.123.8
- **Node Version**: See `.node-version` file
- **Primary Language**: French

## Quick Reference

### Key Directories
```
content/projets/        # Portfolio projects
themes/cca/layouts/     # Templates
themes/cca/assets/css/  # Styles
static/                 # Static assets
public/                 # Generated site
```

### Essential Commands
```bash
hugo server -D                                    # Development server
hugo --gc --minify --baseURL https://cca-mc.com  # Production build
hugo --printPathWarnings                          # Validate build
```

### Important Files
- `config.toml` - Hugo configuration
- `netlify.toml` - Deployment configuration
- `package.json` - Node dependencies
- `static/admin/config.yml` - Netlify CMS configuration

---

*Last Updated: 2025-09-30*
*Version: 1.0*
