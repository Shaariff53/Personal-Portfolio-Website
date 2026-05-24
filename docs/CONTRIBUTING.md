# 🤝 Contributing Guidelines

Thank you for your interest in contributing to this portfolio project! This document provides guidelines for contributing.

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Making Changes](#making-changes)
- [Submitting Changes](#submitting-changes)
- [Style Guidelines](#style-guidelines)
- [Commit Message Guidelines](#commit-message-guidelines)

---

## Code of Conduct

### Our Pledge

We are committed to providing a welcoming and inspiring community for all. Please read and adhere to our Code of Conduct:

- **Be respectful** - Treat all contributors with respect
- **Be inclusive** - Welcome people of all backgrounds
- **Be professional** - Keep discussions focused and constructive
- **Report issues** - If you witness harassment, report it immediately

### Unacceptable Behavior

- Harassment or discrimination
- Disrespectful comments or language
- Trolling or spam
- Attempts to undermine the project

---

## How Can I Contribute?

### 1. **Report Bugs** 🐛
- Found a bug? Open an [Issue](https://github.com/Shaariff53/portfolio/issues)
- Describe what happened vs. what should happen
- Include steps to reproduce
- Mention your browser and OS

### 2. **Suggest Features** ✨
- Have an idea? Open an Issue with `[FEATURE]` tag
- Explain the use case
- Describe the expected behavior
- Provide mockups if applicable

### 3. **Submit Code** 💻
- Fix bugs
- Add new features
- Improve documentation
- Optimize performance

### 4. **Improve Documentation** 📚
- Fix typos
- Clarify instructions
- Add examples
- Update outdated information

### 5. **Provide Feedback** 💬
- Review pull requests
- Test changes
- Suggest improvements
- Share your experience

---

## Development Setup

### Prerequisites
- Git installed
- Code editor (VS Code recommended)
- Web browser for testing
- Command line familiarity

### Local Setup

1. **Fork the repository**
   ```bash
   # Visit: https://github.com/Shaariff53/portfolio
   # Click "Fork" button in top right
   ```

2. **Clone your fork**
   ```bash
   git clone https://github.com/YOUR-USERNAME/portfolio.git
   cd portfolio
   ```

3. **Add upstream remote**
   ```bash
   git remote add upstream https://github.com/Shaariff53/portfolio.git
   ```

4. **Create a new branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

5. **Open in editor**
   ```bash
   code .
   ```

### Testing Locally

1. **Start a local server**
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Or Node.js
   npx http-server
   ```

2. **Open in browser**
   ```
   http://localhost:8000/src
   ```

3. **Make changes and test**
   - Edit files in `src/` folder
   - Refresh browser to see changes
   - Test on mobile too!

---

## Making Changes

### File Structure to Understand

```
src/
├── index.html          # Main HTML file
├── styles.css          # All styling
└── assets/
    ├── images/         # Portfolio images
    └── documents/      # PDFs, etc.
docs/
├── README.md           # Main documentation
├── FEATURES.md         # Feature details
├── DEPLOYMENT.md       # Hosting guide
└── CONTRIBUTING.md     # This file
```

### Types of Changes

#### Bug Fixes
- Fix broken links
- Fix styling issues
- Fix form functionality
- Fix responsive design

**Branch name**: `fix/bug-description`

#### Features
- Add new sections
- Add new functionality
- Enhance animations
- Improve UX

**Branch name**: `feature/feature-name`

#### Documentation
- Update README
- Fix typos
- Add examples
- Clarify instructions

**Branch name**: `docs/documentation-update`

#### Performance
- Optimize images
- Minimize CSS
- Improve load times
- Reduce file sizes

**Branch name**: `perf/performance-improvement`

---

## Making Specific Changes

### Adding a New Project

1. **Add project image to** `src/assets/images/`
2. **Edit** `src/index.html` in projects section:
   ```html
   <div class="project-card reveal delay-X">
     <div class="project-image">
       <img src="assets/images/your-project.png" alt="Project Name">
     </div>
     <div class="project-content">
       <span class="project-type">TECHNOLOGY USED</span>
       <h3>Project Name</h3>
       <p>Short description of the project</p>
     </div>
   </div>
   ```
3. **Update the delay class** to match the pattern

### Updating Skills

1. **Edit** `src/index.html` in skills section
2. **Add or modify** skill cards:
   ```html
   <div class="skill-card reveal delay-X">
     <h3>Skill Name</h3>
     <p>Description of skill</p>
   </div>
   ```

### Customizing Colors

1. **Edit** `src/styles.css`
2. **Search for current color** (e.g., `#AD7D56`)
3. **Replace with new color** throughout
4. **Test on all sections**

### Updating About Section

1. **Edit** `src/index.html`
2. **Find About section** (id="about")
3. **Update text, image, links**
4. **Ensure image path is correct**

---

## Submitting Changes

### Step 1: Commit Your Changes

```bash
# Stage changes
git add .

# Commit with clear message
git commit -m "feat: Add new project to portfolio"
```

### Step 2: Keep Your Branch Updated

```bash
# Fetch latest from upstream
git fetch upstream

# Rebase your changes
git rebase upstream/main
```

### Step 3: Push to Your Fork

```bash
git push origin feature/your-feature-name
```

### Step 4: Create Pull Request

1. **Go to your fork** on GitHub
2. **Click "Pull request" button**
3. **Confirm comparison** (your fork → main repo)
4. **Add title and description**:
   ```
   Title: Fix responsive design on mobile
   
   Description:
   - Fixed header spacing on screens < 768px
   - Adjusted project grid columns
   - Tested on iPhone and Android
   ```

5. **Click "Create pull request"**
6. **Wait for review**

### Step 5: Address Feedback

- Code reviewers may request changes
- Make requested modifications
- Push updated commits
- Pull request automatically updates

### Step 6: Merge

Once approved, maintainer will merge your changes! 🎉

---

## Style Guidelines

### HTML
- Use semantic HTML5 elements
- Proper indentation (2 spaces)
- Clear, descriptive class names
- Always include alt text for images
- Add comments for complex sections

### CSS
- Use semantic class names
- Organize by sections (Header, Hero, About, etc.)
- Comments for complex calculations
- Consistent spacing and indentation
- Mobile-first approach

### JavaScript
- Keep scripts simple and focused
- Use const/let (no var)
- Descriptive variable names
- Add comments for complex logic
- Test cross-browser compatibility

### Documentation
- Clear, friendly tone
- Easy-to-follow instructions
- Code examples where helpful
- Keep it up-to-date

---

## Commit Message Guidelines

### Format

```
type(scope): subject

body

footer
```

### Type
- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation
- `style` - Formatting, missing semicolons, etc.
- `perf` - Performance improvement
- `test` - Adding tests
- `chore` - Maintenance tasks
- `refactor` - Code refactoring

### Scope
- `header` - Header/navigation
- `hero` - Hero section
- `about` - About section
- `projects` - Projects section
- `contact` - Contact section
- `styles` - CSS changes
- `docs` - Documentation files

### Subject
- Imperative mood ("Add" not "Added")
- Don't capitalize first letter
- No period at the end
- Max 50 characters

### Examples

```bash
git commit -m "feat(projects): add new chess project to portfolio"
git commit -m "fix(styles): correct responsive spacing on mobile"
git commit -m "docs(deployment): update netlify deployment guide"
git commit -m "perf(images): optimize project thumbnails"
```

---

## Testing Your Changes

### Browser Testing
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers

### Device Testing
- Desktop (1920x1080+)
- Tablet (768px)
- Mobile (375px)
- Landscape orientation

### Feature Testing
- Links work correctly
- Navigation smooth
- Images load
- Animations play
- Contact form works
- Mobile menu functions
- Touch interactions responsive

---

## Getting Help

### Questions?
- Ask in GitHub Issues (with `[QUESTION]` tag)
- Check existing discussions
- Review documentation first

### Need Guidance?
- Review similar contributions
- Check recent pull requests
- Ask in comments on your PR

### Found a Problem?
- Create an Issue with clear details
- Include reproduction steps
- Mention your environment

---

## Recognition

Contributors are valued! You'll be recognized for:
- ✅ Pull requests merged
- ✅ Issues resolved
- ✅ Bug reports fixed
- ✅ Features added
- ✅ Documentation improved

---

## License

By contributing, you agree your contributions are licensed under the MIT License.

---

## Thank You! 🙏

Your contributions help make this portfolio better for everyone. We appreciate your:
- Time and effort
- Thoughtful feedback
- Bug reports
- Feature suggestions
- Code improvements
- Documentation enhancements

Together, we build a better project! 💪

---

**Last Updated**: May 24, 2025  
**Version**: 1.0.0

---

Happy contributing! 🚀
