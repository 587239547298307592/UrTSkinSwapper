# UrTSkinSwapper - User Manual

## Table of Contents
1. [Getting Started](#getting-started)
2. [Understanding the Interface](#understanding-the-interface)
3. [Loading and Managing PK3 Files](#loading-and-managing-pk3-files)
4. [3D Model Preview](#3d-model-preview)
5. [Working with Textures and Shaders](#working-with-textures-and-shaders)
6. [UV Export Guide](#uv-export-guide)
7. [Skin Builder](#skin-builder)
8. [Window Management](#window-management)
9. [Troubleshooting](#troubleshooting)

## Getting Started

### First Launch
1. **Run the Application**: Launch `UrTSkinSwapper.exe` (no installation required)
2. **Initial Setup**: The application will automatically create necessary directories
3. **Library Scan**: Place your Urban Terror PK3 files in the application directory and click the refresh button (🔄) to scan

### What You Need
- **Urban Terror PK3 Files**: These contain the 3D models, textures, and shaders
- **No Installation Required**: The executable is completely self-contained
- **Windows 10/11**: Required operating system

### Directory Structure Created Automatically
```
UrTSkinSwapper/
├── UrTSkinSwapper.exe          # Main executable
├── config/                   # Settings and preferences
├── logs/                     # Debug and application logs
├── cache/                    # Parsed model and shader data
├── exports/                  # UV exports and generated files
└── Your PK3 Files/           # Place zUrT43_006.pk3 etc. here
```

## Understanding the Interface

### Main Window Layout
The main interface is divided into key sections:

#### 1. Skin List (Left Panel)
- **Scrollable list** of all available skins from scanned PK3 files
- **Right-click context menu** on any skin for additional options
- **Visual indicators** for skin status and availability

#### 2. Controls Panel (Right Side)
Contains all the interactive controls:

**Model Selection:**
- **Model (MD3)**: Dropdown to select 3D models (weapons, characters, items)
- **Base texture**: Main texture for the selected model
- **Skin mapping**: Alternative texture mappings for player models
- **Shader**: Shader file for material effects
- **Shader texture (specular/effect)**: Additional effect textures
- **Shader texture 2 (effect/env)**: Secondary effect textures

**Visual Controls:**
- **Scale Slider**: Adjust model size (0.1 to 20.0)
- **RENDER PREVIEW**: Apply current selections to 3D view
- **🔄 Refresh**: Rescan library for new content
- **📋 LIST ALL MODELS & TEXTURES**: Open detailed asset browser
- **MAKE NEW MOD**: Launch Skin Builder for custom PK3 creation

**Bottom Controls:**
- **SAVE**: Save current texture selections as defaults
- **🖥️ Console**: Toggle debug console (exe mode only)
- **EXIT**: Close application

#### 3. Preview Window
- **Real-time 3D rendering** of selected models
- **Mouse controls**: Left-click drag to rotate, scroll to zoom
- **Smart positioning**: Automatically adjusts based on open windows

## Loading and Managing PK3 Files

### Adding Content
1. **Place PK3 Files**: Copy your Urban Terror PK3 files to the application directory
2. **Click Refresh (🔄)**: The application will scan and index all content
3. **Wait for Scan**: Progress is shown during library scanning

### Supported PK3 Files
- **zUrT43_006.pk3**: Standard Urban Terror 4.3 package
- **Custom PK3 files**: Any UrT-compatible PK3 format
- **Multiple PK3s**: Can work with multiple packages simultaneously

### What Gets Scanned
- **MD3 Models**: 3D model files (.md3 extension)
- **Textures**: Image files (.tga, .jpg, .png)
- **Shaders**: Material definition files (.shader extension)
- **Skin Files**: Player model texture mappings (.skin extension)

### Library Management
- **Automatic Detection**: Content is automatically categorized and organized
- **Cross-PK3 Lookup**: Find assets across multiple PK3 files
- **Cache System**: Fast loading with intelligent caching

## 3D Model Preview

### Loading Models
1. **Select Model**: Choose from the "Model (MD3)" dropdown
2. **Render Preview**: Click "RENDER PREVIEW" to load the 3D model
3. **Real-time Updates**: Changes to textures/shaders appear immediately

### Preview Controls
- **Rotate**: Left-click and drag in preview window
- **Zoom**: Mouse scroll wheel or trackpad gesture
- **Pan**: Right-click and drag (if supported)
- **Reset View**: Double-click to reset camera position

### Model Information Displayed
- **Surface Count**: Number of mesh surfaces in the model
- **Texture Resolution**: Original texture dimensions
- **Shader Effects**: Real-time material rendering
- **Lighting**: Dynamic lighting based on shader definitions

### Supported Model Features
- **MD3 Format**: Quake III model format with full support
- **Multi-surface Models**: Complex models with multiple mesh surfaces
- **Texture Mapping**: Automatic UV coordinate application
- **Shader Integration**: Real-time material effects

## Working with Textures and Shaders

### Texture Selection
1. **Base Texture**: Main diffuse texture for the model
2. **Shader Textures**: Specular maps, environment maps, effect textures
3. **Skin Mappings**: Alternative textures for player models (head, upper, lower)
4. **Live Preview**: Texture changes appear immediately in 3D view

### Shader System
The application supports the complete Quake III shader system:

**Supported Shader Stages:**
- **Surface Maps**: Basic texture application
- **Light Maps**: Dynamic lighting integration
- **Environment Maps**: Reflections and environmental effects
- **Bump Maps**: Normal mapping and surface detail
- **Animated Textures**: Frame-based texture animation
- **Scrolling Effects**: UV coordinate animation
- **Transparency**: Alpha blending and masking

**Shader Effects Available:**
- **Blend Modes**: Replace, Add, Filter, Blend
- **RGB Generation**: Vertex lighting, environment mapping
- **Alpha Functions**: Vertex alpha, constant alpha
- **Texture Coordinate Generation**: Base, lightmap, environment

### Texture Formats Supported
- **TGA**: Truevision TGA (primary format)
- **JPG**: JPEG images for compatibility
- **PNG**: Portable Network Graphics
- **DDS**: DirectDraw Surface (limited support)

## UV Export Guide

### Exporting UV Maps
UV export allows you to extract texture coordinates for editing in external software:

#### Method 1: Right-Click Export
1. **Right-click** on any skin in the main list
2. **Context Menu**: Select "Export UV Map for [surface name]"
3. **Choose Location**: Save the UV map as PNG file

#### Method 2: Surface Selection in Preview
1. **Load a model** with multiple surfaces
2. **Click on surface** directly in the 3D preview
3. **Export UV**: Use the context menu or export option

### Understanding Surface Selection
The application handles complex surface naming:

**Normal Surfaces:**
- Named surfaces are exported by their exact name
- Example: `models/weapons/v_machete.tga`

**Numbered Surfaces:**
- Surfaces with numeric suffixes (surface_0, surface_1, etc.)
- Export by surface number or by clicking in 3D view

**Same-Name Surfaces (Advanced):**
- When all surfaces have identical names, the app uses index-based access
- Exported as `surface_0`, `surface_1`, etc. based on position

### UV Export Features
- **High Precision**: 32-bit floating point UV coordinates
- **Multiple Formats**: PNG (raster), SVG (vector), PDF (documentation)
- **Island Detection**: Automatic separation of UV islands
- **Scale Information**: Original texture dimensions included
- **Overlap Warning**: Alerts for overlapping UV coordinates

### Using Exported UV Maps
1. **Import into Software**: Load PNG/SVG into Photoshop, GIMP, or other editors
2. **Edit Textures**: Modify the texture using UV layout as guide
3. **Save Changes**: Export as TGA for use in UrTSkinSwapper
4. **Reload in App**: Refresh and select the modified texture

## Skin Builder

### Creating Custom Mods
The Skin Builder allows you to create new PK3 files by combining assets:

1. **Launch Skin Builder**: Click "MAKE NEW MOD" in main interface
2. **Asset Selection**: Choose models, textures, and shaders from different sources
3. **Combine Parts**: Mix and match assets from multiple PK3 files
4. **Build PK3**: Generate a new mod package

### Builder Features
- **Multi-source Assets**: Combine items from different PK3 files
- **Part Selection**: Choose specific components (head, upper, lower for player models)
- **Texture Assignment**: Map textures to specific model surfaces
- **Shader Integration**: Apply material effects to custom combinations
- **Preview Changes**: Real-time preview of your custom build

### Building Process
1. **Select Base Model**: Choose the primary 3D model
2. **Add Textures**: Assign textures from any scanned PK3
3. **Configure Shaders**: Set up material effects and properties
4. **Export PK3**: Generate the final mod package

### Advanced Builder Options
- **Scale Adjustment**: Modify model scale for different uses
- **Part Combination**: Merge multiple models into one
- **Texture Swapping**: Replace textures while keeping model structure
- **Shader Customization**: Create custom material effects

## Window Management

The application features intelligent multi-window management:

### Window Types
1. **Main Window**: Primary interface with controls and skin list
2. **Texture Window**: Detailed texture selection and editing tools
3. **Build Window**: Skin Builder interface
4. **Preview Window**: Dedicated 3D model view (detachable)

### Smart Layout Behavior

**Multiple Windows Open:**
- Windows automatically resize to share available space
- Preview window takes remaining space after other windows
- Layout maintains proportional relationships

**Single Window Scenarios:**
- When only one window is open, preview expands to full space
- Minimizing the only window → preview expands to fill space
- Unminimizing → preview automatically narrows to make room

**Intelligent Window Restoration:**
- When closing a window, checks for minimized windows first
- Restores minimized windows before expanding preview
- Prevents unnecessary layout changes

### Window Controls
- **Minimize**: Click minimize button or use window menu
- **Restore**: Click taskbar icon or use Alt+Tab
- **Close**: Close button or Alt+F4
- **Resize**: Drag window edges or use maximize button
- **Position Memory**: Window positions saved between sessions

### Layout Examples
- **Two Windows**: Main 25% height, Preview 75% height
- **Three Windows**: Main 25%, Preview 37.5%, Texture 37.5%
- **Single Window**: Preview takes full available space

## Troubleshooting

### Common Issues and Solutions

#### Models Don't Load
**Symptoms**: Model dropdown empty or preview not working
**Solutions**:
1. **Check PK3 Files**: Ensure UrT PK3 files are in application directory
2. **Click Refresh (🔄)**: Rescan the library
3. **Check Logs**: Look at `logs/urt_debug_log.txt` for scan errors

#### Textures Appear Missing
**Symptoms**: Models show up as white or default gray
**Solutions**:
1. **Verify Texture Paths**: Check that texture files exist in PK3
2. **Check Shader Definitions**: Ensure shader paths match texture locations
3. **Rescan Library**: Click refresh to update texture cache

#### Performance Issues
**Symptoms**: Slow loading, laggy preview, high memory usage
**Solutions**:
1. **Close Other Applications**: Free up system resources
2. **Reduce Model Complexity**: Use simpler models for testing
3. **Check Cache Size**: Delete cache folder if too large
4. **Update Graphics Drivers**: Ensure GPU drivers are current

#### Window Management Problems
**Symptoms**: Windows not positioning correctly, preview not resizing
**Solutions**:
1. **Restart Application**: Reset window layout system
2. **Delete Layout Config**: Remove `config/layout.json` to reset positions
3. **Check Debug Logs**: Look for window management error messages

### Debug Information

#### Log Files
- **Main Log**: `logs/urt_debug_log.txt` - Detailed application logging
- **Performance Log**: `logs/performance_log.txt` - Timing and performance data

#### Debug Levels
The application uses debug logging for troubleshooting:
- Asset scanning and caching operations
- Model loading and rendering processes
- Window management events
- UV export operations

#### Getting Help
1. **Check Logs First**: Most issues are logged with detailed error messages
2. **Note the Context**: What were you doing when the issue occurred?
3. **Provide Specifics**: Include model names, texture paths, and error messages

### Performance Optimization

#### Cache Management
- **Automatic Caching**: Models and textures are cached for fast loading
- **Cache Size Monitoring**: Large cache can slow down the application
- **Manual Cache Clear**: Delete cache folder if performance degrades

#### System Requirements
- **Minimum**: 4GB RAM, 2GB VRAM, Windows 10
- **Recommended**: 8GB+ RAM, 4GB+ VRAM, Windows 11, SSD storage
- **GPU**: DirectX 11 or OpenGL 4.0+ compatible graphics card

---

## Quick Reference

### Keyboard Shortcuts
- **Ctrl+O**: Open file dialog
- **Ctrl+S**: Save current settings
- **F5**: Refresh library
- **Escape**: Cancel current operation
- **Alt+F4**: Exit application

### File Locations
- **PK3 Files**: Application root directory
- **Exports**: `exports/` folder
- **Logs**: `logs/` folder
- **Cache**: `cache/` folder
- **Config**: `config/` folder

### Supported Formats
- **Models**: MD3 (Quake III format)
- **Textures**: TGA, JPG, PNG, DDS
- **Archives**: PK3 (Quake III package)
- **Exports**: UV maps (PNG, SVG, PDF), Custom PK3 files

---

**Version**: Latest build with comprehensive window management and UV export
**Last Updated**: 2026-04-27

For technical support, include debug logs and specific reproduction steps when reporting issues.
