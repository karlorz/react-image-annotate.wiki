# API Reference

Complete API documentation for **@karlorz/react-image-annotate**.

## ReactImageAnnotate Component

The main component for creating annotation interfaces.

### Props

#### Core Configuration

##### `images`
**Type**: `ImageObject[]`
**Required**: Yes

Array of image objects to annotate.

```typescript
interface ImageObject {
  src: string;              // Image URL or path
  name: string;             // Image identifier/name
  regions?: Region[];       // Existing annotations
  cls?: string;            // Image-level classification
  tags?: string[];         // Image-level tags
}
```

**Example**:
```javascript
images={[
  {
    src: "https://example.com/image.jpg",
    name: "Image 1",
    regions: []
  }
]}
```

---

##### `regionClsList`
**Type**: `string[]`
**Required**: No
**Default**: `[]`

Array of classification labels for regions.

```javascript
regionClsList={["Person", "Car", "Tree", "Building"]}
```

---

##### `regionTagList`
**Type**: `string[]`
**Required**: No
**Default**: `[]`

Array of tags that can be applied to regions.

```javascript
regionTagList={["important", "verified", "needs-review"]}
```

---

##### `labelImages`
**Type**: `boolean`
**Required**: No
**Default**: `false`

Enable image-level labeling.

```javascript
labelImages={true}
```

---

#### Tool Configuration

##### `enabledTools`
**Type**: `string[]`
**Required**: No
**Default**: `["create-box", "create-polygon", "create-point"]`

Specify which annotation tools are available.

**Available tools**:
- `"create-box"` - Bounding box
- `"create-polygon"` - Polygon
- `"create-point"` - Point annotation
- `"select"` - Selection tool
- `"pan"` - Pan tool
- `"zoom"` - Zoom tool

```javascript
enabledTools={["create-box", "create-polygon"]}
```

---

##### `defaultTool`
**Type**: `string`
**Required**: No
**Default**: `"create-box"`

Default active tool when component loads.

```javascript
defaultTool="create-polygon"
```

---

##### `showCrosshair`
**Type**: `boolean`
**Required**: No
**Default**: `true`

Show crosshair cursor for precision.

```javascript
showCrosshair={true}
```

---

#### UI Customization

##### `taskDescription`
**Type**: `string`
**Required**: No

Task instructions displayed to users.

```javascript
taskDescription="Draw bounding boxes around all vehicles"
```

---

##### `language`
**Type**: `"en" | "zh" | "vi"`
**Required**: No
**Default**: `"en"`

Interface language.

```javascript
language="zh"  // Chinese
```

---

##### `translations`
**Type**: `Record<string, Record<string, string>>`
**Required**: No

Custom translations or overrides.

```javascript
translations={{
  en: {
    "toolbar.box": "Draw Box",
    "toolbar.polygon": "Draw Shape"
  }
}}
```

---

##### `theme`
**Type**: `"light" | "dark"`
**Required**: No
**Default**: `"light"`

UI theme mode. Use with Material-UI ThemeProvider for full customization.

```javascript
theme="dark"
```

---

#### Advanced Options

##### `allowComments`
**Type**: `boolean`
**Required**: No
**Default**: `false`

Enable comment field for regions.

```javascript
allowComments={true}
```

---

##### `videoMode`
**Type**: `boolean`
**Required**: No
**Default**: `false`

Enable video annotation mode.

```javascript
videoMode={true}
```

---

##### `videoSrc`
**Type**: `string`
**Required**: No

Video source URL (required when `videoMode={true}`).

```javascript
videoSrc="/path/to/video.mp4"
```

---

##### `framerate`
**Type**: `number`
**Required**: No
**Default**: `30`

Video framerate for frame-by-frame annotation.

```javascript
framerate={60}
```

---

##### `keyboardShortcuts`
**Type**: `Record<string, string[]>`
**Required**: No

Custom keyboard shortcuts.

```javascript
keyboardShortcuts={{
  delete: ['Delete', 'd'],
  undo: ['Control+z'],
  nextImage: ['n', 'ArrowRight']
}}
```

---

##### `toolSettings`
**Type**: `Record<string, object>`
**Required**: No

Tool-specific configuration.

```javascript
toolSettings={{
  "create-box": {
    minSize: 10,
    snapToGrid: true
  }
}}
```

---

##### `lazyLoad`
**Type**: `boolean`
**Required**: No
**Default**: `false`

Enable lazy loading for large image sets.

```javascript
lazyLoad={true}
```

---

##### `virtualScrolling`
**Type**: `boolean`
**Required**: No
**Default**: `false`

Enable virtual scrolling for performance.

```javascript
virtualScrolling={true}
```

---

### Callbacks

##### `onExit`
**Type**: `(output: AnnotationOutput) => void`
**Required**: No

Called when user exits the annotation tool.

```javascript
onExit={(output) => {
  console.log("Final annotations:", output);
  saveToBackend(output);
}}
```

**Output structure**:
```typescript
interface AnnotationOutput {
  images: Array<{
    src: string;
    name: string;
    regions: Region[];
    cls?: string;
    tags?: string[];
  }>;
}
```

---

##### `onSave`
**Type**: `(output: AnnotationOutput) => void`
**Required**: No

Called when user clicks save button.

```javascript
onSave={(output) => {
  saveToBackend(output);
}}
```

---

##### `onRegionAdded`
**Type**: `(region: Region) => void`
**Required**: No

Called when a new region is created.

```javascript
onRegionAdded={(region) => {
  console.log("New region:", region);
}}
```

---

##### `onRegionUpdated`
**Type**: `(region: Region, index: number) => void`
**Required**: No

Called when a region is modified.

```javascript
onRegionUpdated={(region, index) => {
  console.log("Updated region", index, region);
}}
```

