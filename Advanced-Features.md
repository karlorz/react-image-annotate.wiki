# Advanced Features

Explore the advanced capabilities of **@karlorz/react-image-annotate**, including headless architecture, theming, and internationalization.

## Headless Architecture (v3.x)

Version 3.x introduces a headless architecture that allows you to build completely custom UIs while leveraging the core annotation logic.

### Using the `useAnnotator` Hook

The `useAnnotator` hook provides access to the annotation engine without the default UI:

```javascript
import { useAnnotator } from "@karlorz/react-image-annotate";

function CustomAnnotationTool() {
  const {
    currentImage,
    regions,
    selectedRegion,
    addRegion,
    updateRegion,
    deleteRegion,
    selectRegion,
    nextImage,
    prevImage
  } = useAnnotator({
    images: [
      {
        src: "/image.jpg",
        name: "Image 1",
        regions: []
      }
    ],
    regionClsList: ["Person", "Car"]
  });

  return (
    <div className="custom-ui">
      <div className="toolbar">
        <button onClick={prevImage}>Previous</button>
        <button onClick={nextImage}>Next</button>
      </div>

      <canvas
        ref={canvasRef}
        onClick={(e) => {
          const rect = e.currentTarget.getBoundingClientRect();
          const x = (e.clientX - rect.left) / rect.width;
          const y = (e.clientY - rect.top) / rect.height;

          addRegion({
            type: "point",
            x,
            y,
            cls: "Person"
          });
        }}
      />

      <div className="regions-list">
        {regions.map((region, idx) => (
          <div
            key={idx}
            onClick={() => selectRegion(idx)}
            className={selectedRegion === idx ? "selected" : ""}
          >
            {region.cls} - {region.type}
            <button onClick={() => deleteRegion(idx)}>Delete</button>
          </div>
        ))}
      </div>
    </div>
  );
}
```

### Headless Hook API

**State Management**:
- `currentImage` - Currently active image object
- `currentImageIndex` - Index of current image
- `regions` - Array of regions for current image
- `selectedRegion` - Index of currently selected region

**Actions**:
- `addRegion(region)` - Add new region to current image
- `updateRegion(index, updates)` - Update existing region
- `deleteRegion(index)` - Remove a region
- `selectRegion(index)` - Select a region for editing
- `nextImage()` - Navigate to next image
- `prevImage()` - Navigate to previous image
- `goToImage(index)` - Jump to specific image

**Callbacks**:
- `onSave(data)` - Called when user saves annotations
- `onExit(data)` - Called when user exits the tool

## Theme Customization

React Image Annotate uses Material-UI v6 for theming, supporting light and dark modes.

### Using Built-in Themes

```javascript
import ReactImageAnnotate from "@karlorz/react-image-annotate";
import { ThemeProvider, createTheme } from '@mui/material/styles';

const darkTheme = createTheme({
  palette: {
    mode: 'dark',
  },
});

const lightTheme = createTheme({
  palette: {
    mode: 'light',
  },
});

function ThemedAnnotator() {
  const [isDark, setIsDark] = useState(false);

  return (
    <ThemeProvider theme={isDark ? darkTheme : lightTheme}>
      <button onClick={() => setIsDark(!isDark)}>
        Toggle Theme
      </button>
      <ReactImageAnnotate
        images={images}
        regionClsList={["Object"]}
      />
    </ThemeProvider>
  );
}
```

### Custom Theme Colors

```javascript
const customTheme = createTheme({
  palette: {
    mode: 'light',
    primary: {
      main: '#1976d2',
    },
    secondary: {
      main: '#dc004e',
    },
    background: {
      default: '#f5f5f5',
      paper: '#ffffff',
    },
  },
  components: {
    MuiButton: {
      styleOverrides: {
        root: {
          borderRadius: 8,
        },
      },
    },
  },
});

<ThemeProvider theme={customTheme}>
  <ReactImageAnnotate {...props} />
</ThemeProvider>
```

### Styling Components

Override specific component styles:

```javascript
import { styled } from '@mui/material/styles';

const StyledAnnotator = styled(ReactImageAnnotate)(({ theme }) => ({
  '& .annotation-toolbar': {
    backgroundColor: theme.palette.primary.main,
    padding: theme.spacing(2),
  },
  '& .region-label': {
    fontFamily: 'monospace',
    fontSize: 14,
  },
}));
```

## Internationalization (i18n)

Built-in support for multiple languages: English, Chinese, and Vietnamese.

### Setting Language

```javascript
import ReactImageAnnotate from "@karlorz/react-image-annotate";

<ReactImageAnnotate
  language="en"  // 'en', 'zh', 'vi'
  images={images}
  regionClsList={["Person", "Car"]}
/>
```

### Supported Languages

- **English**: `language="en"` (default)
- **Chinese (Simplified)**: `language="zh"`
- **Vietnamese**: `language="vi"`

### Custom Translations

Provide custom translations or override existing ones:

