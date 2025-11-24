# Getting Started

This guide will help you get started with **@karlorz/react-image-annotate** in your React application.

## What is React Image Annotate?

React Image Annotate is a powerful, flexible image annotation library that allows you to:
- Draw and edit bounding boxes, polygons, and points on images
- Label and classify image regions
- Create training datasets for machine learning
- Build custom annotation tools with headless architecture

## Prerequisites

Before you begin, ensure you have:
- Node.js 16.x or higher installed
- A React project (React 18+ recommended)
- Basic knowledge of React hooks and components

## Installation

Install the package using npm or bun:

**Using npm (recommended):**
```bash
npm install @karlorz/react-image-annotate
```

**Using bun:**
```bash
bun add @karlorz/react-image-annotate
```

See the **[[Installation]]** page for more detailed installation instructions.

## Your First Annotation Tool

Here's a minimal example to get you started:

```javascript
import React from 'react';
import ReactImageAnnotate from "@karlorz/react-image-annotate";

function App() {
  return (
    <div style={{ height: '100vh' }}>
      <ReactImageAnnotate
        labelImages
        regionClsList={["Cat", "Dog", "Bird"]}
        images={[
          {
            src: "https://placekitten.com/408/287",
            name: "Sample Image",
            regions: []
          }
        ]}
        onExit={(output) => {
          console.log("Annotations:", output);
        }}
      />
    </div>
  );
}

export default App;
```

## Understanding the Basic Props

- **`labelImages`**: Enables labeling mode for images
- **`regionClsList`**: Array of classification labels for regions
- **`images`**: Array of image objects with `src`, `name`, and `regions`
- **`onExit`**: Callback function when annotation is complete

## Next Steps

- **[[Basic Usage]]** - Learn more annotation types and configurations
- **[[Advanced Features]]** - Explore headless mode, theming, and i18n
- **[[API Reference]]** - Complete list of props and callbacks

## Common Use Cases

1. **Machine Learning Dataset Creation**: Annotate images for training object detection models
2. **Quality Assurance**: Mark defects or areas of interest in images
3. **Medical Imaging**: Annotate medical scans for research or diagnosis
4. **E-commerce**: Tag products and features in product images
5. **GIS Applications**: Mark locations and features on maps

## Troubleshooting

If you encounter issues:
1. Ensure React version is 18+
2. Check that the image URLs are accessible
3. Verify all required props are provided
4. Check browser console for error messages

For more help, visit the [GitHub Issues](https://github.com/karlorz/react-image-annotate/issues) page.
