# Contributing to Staccade

> Help make meditation more accessible through open source visual tools 🧘

Thank you for your interest in contributing to Staccade! This document provides guidelines for contributing to our meditation tool that uses optical illusions and the Troxler effect.

## 🎯 Ways to Contribute

### 🎨 **Visual Patterns**
- **New optical illusions** for meditation anchoring
- **Enhanced existing patterns** with better parameters
- **Category expansion** - new meditation pattern types
- **Mobile optimization** for touch interfaces

### 🔊 **Audio Enhancements**  
- **Nature soundscapes** (rain, ocean, forest)
- **Guided breathing audio** with configurable rhythms
- **Binaural beat improvements** with frequency research
- **Audio visualization** sync with visual patterns

### 🔧 **Technical Improvements**
- **Performance optimization** for canvas rendering
- **Accessibility features** (screen readers, high contrast)
- **Browser extension development** using the Staccade API
- **PWA features** for offline use

### 📚 **Documentation**
- **Pattern explanations** with scientific background
- **Meditation guides** for different techniques
- **API examples** for browser extension developers
- **Translation** into other languages

## 🚀 Getting Started

### Prerequisites
- Basic understanding of HTML5 Canvas API
- Familiarity with meditation practices (helpful but not required)
- Knowledge of JavaScript for interactive features

### Development Setup

1. **Fork and clone the repository**
   ```bash
   git clone https://github.com/yourusername/staccade.git
   cd staccade
   ```

2. **Open the application**
   ```bash
   # No build step required - pure HTML/CSS/JS
   open staccade-v1.html
   
   # Or serve locally for CORS compliance
   python3 -m http.server 8000
   # Visit http://localhost:8000/staccade-v1.html
   ```

3. **Test your changes**
   - Try all 4 meditation categories (Focus/Flow/Deep/Explore)
   - Test the browser API: `Staccade.session.start()` in console
   - Verify responsive design on mobile

## 🎨 Adding New Patterns

### Pattern Development Process

1. **Research the illusion** - understand the perceptual mechanism
2. **Design for meditation** - consider attention and distraction
3. **Implement the rendering function**
4. **Add to pattern categories** 
5. **Test effectiveness** with actual meditation practice

### Pattern Function Template

```javascript
function drawYourPattern(cx, cy, intensity, scheme, time) {
    const colors = getColors(scheme);
    const fadeSpeed = parseFloat(document.getElementById('fadeSpeed').value);
    
    // Your illusion rendering code here
    // - Use cx, cy as center coordinates
    // - Scale effects by intensity (0-1.5 range)
    // - Animate using time parameter
    // - Apply colors from scheme
    
    // Example: Simple pulsing circle
    const pulse = Math.sin(time / fadeSpeed * Math.PI) * 0.5 + 0.5;
    const radius = 100 * (1 + pulse * intensity * 0.3);
    
    ctx.fillStyle = colors[0] + Math.floor(intensity * pulse * 255).toString(16).padStart(2, '0');
    ctx.beginPath();
    ctx.arc(cx, cy, radius, 0, Math.PI * 2);
    ctx.fill();
}
```

### Integration Steps

1. **Add the function** to the JavaScript section
2. **Add the case** in `drawPattern()` switch statement
3. **Add to pattern categories** with friendly name
4. **Add to HTML select** with appropriate category
5. **Test thoroughly** across different intensities

### Pattern Guidelines

- **Meditation-focused**: Patterns should aid concentration, not distract
- **Peripheral emphasis**: Most effects should occur away from center fixation
- **Intensity scaling**: Higher intensity = stronger effect, not more complex
- **Performance**: Maintain 60fps on average hardware
- **Accessibility**: Consider photosensitive epilepsy warnings

## 🔌 Browser Extension Development

### Using the Staccade API

The `window.Staccade` object provides complete programmatic control:

```javascript
// Example: Productivity Pomodoro Integration
async function focusSession() {
    await Staccade.patterns.setCategory('focus');
    await Staccade.session.setDuration(25); // 25 minute pomodoro
    await Staccade.session.start();
    
    // Listen for session completion
    Staccade.on('session-stopped', () => {
        console.log('Pomodoro complete! Take a break.');
    });
}

// Example: Therapy Application Integration
function startRelaxationSession() {
    Staccade.patterns.setCategory('deep');
    Staccade.session.setIntensity(30); // Gentle intensity
    Staccade.ui.enterMinimal(); // Distraction-free
    Staccade.session.start();
}
```

### API Event System

```javascript
// Available events:
Staccade.on('session-started', (data) => { /* session began */ });
Staccade.on('session-stopped', (data) => { /* session ended */ });
Staccade.on('pattern-changed', (data) => { /* pattern switched */ });
Staccade.on('intensity-changed', (data) => { /* intensity adjusted */ });
Staccade.on('minimal-entered', () => { /* entered minimal mode */ });
Staccade.on('minimal-exited', () => { /* exited minimal mode */ });
```

