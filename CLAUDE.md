# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Staccade is a single-page HTML meditation application that uses the Troxler effect to induce meditative states. The entire application is self-contained in `staccade-v1.html` with no external dependencies.

## Development Commands

This is a pure HTML/CSS/JavaScript application with no build system:

- **Run locally**: Open `staccade-v1.html` directly in a browser
- **Development server** (if Python available): `python3 -m http.server 8000`
- **No build/compile step required**
- **No tests currently implemented**
- **No linting/formatting tools configured**

## Architecture

### Single-File Application Structure (`staccade-v1.html`)
- **Lines 1-470+**: Complete HTML document with embedded CSS and JavaScript
- **CSS Section**: Styles for dual-panel layout, animations, responsive design
- **JavaScript Section**: Application logic for meditation sessions

### UI Layout
- **Left Sidebar** (`.sidebar`): Controls panel - open by default, toggleable
  - Contains presets, visual settings, audio settings, session controls
  - Top padding to accommodate menu button
- **Right Info Panel** (`.info-panel`): Instructions and information - closed by default
  - About section, instructions, tips, keyboard shortcuts
- **Toggle Buttons**: Fixed position buttons for each panel
  - Menu toggle (left): Hamburger/X icon animation
  - Info toggle (right): Information icon

### Core Technologies
- **Graphics**: HTML5 Canvas API for pattern rendering (rings, dots, mandala, spiral)
- **Audio**: Web Audio API for noise generation (brown/pink/white) and binaural beats
- **State**: Vanilla JavaScript with no frameworks
- **Storage**: localStorage for user preferences

### Key Functional Areas

**Visual System** (`drawPattern()` function):
- Renders Troxler effect patterns on canvas
- Supports multiple pattern types with configurable parameters
- Uses requestAnimationFrame for smooth 60fps rendering

**Audio System** (`initAudio()` function):
- Generates brown, pink, and white noise using Web Audio API
- No external audio files - all sounds generated programmatically
- Volume and noise type controls

**Session Management** (`startSession()` function):
- Timer functionality for meditation sessions
- Preset configurations for different meditation types
- Auto-pause and completion handling

**User Controls**:
- Dual-panel interface with independent toggles
- Keyboard shortcuts (spacebar for play/pause, escape for menu)
- Responsive design with mobile support

## Design Specification

Refer to `troxler-meditation-tool-design.md` for detailed specifications on:
- Visual patterns and Troxler effect implementation
- Audio component specifications
- User experience flow
- Safety considerations

## Important Considerations

- The application uses visual effects that may trigger photosensitive epilepsy
- Canvas rendering performance varies by device - test on target hardware
- Web Audio API requires user interaction to start (browser security)
- All features must work without server-side components
- Menu button z-index layering ensures it stays accessible above panels