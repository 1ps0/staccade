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
- **Complete HTML document**: Embedded CSS and JavaScript (~2000+ lines)
- **CSS Section**: Dual-panel layout, floating controls, session states, animations
- **JavaScript Section**: Meditation session logic + browser extension API

### UI Layout & Session States
- **Left Sidebar** (`.sidebar`): Meditation controls - open by default
  - Organized presets by meditation type (Focus/Flow/Deep/Explore)
  - Pattern selection grouped by purpose with friendly names
  - Minimal Mode button for distraction-free practice
- **Right Info Panel** (`.info-panel`): Instructions and information - closed by default
- **Floating Micro-Controls**: Appear during active sessions
  - Intensity wheel with scroll control
  - Pattern cycling within category
  - Minimal mode toggle
- **Session Overlay**: Full-screen minimal mode with breathing indicator
- **Session States**: `idle` → `active` → `minimal` → back to `idle`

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
- **20 Meditation Patterns** organized by purpose (Focus/Flow/Deep/Explore)
- **Session-Aware Interface**: UI adapts to meditation state
- **Enhanced Keyboard Shortcuts**: Space (start/stop), Escape (minimal mode), Right arrow (next pattern)
- **Floating Controls**: Minimal interface during active sessions

## Browser Extension API (`window.Staccade`)

Complete programmatic control interface for external tools:

```javascript
// Session control
Staccade.session.start()              // Begin meditation
Staccade.session.setIntensity(75)     // 0-150 range
Staccade.session.setPattern('grid')   // Change pattern
Staccade.session.isRunning()          // Check state

// Pattern management  
Staccade.patterns.categories()        // ['focus', 'flow', 'deep', 'explore']
Staccade.patterns.setCategory('flow') // Switch meditation type
Staccade.patterns.next()              // Cycle within category

// UI states
Staccade.ui.enterMinimal()            // Distraction-free mode
Staccade.ui.getState()                // 'idle'|'active'|'minimal'

// Events & Settings
Staccade.on('session-started', callback)
Staccade.settings.export()            // For backup/sync
```

## Pattern Categories

- **🎯 FOCUS**: Sharp attention (Grid, Rings, Color Flash)
- **🌊 FLOW**: Movement patterns (Motion Flow, Wave Patterns, Depth Flow) 
- **🧘 DEEP**: Dissolution states (Breath Sync, Vanishing Points, Fading Dots)
- **🔮 EXPLORE**: Reality bending (Motion Pulse, Edge Play, Size Shift, etc.)

## Design Specification

Refer to `troxler-meditation-tool-design.md` for detailed specifications on:
- Visual patterns and Troxler effect implementation
- Audio component specifications  
- User experience flow
- Safety considerations

## Important Considerations

- **Meditation-Focused**: Choice architecture reduces decision fatigue
- **Flow State Protection**: Minimal UI disruption during practice
- **Browser Extension Ready**: Clean API for external control
- **Session Progression**: UI adapts from setup → active → minimal modes
- **Performance**: 20 patterns with canvas optimization for smooth 60fps
- **Safety**: Photosensitive epilepsy warnings and intensity controls