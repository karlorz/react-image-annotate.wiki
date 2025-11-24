# Basic Usage

This guide covers the fundamental features and usage patterns of **@karlorz/react-image-annotate**.

## Component Overview

The main `ReactImageAnnotate` component provides a complete annotation interface with tools for drawing, editing, and labeling regions on images.

## Essential Props

### Basic Configuration

```javascript
import ReactImageAnnotate from "@karlorz/react-image-annotate";

<ReactImageAnnotate
  labelImages={true}
  regionClsList={["Class1", "Class2", "Class3"]}
  regionTagList={["tag1", "tag2", "tag3"]}
  images={imageArray}
  onExit={handleExit}
/>
```

### Prop Descriptions

#### `labelImages` (boolean)
Enables image labeling mode. When `true`, users can assign labels to entire images.

```javascript
labelImages={true}
```

#### `regionClsList` (string[])
Array of classification labels that can be assigned to annotated regions.

```javascript
regionClsList={["Person", "Car", "Tree", "Building"]}
```

#### `regionTagList` (string[])
Array of tags that can be applied to regions for additional metadata.

```javascript
regionTagList={["important", "review", "verified"]}
```

#### `images` (ImageObject[])
Array of image objects to annotate. Each object should have:

```javascript
images={[
  {
    src: "https://example.com/image1.jpg",  // Required
    name: "Image 1",                        // Required
    regions: []                             // Optional: existing annotations
  },
  {
    src: "/local/image2.png",
    name: "Image 2",
    regions: [
      {
        type: "box",
        x: 0.1,
        y: 0.2,
        w: 0.3,
        h: 0.4,
        cls: "Person"
      }
    ]
  }
]}
```

#### `onExit` (function)
Callback function called when user exits the annotation tool. Receives the output data.

```javascript
onExit={(output) => {
  console.log("Annotation data:", output);
  // Save or process annotations
}}
```

## Annotation Types

### Bounding Box

Draw rectangular regions around objects.

```javascript
<ReactImageAnnotate
  taskDescription="Draw boxes around all vehicles"
  regionClsList={["Car", "Truck", "Bus"]}
  images={images}
/>
```

**Output format:**
```javascript
{
  type: "box",
  x: 0.1,      // Normalized x position (0-1)
  y: 0.2,      // Normalized y position (0-1)
  w: 0.3,      // Normalized width (0-1)
  h: 0.4,      // Normalized height (0-1)
  cls: "Car"   // Classification
}
```

### Point Annotation

Mark specific points on images.

```javascript
<ReactImageAnnotate
  taskDescription="Mark the center of each object"
  enabledTools={["create-point"]}
  regionClsList={["Center", "Corner"]}
  images={images}
/>
```

**Output format:**
```javascript
{
  type: "point",
  x: 0.5,      // Normalized x position
  y: 0.5,      // Normalized y position
  cls: "Center"
}
```

### Polygon Annotation

Draw complex shapes with multiple points.

```javascript
<ReactImageAnnotate
  taskDescription="Outline the objects precisely"
  enabledTools={["create-polygon"]}
  regionClsList={["Object"]}
  images={images}
/>
```

**Output format:**
```javascript
{
  type: "polygon",
  points: [
    [0.1, 0.2],  // [x, y] pairs (normalized)
    [0.3, 0.2],
    [0.3, 0.4],
    [0.1, 0.4]
  ],
  cls: "Object"
}
```

## Working with Multiple Images

Handle multiple images in a single annotation session:

```javascript
const images = [
  { src: "/image1.jpg", name: "Image 1", regions: [] },
  { src: "/image2.jpg", name: "Image 2", regions: [] },
  { src: "/image3.jpg", name: "Image 3", regions: [] }
];

<ReactImageAnnotate
  images={images}
  regionClsList={["Object"]}
  onExit={(output) => {
    output.images.forEach((img, idx) => {
      console.log(`Image ${idx + 1}:`, img.regions.length, "regions");
    });
  }}
/>
```

## Handling Output Data

The `onExit` callback receives complete annotation data:

```javascript
function handleAnnotationComplete(output) {
  // output structure:
  // {
  //   images: [
  //     {
  //       src: "...",
  //       name: "...",
  //       regions: [...],
  //       cls: "..." (if labelImages is enabled)
  //     }
  //   ]
  // }

  // Save to backend
  fetch('/api/annotations', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(output)
  });

  // Or save to localStorage
  localStorage.setItem('annotations', JSON.stringify(output));
}

<ReactImageAnnotate
  images={images}
  regionClsList={["Person", "Car"]}
  onExit={handleAnnotationComplete}
/>
```

## Enabling Specific Tools

Control which annotation tools are available:

```javascript
<ReactImageAnnotate
  enabledTools={["create-box", "create-polygon"]}
  regionClsList={["Object"]}
  images={images}
/>
```

Available tools:
- `"create-box"` - Bounding box tool
- `"create-point"` - Point annotation tool
- `"create-polygon"` - Polygon drawing tool

## Adding Task Instructions

Provide clear instructions to annotators:

```javascript
<ReactImageAnnotate
  taskDescription="Draw bounding boxes around all people in the image. Include partially visible people."
  regionClsList={["Person"]}
  images={images}
/>
```

## Pre-existing Annotations

Load images with existing annotations for editing:

```javascript
const imagesWithAnnotations = [
  {
    src: "/image.jpg",
    name: "Pre-annotated Image",
    regions: [
      {
        type: "box",
        x: 0.2,
        y: 0.3,
        w: 0.4,
        h: 0.5,
        cls: "Person",
        tags: ["verified"]
      }
    ]
  }
];

<ReactImageAnnotate
  images={imagesWithAnnotations}
  regionClsList={["Person", "Car"]}
  regionTagList={["verified", "needs-review"]}
  onExit={handleExit}
/>
```

## Common Patterns

### Quality Assurance Workflow

```javascript
function QAAnnotationTool({ originalAnnotations }) {
  const handleQA = (output) => {
    // Compare with original
    const changes = compareAnnotations(originalAnnotations, output);
    submitQAReview(changes);
  };

  return (
    <ReactImageAnnotate
      images={originalAnnotations}
      regionClsList={["Correct", "Incorrect", "Missing"]}
      taskDescription="Review and correct annotations"
      onExit={handleQA}
    />
  );
}
```

### Batch Annotation

```javascript
function BatchAnnotator({ imageBatch, onBatchComplete }) {
  return (
    <ReactImageAnnotate
      images={imageBatch}
      regionClsList={["Cat", "Dog"]}
      onExit={(output) => {
        onBatchComplete(output);
        // Load next batch
      }}
    />
  );
}
```

## Next Steps

- **[[Advanced Features]]** - Explore headless mode, theming, and internationalization
- **[[API Reference]]** - Complete prop reference and callbacks
- **[[Development Guide]]** - Contribute to the project

## Tips and Best Practices

1. **Normalized Coordinates**: All coordinates are normalized (0-1), making annotations resolution-independent
2. **Image Loading**: Ensure images are properly loaded before initializing the component
3. **Performance**: For large image sets, consider pagination or lazy loading
4. **Accessibility**: Provide clear task descriptions for better user experience
5. **Data Validation**: Always validate annotation data before saving