---

##### `onRegionDeleted`
**Type**: `(region: Region, index: number) => void`
**Required**: No

Called when a region is deleted.

```javascript
onRegionDeleted={(region, index) => {
  console.log("Deleted region", index);
}}
```

---

##### `onImageChanged`
**Type**: `(image: ImageObject, index: number) => void`
**Required**: No

Called when active image changes.

```javascript
onImageChanged={(image, index) => {
  console.log("Now viewing:", image.name);
}}
```

---

##### `onFrameAnnotated`
**Type**: `(frameNumber: number, regions: Region[]) => void`
**Required**: No

Called when a video frame is annotated (video mode only).

```javascript
onFrameAnnotated={(frameNumber, regions) => {
  console.log(`Frame ${frameNumber}:`, regions);
}}
```

---

## Region Object

### Region Types

#### Bounding Box

```typescript
interface BoxRegion {
  type: "box";
  x: number;        // Normalized x (0-1)
  y: number;        // Normalized y (0-1)
  w: number;        // Normalized width (0-1)
  h: number;        // Normalized height (0-1)
  cls?: string;     // Classification
  tags?: string[];  // Tags
  comment?: string; // Comment (if enabled)
  id?: string;      // Unique identifier
}
```

#### Polygon

```typescript
interface PolygonRegion {
  type: "polygon";
  points: Array<[number, number]>;  // Array of [x, y] pairs (normalized)
  cls?: string;
  tags?: string[];
  comment?: string;
  id?: string;
}
```

#### Point

```typescript
interface PointRegion {
  type: "point";
  x: number;        // Normalized x (0-1)
  y: number;        // Normalized y (0-1)
  cls?: string;
  tags?: string[];
  comment?: string;
  id?: string;
}
```

---

## useAnnotator Hook

Headless hook for custom UI implementations.

### Usage

```javascript
import { useAnnotator } from "@karlorz/react-image-annotate";

const {
  currentImage,
  currentImageIndex,
  regions,
  selectedRegion,
  addRegion,
  updateRegion,
  deleteRegion,
  selectRegion,
  nextImage,
  prevImage,
  goToImage,
  save,
  exit
} = useAnnotator(options);
```

### Options

```typescript
interface UseAnnotatorOptions {
  images: ImageObject[];
  regionClsList?: string[];
  regionTagList?: string[];
  onSave?: (data: AnnotationOutput) => void;
  onExit?: (data: AnnotationOutput) => void;
}
```

### Return Values

#### State

- **`currentImage`**: `ImageObject | null` - Currently active image
- **`currentImageIndex`**: `number` - Index of current image
- **`regions`**: `Region[]` - Regions for current image
- **`selectedRegion`**: `number | null` - Index of selected region

#### Methods

##### `addRegion(region: Region): void`
Add new region to current image.

```javascript
addRegion({
  type: "box",
  x: 0.1,
  y: 0.2,
  w: 0.3,
  h: 0.4,
  cls: "Person"
});
```

---

##### `updateRegion(index: number, updates: Partial<Region>): void`
Update existing region.

```javascript
updateRegion(0, { cls: "Car" });
```

---

##### `deleteRegion(index: number): void`
Delete a region.

```javascript
deleteRegion(0);
```

---

##### `selectRegion(index: number | null): void`
Select or deselect a region.

```javascript
selectRegion(0);     // Select first region
selectRegion(null);  // Deselect
```

---

##### `nextImage(): void`
Navigate to next image.

```javascript
nextImage();
```

---

##### `prevImage(): void`
Navigate to previous image.

```javascript
prevImage();
```

---

##### `goToImage(index: number): void`
Jump to specific image.

```javascript
goToImage(5);
```

---

##### `save(): void`
Trigger save callback with current data.

```javascript
save();
```

---

##### `exit(): void`
Trigger exit callback with current data.

```javascript
exit();
```

---

## TypeScript Types

### Complete Type Definitions

```typescript
// Main component props
interface ReactImageAnnotateProps {
  images: ImageObject[];
  regionClsList?: string[];
  regionTagList?: string[];
  labelImages?: boolean;
  enabledTools?: string[];
  defaultTool?: string;
  showCrosshair?: boolean;
  taskDescription?: string;
  language?: "en" | "zh" | "vi";
  translations?: Record<string, Record<string, string>>;
  theme?: "light" | "dark";
  allowComments?: boolean;
  videoMode?: boolean;
  videoSrc?: string;
  framerate?: number;
  keyboardShortcuts?: Record<string, string[]>;
  toolSettings?: Record<string, any>;
  lazyLoad?: boolean;
  virtualScrolling?: boolean;
  onExit?: (output: AnnotationOutput) => void;
  onSave?: (output: AnnotationOutput) => void;
  onRegionAdded?: (region: Region) => void;
  onRegionUpdated?: (region: Region, index: number) => void;
  onRegionDeleted?: (region: Region, index: number) => void;
  onImageChanged?: (image: ImageObject, index: number) => void;
  onFrameAnnotated?: (frameNumber: number, regions: Region[]) => void;
}

// Image object
interface ImageObject {
  src: string;
  name: string;
  regions?: Region[];
  cls?: string;
  tags?: string[];
}

// Region union type
type Region = BoxRegion | PolygonRegion | PointRegion;

// Annotation output
interface AnnotationOutput {
  images: ImageObject[];
}
```

---

## Next Steps

- **[[Basic Usage]]** - Learn how to use these props
- **[[Advanced Features]]** - Explore headless mode and theming
- **[[Development Guide]]** - Contribute to the project

## Examples

For complete working examples, visit the [GitHub repository examples folder](https://github.com/karlorz/react-image-annotate/tree/main/examples).