```javascript
const customTranslations = {
  en: {
    "toolbar.box": "Draw Box",
    "toolbar.polygon": "Draw Polygon",
    "toolbar.point": "Add Point",
    "toolbar.zoom-in": "Zoom In",
    "toolbar.zoom-out": "Zoom Out",
    "sidebar.regions": "Annotations",
    "sidebar.classes": "Categories",
  },
  es: {
    "toolbar.box": "Dibujar Caja",
    "toolbar.polygon": "Dibujar Polígono",
    "toolbar.point": "Agregar Punto",
    "toolbar.zoom-in": "Acercar",
    "toolbar.zoom-out": "Alejar",
    "sidebar.regions": "Anotaciones",
    "sidebar.classes": "Categorías",
  }
};

<ReactImageAnnotate
  language="es"
  translations={customTranslations}
  images={images}
  regionClsList={["Persona", "Coche"]}
/>
```

## Advanced Toolbar Configuration

### Custom Tool Configuration

```javascript
<ReactImageAnnotate
  enabledTools={["create-box", "create-polygon", "create-point"]}
  defaultTool="create-box"
  showCrosshair={true}
  allowComments={true}
  images={images}
  regionClsList={["Object"]}
/>
```

### Tool-specific Settings

```javascript
<ReactImageAnnotate
  images={images}
  regionClsList={["Object"]}
  toolSettings={{
    "create-box": {
      minSize: 10,  // Minimum box size in pixels
      snapToGrid: true,
      gridSize: 10
    },
    "create-polygon": {
      minPoints: 3,
      maxPoints: 20,
      autoClose: true
    }
  }}
/>
```

## Zoom and Pan Controls

### Programmatic Control

```javascript
function AnnotatorWithControls() {
  const annotatorRef = useRef();

  const zoomIn = () => {
    annotatorRef.current?.zoom(1.2);
  };

  const zoomOut = () => {
    annotatorRef.current?.zoom(0.8);
  };

  const resetView = () => {
    annotatorRef.current?.resetZoom();
  };

  return (
    <div>
      <div className="controls">
        <button onClick={zoomIn}>Zoom In</button>
        <button onClick={zoomOut}>Zoom Out</button>
        <button onClick={resetView}>Reset</button>
      </div>
      <ReactImageAnnotate
        ref={annotatorRef}
        images={images}
        regionClsList={["Object"]}
      />
    </div>
  );
}
```

### Touch and Mouse Controls

- **Mouse Wheel**: Zoom in/out
- **Click + Drag**: Pan around image
- **Touch Pinch**: Zoom on touch devices
- **Two-finger Drag**: Pan on touch devices

## Keyboard Shortcuts

Default keyboard shortcuts (customizable):

- **Delete/Backspace**: Delete selected region
- **Escape**: Deselect region
- **Arrow Keys**: Move selected region
- **+/-**: Zoom in/out
- **Space + Drag**: Pan (when zoom is active)
- **Ctrl/Cmd + Z**: Undo
- **Ctrl/Cmd + Shift + Z**: Redo

### Custom Shortcuts

```javascript
<ReactImageAnnotate
  keyboardShortcuts={{
    delete: ['Delete', 'Backspace'],
    undo: ['Control+z', 'Meta+z'],
    redo: ['Control+Shift+z', 'Meta+Shift+z'],
    nextImage: ['ArrowRight', 'n'],
    prevImage: ['ArrowLeft', 'p'],
  }}
  images={images}
  regionClsList={["Object"]}
/>
```

## Video Annotation Support

Annotate video frames:

```javascript
<ReactImageAnnotate
  videoMode={true}
  videoSrc="/path/to/video.mp4"
  framerate={30}
  onFrameAnnotated={(frameNumber, regions) => {
    console.log(`Frame ${frameNumber}:`, regions);
  }}
  regionClsList={["Person", "Car"]}
/>
```

## Performance Optimization

### Lazy Loading Images

```javascript
const lazyImages = images.map(img => ({
  ...img,
  src: img.thumbnail,  // Load thumbnail first
  fullSrc: img.src     // Full resolution loaded on demand
}));

<ReactImageAnnotate
  images={lazyImages}
  lazyLoad={true}
  regionClsList={["Object"]}
/>
```

### Virtual Scrolling for Large Datasets

```javascript
<ReactImageAnnotate
  images={largeImageArray}
  virtualScrolling={true}
  bufferSize={5}  // Number of images to preload
  regionClsList={["Object"]}
/>
```

## Event Callbacks

### Advanced Event Handling

```javascript
<ReactImageAnnotate
  images={images}
  regionClsList={["Object"]}

  onRegionAdded={(region) => {
    console.log("Region added:", region);
  }}

  onRegionUpdated={(region, index) => {
    console.log("Region updated:", region);
  }}

  onRegionDeleted={(region, index) => {
    console.log("Region deleted:", region);
  }}

  onImageChanged={(image, index) => {
    console.log("Changed to image:", index);
  }}

  onSave={(data) => {
    console.log("User clicked save:", data);
  }}

  onExit={(data) => {
    console.log("User exited:", data);
  }}
/>
```

## Next Steps

- **[[API Reference]]** - Complete prop and method documentation
- **[[Development Guide]]** - Set up local development
- **[[Basic Usage]]** - Review fundamental concepts

## Examples Repository

For more advanced examples, see the [examples directory](https://github.com/karlorz/react-image-annotate/tree/main/examples) in the GitHub repository.
