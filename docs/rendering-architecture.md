# VolView Rendering Architecture

This document provides a technical deep-dive into VolView's DICOM import and cinematic volume rendering pipeline. It serves as a reference for developers who want to understand, extend, or extract rendering features for other projects.

## Table of Contents

1. [Overview](#overview)
2. [DICOM Import Pipeline](#dicom-import-pipeline)
3. [Progressive Image Loading](#progressive-image-loading)
4. [Volume Rendering Pipeline](#volume-rendering-pipeline)
5. [Cinematic Volume Rendering (CVR)](#cinematic-volume-rendering-cvr)
6. [Transfer Functions & Presets](#transfer-functions--presets)
7. [Key Components Reference](#key-components-reference)
8. [Extracting Modules for Other Projects](#extracting-modules-for-other-projects)

---

## Overview

VolView implements a complete pipeline from DICOM file loading to cinematic volume rendering, all running in the browser using WebGL. The architecture is built on:

- **Vue 3** - UI framework with Composition API
- **Pinia** - State management
- **VTK.js** - WebGL-based scientific visualization
- **ITK-WASM** - Image processing in WebAssembly

### High-Level Data Flow

```
┌─────────────┐    ┌──────────────┐    ┌─────────────────┐    ┌──────────────┐
│ DICOM Files │ -> │ Parse & Load │ -> │ ProgressiveImage│ -> │ vtkImageData │
└─────────────┘    └──────────────┘    └─────────────────┘    └──────────────┘
                                                                      │
                                                                      v
┌─────────────┐    ┌──────────────┐    ┌─────────────────┐    ┌──────────────┐
│   Canvas    │ <- │ GPU Raycast  │ <- │ Transfer Funcs  │ <- │ CVR Settings │
└─────────────┘    └──────────────┘    └─────────────────┘    └──────────────┘
```

---

## DICOM Import Pipeline

### Entry Points

**File:** `src/actions/loadUserFiles.ts`

```typescript
// Load from File objects (drag & drop, file picker)
loadUserFiles(files: File[])

// Load from URLs with optional config
loadUrls(urls: string[], options?: { dicomWebConfig?, config? })
```

### Import Chain Processing

**File:** `src/io/import/importDataSources.ts`

The import system uses a chain of processors that sequentially handle different file types:

```typescript
const IMPORT_PROCESSORS = [
  updateFileMimeType,      // Detect file type
  handleDicomFile,         // Process DICOM files
  extractArchive,          // Handle .zip files
  handleAmazonS3,          // S3 URLs
  handleGoogleCloudStorage,// GCS URLs
  handleConfig,            // Config JSON files
  restoreStateFile,        // .volview session files
  importSingleFile,        // Generic image files
];
```

### DICOM File Handler

**File:** `src/io/import/processors/handleDicomFile.ts`

When a DICOM file is detected, it creates a `Chunk` object with two lazy loaders:

```typescript
interface Chunk {
  metaLoader: () => Promise<DicomMetadata>  // Loads tags only
  dataLoader: () => Promise<PixelData>       // Loads pixel data
}
```

This separation enables:
1. Quick metadata extraction for thumbnails and organization
2. Deferred pixel data loading for memory efficiency
3. Progressive/streaming loading of large datasets

### DICOM Parsing

**Directory:** `src/core/streaming/dicom/`

#### Generator-Based Parser (`dicomParser.ts`)

The parser uses JavaScript generators for memory-efficient streaming:

```typescript
// Coroutine-style parsing
function* parseDicom(reader: StreamingByteReader) {
  // Read file meta information
  const preamble = yield* readBytes(128);
  const magic = yield* readBytes(4); // "DICM"

  // Detect transfer syntax (explicit/implicit VR, endianness)
  const transferSyntax = yield* parseFileMetaInfo();

  // Read data elements until pixel data
  while (true) {
    const tag = yield* readTag();
    if (tag === PIXEL_DATA_TAG) break;
    const element = yield* parseElement(tag, transferSyntax);
    yield element;
  }
}
```

#### Metadata Loader (`dicomMetaLoader.ts`)

Extracts essential tags without loading pixel data:

```typescript
async function loadDicomMeta(file: File): Promise<DicomMeta> {
  // Stream file up to pixel data tag
  const tags = await streamDicomTags(file);

  // Extract key information
  return {
    modality: tags['0008,0060'],      // CT, MR, US, etc.
    rows: tags['0028,0010'],
    columns: tags['0028,0011'],
    pixelSpacing: tags['0028,0030'],
    sliceThickness: tags['0018,0050'],
    // ... other tags
  };
}
```

#### Volume Organization (`src/io/dicom.ts`)

Groups DICOM instances into 3D volumes:

```typescript
// Uses ITK-WASM to categorize slices into volumes
async function splitAndSort(files: File[]): Promise<VolumeInfo[]> {
  const result = await itkDicom.categorize(files);
  // Returns array of volumes with sorted slice order
}
```

---

## Progressive Image Loading

### ProgressiveImage Interface

**File:** `src/core/progressiveImage.ts`

The core abstraction for streaming volumetric data:

```typescript
interface ProgressiveImage {
  // Get current image data (may be incomplete)
  getVtkImageData(): vtkImageData | null;

  // Loading control
  startLoad(): void;
  stopLoad(): void;

  // Status
  getStatus(): 'incomplete' | 'complete';
  getLoadingProgress(): number; // 0-1

  // Events
  on('chunkLoad', (extent: number[]) => void);
  on('complete', () => void);
  on('error', (error: Error) => void);
}
```

### ChunkImage Implementation

**File:** `src/core/streaming/chunkImage.ts`

Implements progressive loading with chunk-based updates:

```typescript
class ChunkImage implements ProgressiveImage {
  private imageData: vtkImageData;
  private loadedExtent: number[] = [0, 0, 0, 0, 0, 0];

  async loadChunk(sliceRange: [number, number]) {
    const pixelData = await this.dataLoader(sliceRange);

    // Update vtkImageData scalars
    this.imageData.getPointData().getScalars().setData(pixelData);

    // Emit event for renderer to update
    this.emit('chunkLoad', { updatedExtent: sliceRange });
  }
}
```

### Image Cache Store

**File:** `src/store/image-cache.ts`

Manages all loaded images with caching:

```typescript
const useImageCacheStore = defineStore('imageCache', () => {
  const images = ref<Map<string, ProgressiveImage>>();

  function addProgressiveImage(id: string, image: ProgressiveImage) {
    images.value.set(id, image);
    image.startLoad(); // Begin streaming
  }

  function getVtkImageData(id: string): vtkImageData | null {
    const image = images.value.get(id);
    return image?.getVtkImageData() ?? null;
  }
});
```

---

## Volume Rendering Pipeline

### Component Architecture

```
VolumeViewer.vue
├── Container & layout management
├── Camera controls
└── VtkVolumeView.vue
    ├── vtkRenderer setup
    ├── vtkRenderWindow
    ├── Interactor configuration
    └── VtkBaseVolumeRepresentation.vue
        ├── vtkVolume (actor)
        ├── vtkVolumeMapper
        └── vtkVolumeProperty
```

### VtkVolumeView Setup

**File:** `src/components/vtk/VtkVolumeView.vue`

```typescript
// Initialize VTK rendering context
const renderWindow = vtkRenderWindow.newInstance();
const renderer = vtkRenderer.newInstance({ background: [0, 0, 0] });
renderWindow.addRenderer(renderer);

// Setup OpenGL context
const openGLRenderWindow = vtkOpenGLRenderWindow.newInstance();
renderWindow.addView(openGLRenderWindow);
openGLRenderWindow.setContainer(containerElement);

// Configure interactor
const interactor = vtkRenderWindowInteractor.newInstance();
interactor.setView(openGLRenderWindow);
interactor.initialize();

// Setup interaction style with manipulators
const style = vtkInteractorStyleManipulator.newInstance();
style.addMouseManipulator(vtkTrackballRotate.newInstance());  // Left button
style.addMouseManipulator(vtkTrackballPan.newInstance());     // Right button
style.addMouseManipulator(vtkTrackballZoom.newInstance());    // Scroll
interactor.setInteractorStyle(style);
```

### Volume Representation

**File:** `src/components/vtk/VtkBaseVolumeRepresentation.vue`

```typescript
// Create volume rendering pipeline
const mapper = vtkVolumeMapper.newInstance();
const volume = vtkVolume.newInstance();
const property = vtkVolumeProperty.newInstance();

volume.setMapper(mapper);
volume.setProperty(property);

// Connect to image data
watchEffect(() => {
  const imageData = useImageCacheStore().getVtkImageData(imageId);
  if (imageData) {
    mapper.setInputData(imageData);
    renderer.addVolume(volume);
  }
});

// Handle progressive loading updates
progressiveImage.on('chunkLoad', ({ updatedExtent }) => {
  mapper.modified();
  renderWindow.render();
});
```

---

## Cinematic Volume Rendering (CVR)

### CVR Parameter Controls

**File:** `src/components/VolumeProperties.vue`

User-configurable CVR parameters:

| Parameter | Range | Description |
|-----------|-------|-------------|
| Volume Quality | 1-4 | Sample density (Good/Better/Ultra/Beta) |
| Ambient | 0-1 | Ambient lighting coefficient |
| Diffuse | 0-1 | Diffuse lighting coefficient |
| Specular | 0-1 | Specular lighting coefficient |
| Light Follows Camera | bool | Head light vs scene light |
| LAO Kernel Size | int | Local ambient occlusion kernel |
| LAO Kernel Radius | float | LAO sampling radius |
| Scattering Blend | 0-1 | Volumetric scattering factor |

### CVR Implementation Functions

**File:** `src/utils/volumeProperties.ts`

#### 1. Cinematic Lighting

```typescript
function setCinematicLighting(params: {
  renderer: vtkRenderer;
  volume: vtkVolume;
  lightFollowsCamera: boolean;
}) {
  const { renderer, volume, lightFollowsCamera } = params;

  // Remove existing lights
  renderer.removeAllLights();

  // Create positional light at volume center
  const light = vtkLight.newInstance({
    positional: true,
    coneAngle: 90,
    intensity: 1.0,
  });

  // Position at volume center
  const bounds = volume.getBounds();
  const center = [
    (bounds[0] + bounds[1]) / 2,
    (bounds[2] + bounds[3]) / 2,
    (bounds[4] + bounds[5]) / 2,
  ];
  light.setFocalPoint(...center);

  if (lightFollowsCamera) {
    // Head light - follows camera position
    light.setLightTypeToHeadLight();
  } else {
    // Scene light - fixed position above volume
    light.setLightTypeToSceneLight();
    light.setPosition(center[0], center[1] + 1000, center[2]);
  }

  renderer.addLight(light);
}
```

#### 2. Volume Sampling Quality

```typescript
function setCinematicVolumeSampling(params: {
  mapper: vtkVolumeMapper;
  imageData: vtkImageData;
  quality: number;        // 1-4
  useGlobalIllumination: boolean;
}) {
  const { mapper, imageData, quality, useGlobalIllumination } = params;

  // Calculate base sample distance from image spacing
  const spacing = imageData.getSpacing();
  const minSpacing = Math.min(...spacing);
  let sampleDistance = minSpacing;

  // Increase density for higher quality
  if (quality > 1) {
    sampleDistance /= 0.5 * quality * quality;
  }

  mapper.setSampleDistance(sampleDistance);

  // Calculate spatial diagonal for ray sampling
  const dimensions = imageData.getDimensions();
  const spatialDiagonal = Math.sqrt(
    Math.pow(dimensions[0] * spacing[0], 2) +
    Math.pow(dimensions[1] * spacing[1], 2) +
    Math.pow(dimensions[2] * spacing[2], 2)
  );

  // Set maximum samples per ray
  const maxSamples = Math.ceil(spatialDiagonal / sampleDistance) + 1;
  mapper.setMaximumSamplesPerRay(maxSamples);

  // Global illumination reach (for multi-bounce lighting)
  if (useGlobalIllumination) {
    mapper.setGlobalIlluminationReach(0.25 * quality);
  }
}
```

#### 3. Volume Shading

```typescript
function setCinematicVolumeShading(params: {
  property: vtkVolumeProperty;
  imageData: vtkImageData;
  ambient: number;
  diffuse: number;
  specular: number;
  cvrEnabled: boolean;
}) {
  const { property, imageData, ambient, diffuse, specular, cvrEnabled } = params;

  // Calculate scalar opacity unit distance
  const bounds = imageData.getBounds();
  const diagonal = Math.sqrt(
    Math.pow(bounds[1] - bounds[0], 2) +
    Math.pow(bounds[3] - bounds[2], 2) +
    Math.pow(bounds[5] - bounds[4], 2)
  );
  property.setScalarOpacityUnitDistance(0, diagonal / 500);

  if (cvrEnabled) {
    // Enable shading with user parameters
    property.setShade(true);
    property.setAmbient(ambient);
    property.setDiffuse(diffuse);
    property.setSpecular(specular);
    property.setSpecularPower(10);

    // Enable gradient opacity for edge enhancement
    property.setUseGradientOpacity(0, true);
    property.setGradientOpacityMinimumValue(0, 0);
    property.setGradientOpacityMaximumValue(0, diagonal / 50);
  } else {
    // Disable shading for basic rendering
    property.setShade(false);
    property.setUseGradientOpacity(0, false);
  }
}
```

#### 4. Volumetric Scattering

```typescript
function setCinematicVolumeScatter(params: {
  mapper: vtkVolumeMapper;
  scatterBlend: number; // 0-1
}) {
  const { mapper, scatterBlend } = params;

  if (scatterBlend > 0) {
    // Enable volumetric scattering blending
    mapper.setVolumetricScatteringBlending(scatterBlend);
  } else {
    mapper.setVolumetricScatteringBlending(0);
  }
}
```

#### 5. Local Ambient Occlusion

```typescript
function setCinematicLocalAmbientOcclusion(params: {
  mapper: vtkVolumeMapper;
  enabled: boolean;
  kernelSize: number;
  kernelRadius: number;
}) {
  const { mapper, enabled, kernelSize, kernelRadius } = params;

  if (enabled) {
    mapper.setLocalAmbientOcclusion(true);
    mapper.setLAOKernelSize(kernelSize);
    mapper.setLAOKernelRadius(kernelRadius);
  } else {
    mapper.setLocalAmbientOcclusion(false);
  }
}
```

### Applying CVR Settings

**File:** `src/components/vtk/VtkBaseVolumeRepresentation.vue`

```typescript
// Apply all CVR settings reactively
watchEffect(() => {
  const config = viewConfigStore.getVolumeColorConfig(viewId, imageId);
  const imageData = imageCacheStore.getVtkImageData(imageId);

  if (!imageData || !config) return;

  // Skip during animation for performance
  if (isAnimating.value) return;

  setCinematicLighting({
    renderer,
    volume,
    lightFollowsCamera: config.lightFollowsCamera,
  });

  setCinematicVolumeSampling({
    mapper,
    imageData,
    quality: config.volumeQuality,
    useGlobalIllumination: config.volumeQuality >= 3,
  });

  setCinematicVolumeShading({
    property,
    imageData,
    ambient: config.ambient,
    diffuse: config.diffuse,
    specular: config.specular,
    cvrEnabled: config.cinematicEnabled,
  });

  setCinematicVolumeScatter({
    mapper,
    scatterBlend: config.volumetricScatteringBlend,
  });

  setCinematicLocalAmbientOcclusion({
    mapper,
    enabled: config.laoEnabled,
    kernelSize: config.laoKernelSize,
    kernelRadius: config.laoKernelRadius,
  });
});
```

---

## Transfer Functions & Presets

### Color Transfer Function Store

**File:** `src/store/view-configs/volume-coloring.ts`

```typescript
interface VolumeColorConfig {
  colorTransferFunction: {
    preset: string;           // e.g., "CT-Bone", "MR-Default"
    mappingRange: [number, number];
  };
  opacityFunction: {
    mode: 'Gaussians' | 'Points' | 'Nodes';
    gaussians?: GaussianConfig[];
    points?: PointConfig[];
    nodes?: NodeConfig[];
    mappingRange: [number, number];
  };
}

// Modality-based preset selection
function getDefaultPreset(modality: string): string {
  switch (modality) {
    case 'CT': return 'CT-AAA';
    case 'MR': return 'MR-Default';
    case 'US': return 'US-Fetal';
    default: return 'Grayscale';
  }
}
```

### Preset System

**File:** `src/vtk/ColorMaps.ts`

```typescript
// Register VTK.js built-in colormaps
import vtkColorMaps from '@kitware/vtk.js/Rendering/Core/ColorTransferFunction/ColorMaps';

// Add custom medical presets
import MedicalPresets from './MedicalColorPresets.json';

// Preset categories by modality
const PRESET_GROUPS = {
  CT: [
    'CT-AAA', 'CT-AAA2', 'CT-Bone', 'CT-Bones',
    'CT-Cardiac', 'CT-Cardiac2', 'CT-Cardiac3',
    'CT-Chest-Contrast-Enhanced', 'CT-Chest-Vessels',
    'CT-Coronary-Arteries', 'CT-Coronary-Arteries-2',
    'CT-Coronary-Arteries-3', 'CT-Cropped-Volume-Bone',
    'CT-Fat', 'CT-Liver-Vasculature', 'CT-Lung',
    'CT-MIP', 'CT-Muscle', 'CT-Pulmonary-Arteries',
    'CT-Soft-Tissue', 'CT-Air', 'CT-X-ray',
  ],
  MR: ['MR-Default', 'MR-Angio', 'MR-MIP', 'MR-T2-Brain'],
  US: ['US-Fetal'],
  DTI: ['DTI-FA-Brain'],
};

// Register all presets
function registerColorMaps() {
  vtkColorMaps.addPreset(MedicalPresets);
}
```

### Applying Transfer Functions

**File:** `src/composables/useColoringEffect.ts`

```typescript
function applyColoring(params: {
  property: vtkVolumeProperty;
  imageData: vtkImageData;
  colorConfig: VolumeColorConfig;
}) {
  const { property, imageData, colorConfig } = params;

  // Get scalar range from image
  const scalars = imageData.getPointData().getScalars();
  const dataRange = scalars.getRange();

  // Create color transfer function
  const ctf = vtkColorTransferFunction.newInstance();
  const preset = vtkColorMaps.getPresetByName(colorConfig.colorTransferFunction.preset);
  ctf.applyColorMap(preset);

  // Apply mapping range
  const [min, max] = colorConfig.colorTransferFunction.mappingRange;
  ctf.setMappingRange(min, max);
  ctf.updateRange();

  // Create opacity transfer function
  const otf = vtkPiecewiseFunction.newInstance();

  switch (colorConfig.opacityFunction.mode) {
    case 'Gaussians':
      applyGaussianOpacity(otf, colorConfig.opacityFunction.gaussians);
      break;
    case 'Points':
      applyPointsOpacity(otf, colorConfig.opacityFunction.points);
      break;
    case 'Nodes':
      applyNodesOpacity(otf, colorConfig.opacityFunction.nodes);
      break;
  }

  // Apply to volume property
  property.setRGBTransferFunction(0, ctf);
  property.setScalarOpacity(0, otf);
}

function applyGaussianOpacity(otf: vtkPiecewiseFunction, gaussians: GaussianConfig[]) {
  // Each gaussian defined by: position, height, width, xBias, yBias
  for (const g of gaussians) {
    otf.addGaussian(g.position, g.height, g.width, g.xBias, g.yBias);
  }
}
```

### Transfer Function Editor

**File:** `src/components/VolumeRendering.vue`

The editor uses VTK.js's `PiecewiseGaussianWidget`:

```typescript
// Create histogram-based editor widget
const widget = vtkPiecewiseGaussianWidget.newInstance({
  numberOfBins: 256,
  size: [400, 150],
});

// Connect to image histogram
watchEffect(() => {
  const imageData = imageCacheStore.getVtkImageData(imageId);
  if (imageData) {
    const histogram = computeHistogram(imageData);
    widget.setDataArray(histogram);
  }
});

// Update store when user modifies transfer function
widget.onOpacityChange(() => {
  const gaussians = widget.getGaussians();
  viewConfigStore.setOpacityFunction(viewId, imageId, {
    mode: 'Gaussians',
    gaussians,
  });
});
```

---

## Key Components Reference

### Stores

| Store | File | Purpose |
|-------|------|---------|
| `useDICOMStore` | `src/store/datasets-dicom.ts` | DICOM volume management |
| `useImageCacheStore` | `src/store/image-cache.ts` | Image data caching |
| `useViewConfigStore` | `src/store/view-configs/` | Per-view rendering settings |
| `useToolStore` | `src/store/tools/` | Annotation tool state |

### Core Classes

| Class | File | Purpose |
|-------|------|---------|
| `ProgressiveImage` | `src/core/progressiveImage.ts` | Streaming image interface |
| `ChunkImage` | `src/core/streaming/chunkImage.ts` | Chunk-based loading |
| `DicomParser` | `src/core/streaming/dicom/dicomParser.ts` | DICOM tag parsing |

### Vue Components

| Component | File | Purpose |
|-----------|------|---------|
| `VolumeViewer` | `src/components/VolumeViewer.vue` | 3D view container |
| `VtkVolumeView` | `src/components/vtk/VtkVolumeView.vue` | VTK renderer setup |
| `VtkBaseVolumeRepresentation` | `src/components/vtk/VtkBaseVolumeRepresentation.vue` | Volume pipeline |
| `RenderingModule` | `src/components/RenderingModule.vue` | Control panel |
| `VolumeRendering` | `src/components/VolumeRendering.vue` | Transfer function UI |
| `VolumePresets` | `src/components/VolumePresets.vue` | Preset selector |
| `VolumeProperties` | `src/components/VolumeProperties.vue` | CVR controls |

### Utility Functions

| Function | File | Purpose |
|----------|------|---------|
| `setCinematicLighting` | `src/utils/volumeProperties.ts` | Configure lighting |
| `setCinematicVolumeSampling` | `src/utils/volumeProperties.ts` | Set sample quality |
| `setCinematicVolumeShading` | `src/utils/volumeProperties.ts` | Configure shading |
| `setCinematicVolumeScatter` | `src/utils/volumeProperties.ts` | Enable scattering |
| `setCinematicLocalAmbientOcclusion` | `src/utils/volumeProperties.ts` | Configure LAO |

---

## Extracting Modules for Other Projects

### Minimal Volume Rendering Setup

To extract the core volume rendering for another project:

#### Required Dependencies

```json
{
  "@kitware/vtk.js": "^32.x",
  "vue": "^3.x",
  "pinia": "^3.x"
}
```

#### Essential Files to Copy

1. **CVR Utilities**: `src/utils/volumeProperties.ts`
   - Self-contained functions for cinematic rendering
   - Only depends on VTK.js types

2. **Color Presets**: `src/vtk/ColorMaps.ts` + `MedicalColorPresets.json`
   - Medical imaging color presets
   - Can be used standalone with VTK.js

3. **Volume Representation**: Extract from `VtkBaseVolumeRepresentation.vue`
   - Core volume mapper/actor setup
   - Transfer function application

#### Minimal Example

```typescript
import vtkVolume from '@kitware/vtk.js/Rendering/Core/Volume';
import vtkVolumeMapper from '@kitware/vtk.js/Rendering/Core/VolumeMapper';
import vtkVolumeProperty from '@kitware/vtk.js/Rendering/Core/VolumeProperty';
import vtkRenderer from '@kitware/vtk.js/Rendering/Core/Renderer';
import vtkRenderWindow from '@kitware/vtk.js/Rendering/Core/RenderWindow';
import vtkOpenGLRenderWindow from '@kitware/vtk.js/Rendering/OpenGL/RenderWindow';

import {
  setCinematicLighting,
  setCinematicVolumeSampling,
  setCinematicVolumeShading,
} from './volumeProperties';

function createCinematicVolumeRenderer(container: HTMLElement, imageData: vtkImageData) {
  // Setup render window
  const renderWindow = vtkRenderWindow.newInstance();
  const renderer = vtkRenderer.newInstance({ background: [0, 0, 0] });
  renderWindow.addRenderer(renderer);

  const openGLRenderWindow = vtkOpenGLRenderWindow.newInstance();
  renderWindow.addView(openGLRenderWindow);
  openGLRenderWindow.setContainer(container);

  // Create volume pipeline
  const mapper = vtkVolumeMapper.newInstance();
  const volume = vtkVolume.newInstance();
  const property = vtkVolumeProperty.newInstance();

  volume.setMapper(mapper);
  volume.setProperty(property);
  mapper.setInputData(imageData);
  renderer.addVolume(volume);

  // Apply cinematic settings
  setCinematicLighting({ renderer, volume, lightFollowsCamera: true });
  setCinematicVolumeSampling({ mapper, imageData, quality: 2, useGlobalIllumination: false });
  setCinematicVolumeShading({
    property, imageData,
    ambient: 0.2, diffuse: 0.7, specular: 0.3,
    cvrEnabled: true
  });

  // Render
  renderer.resetCamera();
  renderWindow.render();

  return { renderWindow, renderer, volume, mapper, property };
}
```

### Progressive DICOM Loading

To extract the streaming DICOM loader:

#### Essential Files

1. `src/core/streaming/dicom/dicomParser.ts` - Core DICOM parser
2. `src/core/streaming/dicom/dicomMetaLoader.ts` - Metadata extraction
3. `src/core/streaming/dicom/dicomDataLoader.ts` - Pixel data loading
4. `src/core/streaming/streamingByteReader.ts` - Byte stream utilities
5. `src/core/progressiveImage.ts` - Progressive loading interface

#### Additional Dependencies

```json
{
  "@itk-wasm/dicom": "^7.x",
  "itk-wasm": "^1.x"
}
```

### Transfer Function Editor

To extract the transfer function editing UI:

1. `src/components/VolumeRendering.vue` - Main editor component
2. `src/vtk/PiecewiseWidget/` - Custom VTK.js widget
3. `src/composables/useColoringEffect.ts` - Apply transfer functions
4. `src/vtk/ColorMaps.ts` - Preset management

---

## Performance Considerations

### During Animation
- Reduce sample quality temporarily
- Disable Local Ambient Occlusion
- Skip expensive CVR calculations

### Progressive Loading
- Render partial data as chunks arrive
- Use `mapper.modified()` to trigger re-render
- Lower quality settings during streaming

### Memory Management
- Use `ProgressiveImage.stopLoad()` when views are hidden
- Clear unused images from cache
- Consider image data type (Int16 vs Float32)

---

## Further Reading

- [VTK.js Volume Rendering](https://kitware.github.io/vtk-js/docs/concepts_rendering.html)
- [ITK-WASM Documentation](https://wasm.itk.org/)
- [DICOM Standard](https://www.dicomstandard.org/)
