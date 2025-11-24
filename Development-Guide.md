# Development Guide

Guide for contributors and developers working on **@karlorz/react-image-annotate**.

## Table of Contents

- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Project Structure](#project-structure)
- [Development Workflow](#development-workflow)
- [Testing](#testing)
- [Building](#building)
- [Contributing Guidelines](#contributing-guidelines)
- [Code Style](#code-style)
- [Release Process](#release-process)

---

## Getting Started

### Prerequisites

Before you begin development, ensure you have:

- **Node.js** 16.x or higher
- **npm** 8.x or higher (or **bun**)
- **Git** for version control
- Code editor (VS Code recommended)

### Fork and Clone

1. Fork the repository on GitHub
2. Clone your fork locally:

```bash
git clone https://github.com/YOUR_USERNAME/react-image-annotate.git
cd react-image-annotate
```

3. Add upstream remote:

```bash
git remote add upstream https://github.com/karlorz/react-image-annotate.git
```

---

## Development Setup

### Install Dependencies

```bash
npm install
```

Or using bun:

```bash
bun install
```

### Start Development Server

The project uses **Storybook** with **Vite** for development:

```bash
npm run storybook
```

This will start Storybook at `http://localhost:9090` where you can view and test components interactively.

### Environment Setup

Create a `.env` file in the project root if needed:

```env
# Example environment variables
VITE_API_URL=http://localhost:3000
VITE_ENABLE_DEBUG=true
```

---

## Project Structure

```
react-image-annotate/
├── src/
│   ├── components/          # React components
│   │   ├── Annotator/      # Main annotator component
│   │   ├── Toolbar/        # Tool controls
│   │   ├── Canvas/         # Drawing canvas
│   │   ├── Sidebar/        # Regions sidebar
│   │   └── ...
│   ├── hooks/              # Custom React hooks
│   │   ├── useAnnotator.ts # Headless hook
│   │   └── ...
│   ├── types/              # TypeScript type definitions
│   ├── utils/              # Utility functions
│   ├── i18n/               # Internationalization
│   │   ├── en.json
│   │   ├── zh.json
│   │   └── vi.json
│   └── index.ts            # Main entry point
├── stories/                # Storybook stories
├── tests/                  # Test files
├── examples/               # Usage examples
├── docs/                   # Documentation
├── .storybook/             # Storybook configuration
├── vite.config.ts          # Vite configuration
├── tsconfig.json           # TypeScript configuration
└── package.json
```

---

## Development Workflow

### Creating a New Feature

1. **Create a branch**:

```bash
git checkout -b feature/your-feature-name
```

2. **Make your changes**:
   - Write code following the code style guidelines
   - Add or update tests
   - Update documentation if needed

3. **Test your changes**:

```bash
npm run test
npm run storybook  # Visual testing
```

4. **Commit your changes**:

```bash
git add .
git commit -m "feat: add new feature description"
```

Follow [Conventional Commits](https://www.conventionalcommits.org/) format:
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Code style changes (formatting)
- `refactor:` - Code refactoring
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks

5. **Push and create PR**:

```bash
git push origin feature/your-feature-name
```

Then create a Pull Request on GitHub.

---

## Testing

### Running Tests

```bash
# Run all tests
npm run test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage
```

### Writing Tests

Tests are written using **Vitest** and **React Testing Library**.

**Example test**:

```typescript
import { render, screen } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import ReactImageAnnotate from '../src';

describe('ReactImageAnnotate', () => {
  it('renders without crashing', () => {
    render(
      <ReactImageAnnotate
        images={[
          { src: 'test.jpg', name: 'Test', regions: [] }
        ]}
        regionClsList={['Object']}
      />
    );

    expect(screen.getByRole('main')).toBeInTheDocument();
  });
});
```

### Test Coverage

Aim for:
- **80%+** overall coverage
- **100%** for critical paths (annotation logic, data persistence)

---

## Building

### Development Build

```bash
npm run build
```

### Production Build

```bash
npm run build:prod
```

### Build Output

Builds are generated in the `dist/` directory:

```
dist/
├── index.js          # Main bundle
├── index.d.ts        # TypeScript definitions
└── style.css         # Styles (if separate)
```

---

## Contributing Guidelines

### Code Review Process

1. All changes require a Pull Request
2. At least one approval from a maintainer
3. All CI checks must pass
4. Code must follow style guidelines

### Pull Request Checklist

- [ ] Code follows project style guidelines
- [ ] Tests added/updated and passing
- [ ] Documentation updated (if needed)
- [ ] Commit messages follow convention
- [ ] No console errors or warnings
- [ ] Storybook stories updated (if needed)

### Reporting Issues

When reporting bugs, include:

1. **Description** of the issue
2. **Steps to reproduce**
3. **Expected behavior**
4. **Actual behavior**
5. **Environment** (OS, browser, version)
6. **Screenshots** (if applicable)

Use the [GitHub Issues](https://github.com/karlorz/react-image-annotate/issues) page.

---

## Code Style

### TypeScript

- Use TypeScript for all new code
- Define proper types and interfaces
- Avoid `any` type when possible

**Example**:

```typescript
interface AnnotationProps {
  images: ImageObject[];
  onExit?: (data: AnnotationOutput) => void;
}

function Annotator({ images, onExit }: AnnotationProps) {
  // Implementation
}
```

### React

- Use functional components and hooks
- Follow React best practices
- Use meaningful component and prop names

**Example**:

```typescript
function ToolButton({ icon, label, onClick, active }: ToolButtonProps) {
  return (
    <button
      className={`tool-button ${active ? 'active' : ''}`}
      onClick={onClick}
      aria-label={label}
    >
      {icon}
    </button>
  );
}
```

### Formatting

The project uses **Prettier** and **ESLint**:

```bash
# Format code
npm run format

# Lint code
npm run lint

# Auto-fix linting issues
npm run lint:fix
```

### File Naming

- Components: `PascalCase.tsx` (e.g., `ToolButton.tsx`)
- Hooks: `camelCase.ts` (e.g., `useAnnotator.ts`)
- Utils: `camelCase.ts` (e.g., `calculateRegion.ts`)
- Types: `PascalCase.ts` or `types.ts`

---

## Storybook Development

### Creating Stories

Stories are used for component development and documentation:

```typescript
// Button.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { ToolButton } from '../components/ToolButton';

const meta: Meta<typeof ToolButton> = {
  title: 'Components/ToolButton',
  component: ToolButton,
};

export default meta;
type Story = StoryObj<typeof ToolButton>;

export const Default: Story = {
  args: {
    icon: '📦',
    label: 'Box Tool',
    active: false,
  },
};

export const Active: Story = {
  args: {
    icon: '📦',
    label: 'Box Tool',
    active: true,
  },
};
```

### Running Storybook

```bash
npm run storybook
```

Visit `http://localhost:9090`

---

## Release Process

### Version Bumping

Follow [Semantic Versioning](https://semver.org/):

- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes

```bash
# Patch release (1.0.0 -> 1.0.1)
npm version patch

# Minor release (1.0.0 -> 1.1.0)
npm version minor

# Major release (1.0.0 -> 2.0.0)
npm version major
```

### Publishing

Only maintainers can publish:

```bash
# Build
npm run build:prod

# Test build
npm pack

# Publish to npm
npm publish --access public
```

---

## Debugging

### Debug Mode

Enable debug logging:

```javascript
localStorage.setItem('DEBUG', 'react-image-annotate:*');
```

### Browser DevTools

- Use React DevTools extension
- Check console for warnings/errors
- Use Network tab for image loading issues

### Storybook

Test components in isolation using Storybook for easier debugging.

---

## Additional Resources

- [React Documentation](https://react.dev/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Vite Guide](https://vitejs.dev/guide/)
- [Storybook Documentation](https://storybook.js.org/docs)
- [Material-UI Documentation](https://mui.com/)

---

## Getting Help

- **GitHub Issues**: Report bugs or request features
- **GitHub Discussions**: Ask questions or share ideas
- **Code Review**: Request review on your PRs

---

## License

By contributing, you agree that your contributions will be licensed under the project's license.

---

## Next Steps

- **[[Getting Started]]** - Learn how to use the library
- **[[API Reference]]** - Complete API documentation
- **[[Advanced Features]]** - Explore advanced capabilities

Thank you for contributing to react-image-annotate! 🎉
