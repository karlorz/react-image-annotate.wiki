# Installation

This guide covers installing **@karlorz/react-image-annotate** in your project and setting up dependencies.

## Requirements

### System Requirements
- **Node.js**: 16.x or higher
- **npm**: 8.x or higher (or **bun** as alternative)
- **React**: 18.x or higher

### Browser Support
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)

## Package Installation

### Using npm (Recommended)

```bash
npm install @karlorz/react-image-annotate
```

This will install the latest stable version of the package and all required dependencies.

### Using bun

If you're using [bun](https://bun.sh/) as your JavaScript runtime and package manager:

```bash
bun add @karlorz/react-image-annotate
```

### Using yarn

```bash
yarn add @karlorz/react-image-annotate
```

## Peer Dependencies

The library has the following peer dependencies that should already be in your React project:

```json
{
  "react": "^18.0.0",
  "react-dom": "^18.0.0"
}
```

If they're not installed, add them:

```bash
npm install react react-dom
```

## TypeScript Support

The package includes TypeScript definitions out of the box. No additional `@types` packages are needed.

If you're using TypeScript, ensure your `tsconfig.json` includes:

```json
{
  "compilerOptions": {
    "jsx": "react-jsx",
    "moduleResolution": "node",
    "esModuleInterop": true
  }
}
```

## Verification

After installation, verify the package is correctly installed:

```bash
npm list @karlorz/react-image-annotate
```

You should see the installed version in the output.

## Importing the Component

Once installed, you can import the component in your React files:

```javascript
// Default import
import ReactImageAnnotate from "@karlorz/react-image-annotate";

// Or named import (if using headless mode)
import { useAnnotator } from "@karlorz/react-image-annotate";
```

## Setting Up Styles

The component comes with built-in Material-UI v6 styling, so no additional CSS imports are required. However, ensure your app has a proper viewport setup:

```html
<!-- In your index.html -->
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

## Troubleshooting Installation Issues

### npm Installation Fails

If you encounter errors during installation:

1. Clear npm cache:
```bash
npm cache clean --force
```

2. Delete `node_modules` and `package-lock.json`:
```bash
rm -rf node_modules package-lock.json
npm install
```

### Version Conflicts

If you have version conflicts with dependencies:

```bash
npm install @karlorz/react-image-annotate --legacy-peer-deps
```

### Module Not Found Errors

Ensure your bundler (Webpack, Vite, etc.) is configured to handle ES modules:

**For Vite (recommended):**
```javascript
// vite.config.js
export default {
  optimizeDeps: {
    include: ['@karlorz/react-image-annotate']
  }
}
```

**For Create React App:**
No additional configuration needed.

## Next Steps

- **[[Getting Started]]** - Create your first annotation tool
- **[[Basic Usage]]** - Learn core features and props
- **[[Development Guide]]** - Set up local development environment

## Version Information

To check which version you have installed:

```bash
npm list @karlorz/react-image-annotate
```

To update to the latest version:

```bash
npm update @karlorz/react-image-annotate
```

To install a specific version:

```bash
npm install @karlorz/react-image-annotate@3.0.0
```