## 📝 Code Style Guidelines

### JavaScript
- **Use const/let** instead of var
- **Arrow functions** for callbacks
- **Template literals** for string interpolation
- **Descriptive names**: `drawBreathingDots()` not `drawBD()`

### CSS
- **Mobile-first** responsive design
- **CSS custom properties** for theming
- **Semantic class names**: `.meditation-preset` not `.btn-blue`
- **Performance-conscious** transforms over position changes

### HTML
- **Semantic elements**: `<main>`, `<section>`, `<article>`
- **Accessibility attributes**: ARIA labels where needed
- **Progressive enhancement**: Core features work without JavaScript

## 🧪 Testing Guidelines

### Manual Testing Checklist
- [ ] All patterns render correctly at different intensities
- [ ] Responsive design works on mobile/tablet
- [ ] Keyboard shortcuts function properly
- [ ] Audio controls adjust volume correctly
- [ ] Session timer counts down accurately
- [ ] Minimal mode hides all UI elements
- [ ] Browser API methods return expected values

### Performance Testing
- [ ] 60fps maintained during pattern animation
- [ ] Memory usage stays stable during long sessions
- [ ] Canvas operations don't cause jank
- [ ] Audio doesn't click or pop when adjusting

### Accessibility Testing  
- [ ] High contrast mode readable
- [ ] Keyboard navigation works throughout
- [ ] Screen reader announces important state changes
- [ ] Photosensitive warning visible and clear

## 📚 Documentation Standards

### Function Documentation
```javascript
/**
 * Draws the peripheral drift illusion pattern
 * Creates apparent motion in peripheral vision while maintaining central fixation
 * 
 * @param {number} cx - Center X coordinate
 * @param {number} cy - Center Y coordinate  
 * @param {number} intensity - Effect strength (0-1.5)
 * @param {string} scheme - Color scheme name ('blue', 'purple', etc.)
 * @param {number} time - Current timestamp for animation
 */
function drawPeripheralDrift(cx, cy, intensity, scheme, time) {
    // Implementation...
}
```

### README Updates
When adding features, update:
- Feature list in main README
- API documentation with examples
- Meditation category descriptions
- Safety warnings if applicable

## 🎋 Meditation Pattern Categories

When adding patterns, consider which category serves the meditation goal:

### 🎯 **FOCUS Patterns**
- **Purpose**: Build concentration and attention stability
- **Characteristics**: High contrast, stable reference points, minimal animation
- **Examples**: Grids, rings, afterimage training

### 🌊 **FLOW Patterns** 
- **Purpose**: Synchronize with natural attention rhythms
- **Characteristics**: Gentle movement, rhythmic changes, flowing motion
- **Examples**: Drifting elements, wave patterns, breathing rhythms

### 🧘 **DEEP Patterns**
- **Purpose**: Ego dissolution and expanded awareness states  
- **Characteristics**: Fading elements, disappearing references, minimal stimulation
- **Examples**: Vanishing dots, breath synchronization, minimal forms

### 🔮 **EXPLORE Patterns**
- **Purpose**: Question reality and investigate perception
- **Characteristics**: Reality-bending illusions, impossible objects, paradoxes
- **Examples**: Necker cubes, impossible triangles, size distortions

## 📋 Pull Request Process

1. **Fork** the repository and create a feature branch
2. **Make changes** following the guidelines above
3. **Test thoroughly** on multiple devices and browsers
4. **Update documentation** including README if needed
5. **Submit PR** with clear description of changes and testing done

### PR Template
```markdown
## Description
Brief description of changes and motivation.

## Type of Change
- [ ] New meditation pattern
- [ ] Bug fix  
- [ ] Feature enhancement
- [ ] Documentation update

## Testing Done
- [ ] Manual testing on desktop
- [ ] Mobile/tablet testing
- [ ] API functionality verified
- [ ] Performance impact measured

## Screenshots
Include screenshots for visual changes.

## Additional Context
Any other relevant information.
```

## 🤝 Community Guidelines

### Code of Conduct
- **Be respectful** to all contributors regardless of experience level
- **Provide constructive feedback** in code reviews
- **Help newcomers** get started with their first contributions
- **Focus on the work** not the person when discussing changes

### Communication
- **Use issues** for bug reports and feature requests
- **Join discussions** about meditation applications and user experience
- **Share research** on optical illusions and perceptual phenomena
- **Respect privacy** - never request personal meditation experiences

## 🏅 Recognition

Contributors will be acknowledged in:
- **README.md** contributors section
- **Release notes** for significant contributions  
- **Documentation** authorship where applicable

## 📞 Getting Help

- **Questions**: Open a GitHub issue with the `question` label
- **Bugs**: Use the issue template for bug reports
- **Feature ideas**: Start a discussion in GitHub Discussions
- **Code review**: Tag maintainers in your PR

---

**Thank you for helping make meditation more accessible! 🧘✨**