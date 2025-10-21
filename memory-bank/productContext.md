# Product Context

## Why This Project Exists

### Business Problem
Cabinet Curau Architecte needed a professional digital presence to:
- Showcase their architectural portfolio to potential clients
- Establish credibility in the Monaco market
- Provide easy access to project documentation and imagery
- Enable efficient content management without technical dependencies

### Market Context
- **Location**: Monaco - high-end real estate and architecture market
- **Competition**: Other architecture firms with modern web presence
- **Opportunity**: Digital portfolio as primary client acquisition tool
- **Standard**: Expectation of professional, high-quality presentation

## Problems It Solves

### For the Architecture Firm
1. **Portfolio Presentation**: Centralized showcase of completed projects
2. **Client Communication**: Easy way to share work with prospects
3. **Brand Building**: Professional online presence enhances reputation
4. **Content Control**: Internal team can update content independently
5. **Documentation**: Permanent archive of project work and images

### For Potential Clients
1. **Project Discovery**: Browse portfolio to understand firm capabilities
2. **Quality Assessment**: View detailed images and documentation
3. **Contact Access**: Simple way to reach out for consultations
4. **Credibility Verification**: See completed work and scope of projects

### For Content Managers
1. **Easy Updates**: CMS interface for non-technical staff
2. **No Dependencies**: Update content without waiting for developers
3. **Quick Publishing**: Changes go live automatically after review
4. **Media Management**: Upload and organize images through interface

## How It Should Work

### User Journeys

#### Potential Client Journey
1. Land on homepage → See portfolio grid
2. Browse projects → Click on interesting projects
3. View project details → See images, read description
4. Access documentation → Download PDFs if needed
5. Contact firm → Use contact page

#### Content Manager Journey
1. Login to CMS → Authenticate via Netlify Identity
2. Navigate to projects → See list of existing projects
3. Create/edit project → Fill form, upload media
4. Save changes → Content commits to Git
5. Verify live site → Changes appear after rebuild

#### Developer Journey
1. Clone repository → Set up local environment
2. Make changes → Edit templates, styles, or content
3. Test locally → Run Hugo server
4. Commit and push → Trigger automatic deployment
5. Verify production → Check live site

### Key Workflows

#### Adding New Project
- Content manager or developer creates project directory
- Add index.md with required front matter
- Upload project images (optimized)
- Add technical documentation PDF
- Set display order via weight parameter
- Publish automatically

#### Updating Existing Content
- Modify project description or metadata
- Add/remove images as needed
- Update technical details
- Changes deploy automatically

#### Managing Display Order
- Adjust weight parameter in front matter
- Lower numbers appear first
- Simple numerical sorting

### User Experience Goals

#### Performance
- Fast page loads (< 3 seconds)
- Optimized images
- Minimal JavaScript
- CDN delivery

#### Design
- Clean, professional aesthetic
- Image-focused presentation
- Responsive across devices
- Consistent branding

#### Navigation
- Clear project categories
- Easy browsing
- Intuitive layout
- Simple contact access

#### Content Quality
- High-resolution images
- Professional descriptions
- Technical documentation available
- French language with proper typography

## What Success Looks Like

### For Business
- **Metric**: Increased client inquiries through contact form
- **Metric**: Positive feedback on portfolio presentation
- **Metric**: Reduced time explaining firm capabilities (portfolio does it)
- **Outcome**: Website serves as primary sales tool

### For Users
- **Experience**: Quick, pleasant browsing
- **Experience**: Easy project discovery
- **Experience**: Clear understanding of firm capabilities
- **Outcome**: Confident in firm's expertise

### For Content Team
- **Efficiency**: Content updates in minutes, not hours
- **Independence**: No developer dependencies
- **Confidence**: Easy-to-use CMS interface
- **Outcome**: Fresh, up-to-date portfolio

### For Development
- **Maintainability**: Clear codebase structure
- **Reliability**: Stable builds and deployments
- **Performance**: Fast build times
- **Outcome**: Low maintenance burden

## Design Principles

### Content First
- Projects are the hero
- Images tell the story
- Minimal distractions
- Clear hierarchy

### Performance First
- Static generation for speed
- Optimized assets
- Efficient CSS
- No unnecessary JavaScript

### Simplicity First
- Clean code structure
- Standard patterns
- Minimal complexity
- Easy to understand

### Accessibility First
- Semantic HTML
- Proper contrast
- Keyboard navigation
- Screen reader support

## Evolution Strategy

### Short Term
- Maintain stable, performant site
- Regular content updates
- Minor refinements as needed

### Medium Term
- Enhanced project filtering/search
- Improved image galleries
- Performance optimizations

### Long Term
- Multi-language support consideration
- Advanced project categorization
- Integration with other platforms

## Key Differentiators

### Technical Excellence
- Modern static site architecture
- Fast performance
- Reliable deployment
- Clean, maintainable code

### User-Centric Design
- Focus on visual presentation
- Easy navigation
- Mobile-first responsive
- Professional aesthetic

### Content Management
- Git-based CMS
- Version control built-in
- Non-technical friendly
- Automatic deployment

---

*This document defines why and how the website serves its users. It guides all product decisions and feature development.*
