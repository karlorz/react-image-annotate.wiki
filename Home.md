# React Image Annotate

Welcome to the official wiki for **@karlorz/react-image-annotate** - the best image/video annotation tool for React applications.

## Overview

React Image Annotate is a comprehensive, feature-rich library for creating image annotations with support for multiple annotation types, modern development patterns, and extensive customization options.

### Key Features

- 📦 **Multiple Annotation Types**: Bounding Box, Point, and Polygon
- 🎨 **Customizable UI**: Headless architecture with Material-UI v6 theming
- 🌍 **Internationalization**: Built-in support for English, Chinese, and Vietnamese
- 🔍 **Advanced Tools**: Zooming, scaling, panning, and cursor crosshair
- 📱 **Multi-Image Support**: Handle multiple images in a single session
- ⚡ **Modern Stack**: Built with React, TypeScript, and Vite
- 🎭 **Theme Support**: Light and dark mode out of the box

## Documentation

### Getting Started
- **[[Getting Started]]** - Quick introduction and first steps
- **[[Installation]]** - Installation instructions for npm and bun
- **[[Basic Usage]]** - Simple examples to get you started

### Advanced Topics
- **[[Advanced Features]]** - Headless mode, theming, and internationalization
- **[[API Reference]]** - Complete API documentation
- **[[Development Guide]]** - Contributing and local development setup

### Resources
- [GitHub Repository](https://github.com/karlorz/react-image-annotate)
- [NPM Package](https://www.npmjs.com/package/@karlorz/react-image-annotate)
- [Demo/Storybook](http://localhost:9090) (when running locally)

## Quick Example

```javascript
import ReactImageAnnotate from "@karlorz/react-image-annotate";

const App = () => (
  <ReactImageAnnotate
    labelImages
    regionClsList={["Alpha", "Beta", "Charlie", "Delta"]}
    regionTagList={["tag1", "tag2", "tag3"]}
    images={[{
      src: "https://placekitten.com/408/287",
      name: "Image 1",
      regions: []
    }]}
  />
);
```

## Community & Support

- Report issues on [GitHub Issues](https://github.com/karlorz/react-image-annotate/issues)
- Contribute via [Pull Requests](https://github.com/karlorz/react-image-annotate/pulls)

## Version

Current version: **v3.x** (Headless Architecture)
