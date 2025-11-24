# GitHub Wiki Best Practices Research - CLAUDE.md

This document summarizes research conducted on GitHub wiki best practices and documentation strategies for the react-image-annotate project.

## Research Sources

### Primary Web Search
**Query**: "GitHub wiki documentation best practices 2025"

**Key Resources Consulted**:

1. **Official GitHub Documentation**
   - https://docs.github.com/en/communities/documenting-your-project-with-wikis
   - Official guide on creating and managing GitHub wikis
   - Covers permissions, content management, and navigation

2. **Nimble's GitHub Wiki Guide**
   - https://nimblehq.co/compass/development/documentation/github-wiki/
   - Team-focused best practices for development documentation
   - Emphasizes structure, updates, and single source of truth

3. **Scribe's GitHub Wiki Playbook**
   - https://scribe.com/library/github-wiki
   - Step-by-step setup instructions
   - Focus on practical implementation

4. **Guru's Comprehensive Guide**
   - https://www.getguru.com/reference/how-to-use-github-wiki-a-comprehensive-guide
   - End-to-end wiki usage tutorial
   - Best practices for content organization

5. **Awesome GitHub Wiki**
   - https://github.com/MyHoneyBadger/awesome-github-wiki
   - Curated list of wiki examples and tools

6. **GitHub Community Discussions**
   - https://github.com/orgs/community/discussions/165360
   - Open-source documentation best practices
   - Community-driven insights

7. **Sparkbox Technical Documentation Guide**
   - https://sparkbox.com/foundry/github_wiki_tutorial_for_technical_wiki_documentation
   - Software development documentation strategies

8. **I'd Rather Be Writing**
   - https://idratherbewriting.com/learnapidoc/pubapis_github_wikis.html
   - API documentation focus
   - Technical writing perspective

## Key Best Practices Identified

### 1. Structure and Organization

**Standard Structure**:
- **Home**: Overview and navigation hub
- **Getting Started**: Quick start guide for new users
- **Installation**: Setup instructions
- **Architecture**: System design documentation
- **API Reference**: Complete API documentation
- **Contributing/Development Guide**: For contributors

**Navigation**:
- Create custom sidebar (GitHub's default is alphabetical and flat)
- Use visual hierarchy for easier navigation
- Maintain clear cross-references between pages

### 2. Content Quality Standards

**Documentation Should Be**:
- Detailed and granular
- Up-to-date and regularly maintained
- Well-structured for easy navigation
- Searchable and accessible
- Single source of truth for the project

**Best Practices**:
- Express information toward developers clearly
- Make it easy to find required information
- Include code examples and practical use cases
- Maintain consistency across all pages

### 3. Modern Approaches (2025)

**Docs as Code**:
- Treat documentation like source code
- Version control all documentation
- Review docs via Pull Requests
- Make doc updates a requirement before merging major PRs
- Add `docs-needed` label to track documentation requirements

**CI/CD Integration**:
- Automate documentation validation
- Link docs to specific code versions
- Test code examples in documentation

### 4. Timing and Updates

**When to Document**:
- Begin adding documentation as soon as project takes shape
- Start with basic structure and placeholders
- Allocate time for documentation when completing epics or major features
- Update docs alongside code changes

**Maintenance**:
- Review and update regularly
- Remove outdated information promptly
- Keep examples current with latest version

### 5. Technical Implementation

**File Management**:
- Use Git for text files only
- Avoid tracking large binary files (audio, video, MS Word, PDFs)
- Keep markdown files clean and well-formatted

**Advanced Setup**:
- Consider creating a second repository to control wiki
- Enable pull request workflow for documentation
- Implement review process for wiki changes

## Applied to react-image-annotate Wiki

### Structure Implemented

Based on these best practices, the following wiki structure was created:

1. **Home.md** - Overview with quick navigation
2. **Getting-Started.md** - Quick introduction and first steps
3. **Installation.md** - Detailed installation instructions
4. **Basic-Usage.md** - Core features and examples
5. **Advanced-Features.md** - Headless mode, theming, i18n
6. **API-Reference.md** - Complete API documentation
7. **Development-Guide.md** - Contributing and local setup
8. **_Sidebar.md** - Custom navigation (to be created)

### Design Decisions

1. **Progressive Disclosure**: Start simple (Getting Started) → Build complexity (Advanced Features)
2. **Code Examples**: Every concept includes runnable code examples
3. **Cross-Referencing**: Wiki pages link to related topics
4. **Practical Focus**: Real-world use cases and patterns
5. **Modern Standards**: TypeScript examples, current tooling

### Content Principles

- **Accuracy**: All information verified against source repository
- **Completeness**: Cover all major features and use cases
- **Clarity**: Write for developers at different skill levels
- **Maintainability**: Structure allows easy updates
- **Discoverability**: Clear navigation and search-friendly content

## Repository Links

**Main Repository**: https://github.com/karlorz/react-image-annotate
**Wiki Repository**: https://github.com/karlorz/react-image-annotate.wiki
**NPM Package**: https://www.npmjs.com/package/@karlorz/react-image-annotate

## Implementation Timeline

- **Research Phase**: Web search and documentation review
- **Planning Phase**: Structure design based on best practices
- **Creation Phase**: Page-by-page wiki development
- **Review Phase**: Cross-referencing and consistency check

## Future Improvements

1. Add screenshots and diagrams
2. Create video tutorials
3. Implement automated example testing
4. Add FAQ/Troubleshooting page
5. Create migration guides for version updates
6. Add community contribution guidelines

---

*Document created: 2025-11-24*
*Last updated: 2025-11-24*
*Research conducted by: Claude (Sonnet 4.5)*
