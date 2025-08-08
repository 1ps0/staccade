# Troxler Meditation Tool - Design Document

## Core Concept

A single-page HTML application that uses the Troxler effect combined with controlled saccadic eye movements to induce a meditative state. The tool creates visual stimuli that fade from peripheral awareness while maintaining central focus, naturally drawing attention inward.

## Understanding the Troxler Effect

The Troxler effect occurs when fixating on a single point causes peripheral visual stimuli to fade or disappear entirely. This happens because:
- Neurons adapt to unchanging stimuli and reduce their response rate
- The brain "fills in" the periphery with surrounding information
- Microsaccades (tiny eye movements) normally refresh the image, but focused fixation reduces these

**Meditation Application**: By intentionally triggering this effect, we can:
- Create a natural narrowing of attention
- Reduce visual noise and distraction
- Induce a trance-like state conducive to meditation
- Use the fading/reappearing cycle as a breathing or awareness anchor

## Visual Components

### Primary Troxler Elements

1. **Central Fixation Point**
   - Small, high-contrast dot or symbol
   - Subtle pulsing synchronized with breathing guides (4-7-8 pattern option)
   - Color options: white, soft blue, amber
   - Size: 5-15px adjustable

2. **Peripheral Fade Patterns**
   - **Gradient Rings**: Soft colored circles at 30-70% opacity
   - **Dot Arrays**: Grid of low-contrast dots that fade sequentially
   - **Mandala Patterns**: Geometric shapes with varying opacity zones
   - **Cloud Forms**: Organic, blob-like shapes with gaussian blur
   - Each pattern positioned 5-20 degrees from central vision

3. **Saccadic Guide Elements**
   - **Orbit Trackers**: Points that slowly orbit the center, encouraging controlled eye movement
   - **Breathing Path**: Visual guide that expands/contracts with breath timing
   - **Figure-8 Pattern**: Infinity symbol trace for smooth saccadic flow
   - **Triangle Jumps**: Three-point saccadic exercise pattern

### Secondary Visual Effects

1. **Chromatic Adaptation Layers**
   - Subtle color afterimages using complementary colors
   - Slow hue rotation in peripheral elements
   - Binocular rivalry patterns (different patterns for each eye area)

2. **Motion Aftereffects**
   - Waterfall illusion spirals in background
   - Expanding/contracting rings
   - Rotation aftereffect inducers

3. **Stereoscopic Depth Cues** (speculation)
   - Parallax scrolling of multiple layers
   - Convergence/divergence exercises
   - Magic Eye-style autostereograms (might be too stimulating)

## Audio Components

### Brown Noise Variants
- **Pure Brown Noise**: -6dB/octave rolloff, deep rumbling quality
- **Filtered Brown**: High-pass filtered at 80Hz to reduce muddiness
- **Modulated Brown**: Subtle volume oscillation at 0.1Hz (6 breaths/minute)

### Pink Noise Options
- **Standard Pink**: -3dB/octave, balanced frequency spectrum
- **Nature Pink**: Pink noise with occasional nature sounds mixed in
- **Binaural Pink**: Different frequencies L/R for hemispheric synchronization

### White Noise Selections
- **Soft White**: Low-passed at 8kHz to reduce harshness
- **Rain White**: White noise sculpted to sound like rainfall
- **Ocean White**: Shaped with wave-like amplitude modulation

### Binaural Beats (speculation on effectiveness)
- **Theta Range** (4-7Hz): Deep meditation, REM sleep
- **Alpha Range** (8-12Hz): Relaxation, flow states
- **Delta Range** (0.5-4Hz): Deep sleep, healing
- Carrier frequency: 200-500Hz adjustable

### Natural Sounds
- **Heartbeat**: 60-80 BPM, adjustable to user's resting rate
- **Breathing Guide**: Inhale/exhale sounds at configured rhythm
- **Tibetan Bowls**: Periodic chimes for attention anchoring
- **Water Sounds**: Brook, rain, ocean waves

## Configuration Panel

### Visual Settings
- **Effect Intensity**: 0-100% (opacity/contrast of peripheral elements)
- **Fade Speed**: 0.5-10 seconds
- **Pattern Complexity**: Simple/Medium/Complex
- **Color Scheme**: Monochrome/Warm/Cool/Custom
- **Saccade Speed**: Slow/Medium/Fast/Off
- **Background**: Black/Dark Gray/Deep Blue/Custom

### Audio Settings
- **Noise Type**: Dropdown selection
- **Volume**: 0-100%
- **Binaural Beat**: On/Off with frequency selector
- **Mix Layers**: Enable multiple simultaneous audio sources
- **Fade In/Out**: Gradual audio transitions

### Timing Settings
- **Session Duration**: 5/10/15/20/30/60 minutes
- **Breathing Pattern**: 4-4-4, 4-7-8, 5-5-5, Custom
- **Transition Intervals**: How often patterns change
- **Auto-progression**: Gradually increase effect intensity

### Accessibility
- **Photosensitivity Mode**: Reduces flash/flicker
- **Motion Sensitivity**: Limits rapid movements
- **High Contrast Mode**: For users with low vision
- **Keyboard Navigation**: Full keyboard control

## Technical Implementation

### Libraries/APIs
- **Web Audio API**: For noise generation and binaural beats
- **Canvas API**: For complex visual rendering
- **CSS Animations**: For smooth, GPU-accelerated effects
- **RequestAnimationFrame**: For smooth 60fps animations

### Performance Considerations
- Use CSS transforms over position changes
- Implement visibility culling for off-screen elements
- Lazy-load audio samples
- Use Web Workers for complex calculations (speculation)

### Storage
- LocalStorage for user preferences
- IndexedDB for custom presets (speculation on necessity)
- No external dependencies for offline use

## User Experience Flow

1. **Welcome Screen**
   - Brief explanation of Troxler effect
   - Safety warnings (epilepsy, driving)
   - Quick setup wizard

2. **Main Interface**
   - Fullscreen option prominent
   - Minimal UI that fades after 3 seconds
   - Spacebar to pause/resume
   - Escape to show controls

3. **Session End**
   - Gentle transition out
   - Optional session notes
   - Statistics (time focused, stability)

## Presets

1. **Quick Focus** (5 min)
   - High contrast Troxler rings
   - Pink noise
   - Fast fade cycle

2. **Deep Meditation** (20 min)
   - Subtle mandala patterns
   - Brown noise + theta binaural
   - Slow breathing guide

3. **Sleep Induction** (30 min)
   - Gradually dimming patterns
   - Delta binaural beats
   - Auto-fade to black

4. **Energy Reset** (10 min)
   - Dynamic saccadic patterns
   - Alpha binaural
   - Nature sounds

5. **Custom Preset Slots** (3-5 saved configurations)

## Safety Considerations

- Photosensitive epilepsy warning
- Not for use while driving or operating machinery
- Recommended viewing distance indicator
- Break reminders for sessions >20 minutes
- Gradual intensity increases to prevent jarring transitions

## Future Enhancements (speculation)

- **Biometric Integration**: Heart rate variability feedback
- **EEG Feedback**: Real-time brainwave monitoring
- **Multi-user Sessions**: Synchronized group meditation
- **VR Mode**: Immersive 3D Troxler environments
- **AI Adaptation**: Patterns that learn optimal settings per user

## Color Psychology Notes

- **Blue**: Calming, reduces heart rate
- **Green**: Balance, reduces eye strain
- **Purple**: Spiritual, creative states
- **Orange/Amber**: Warm, comforting, good for evening
- **Red**: Avoid except for specific energy work