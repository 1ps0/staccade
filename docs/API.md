# Staccade Browser Extension API

> Complete documentation for the `window.Staccade` interface

The Staccade API provides full programmatic control over the meditation application, enabling browser extensions, productivity tools, and external applications to integrate seamlessly.

## 🚀 Quick Start

```javascript
// Check if Staccade is available
if (typeof window.Staccade !== 'undefined') {
    // Start a focus session
    Staccade.patterns.setCategory('focus');
    Staccade.session.setIntensity(75);
    Staccade.session.start();
    
    // Listen for completion
    Staccade.on('session-stopped', () => {
        console.log('Meditation session completed!');
    });
}
```

## 📋 API Reference

### Session Control (`Staccade.session`)

#### `session.start()`
Begins a meditation session with current settings.
- **Returns**: `boolean` - `true` if session started successfully
- **Side effects**: Shows floating controls, begins pattern animation

```javascript
Staccade.session.start(); // → true
```

#### `session.stop()`  
Ends the current meditation session.
- **Returns**: `boolean` - `true` if session stopped successfully
- **Side effects**: Hides floating controls, stops animation

```javascript
Staccade.session.stop(); // → true
```

#### `session.pause()`
Pauses the current session (alias for `stop()`).
- **Returns**: `boolean` - `true` if paused
- **Use case**: Temporary interruptions

```javascript
Staccade.session.pause(); // → true
```

#### `session.resume()`
Resumes a paused session (alias for `start()`).
- **Returns**: `boolean` - `true` if resumed
- **Use case**: Continuing after pause

```javascript
Staccade.session.resume(); // → true
```

#### `session.isRunning()`
Checks if a meditation session is currently active.
- **Returns**: `boolean` - Current session state

```javascript
Staccade.session.isRunning(); // → false
```

#### `session.setIntensity(value)`
Adjusts the visual effect intensity.
- **Parameters**: `value` (number) - Intensity from 0 to 150
- **Returns**: `number` - Actual intensity value set (clamped to range)
- **Side effects**: Updates intensity slider and visual effects

```javascript
Staccade.session.setIntensity(75);  // → 75
Staccade.session.setIntensity(200); // → 150 (clamped)
```

#### `session.getIntensity()`
Gets current visual effect intensity.
- **Returns**: `number` - Current intensity (0-150)

```javascript
Staccade.session.getIntensity(); // → 75
```

#### `session.setDuration(minutes)`
Sets session duration in minutes.
- **Parameters**: `minutes` (number) - Duration in minutes, 0 for unlimited
- **Returns**: `number` - Duration value set

```javascript
Staccade.session.setDuration(20); // → 20 (20 minutes)
Staccade.session.setDuration(0);  // → 0 (unlimited)
```

#### `session.getDuration()`
Gets current session duration setting.
- **Returns**: `number` - Duration in minutes, 0 for unlimited

```javascript
Staccade.session.getDuration(); // → 20
```

#### `session.setPattern(name)`
Changes the active meditation pattern.
- **Parameters**: `name` (string) - Pattern identifier
- **Returns**: `boolean` - `true` if pattern exists and was set
- **Side effects**: If session running, immediately switches pattern

```javascript
Staccade.session.setPattern('breathingdots'); // → true
Staccade.session.setPattern('invalid');       // → false
```

#### `session.getPattern()`
Gets the currently active pattern name.
- **Returns**: `string` - Current pattern identifier

```javascript
Staccade.session.getPattern(); // → 'breathingdots'
```

### Pattern Management (`Staccade.patterns`)

#### `patterns.list()`
Returns all available pattern identifiers.
- **Returns**: `string[]` - Array of pattern names

```javascript
Staccade.patterns.list();
// → ['grid', 'rings', 'afterimage', 'drift', 'moire', ...]
```

#### `patterns.categories()`  
Returns all meditation category names.
- **Returns**: `string[]` - Array of category names

```javascript
Staccade.patterns.categories();
// → ['focus', 'flow', 'deep', 'explore']
```

#### `patterns.inCategory(category)`
Returns patterns belonging to a specific category.
- **Parameters**: `category` (string) - Category name  
- **Returns**: `string[]` - Array of pattern names in that category

```javascript
Staccade.patterns.inCategory('focus');
// → ['grid', 'rings', 'afterimage']

Staccade.patterns.inCategory('deep');  
// → ['breathingdots', 'lilac', 'dots']
```

#### `patterns.current()`
Gets the currently selected pattern.
- **Returns**: `string` - Current pattern identifier

```javascript
Staccade.patterns.current(); // → 'breathingdots'
```

#### `patterns.setCategory(category)`
Switches to a meditation category and applies its default preset.
- **Parameters**: `category` (string) - Category name ('focus', 'flow', 'deep', 'explore')
- **Returns**: `boolean` - `true` if category exists and was set
- **Side effects**: Changes pattern, intensity, colors, audio, and duration

```javascript
Staccade.patterns.setCategory('flow'); // → true
// Sets pattern to 'drift', purple colors, moderate intensity, etc.
```

#### `patterns.next()`
Cycles to the next pattern within the current category.
- **Returns**: `string` - New pattern name
- **Side effects**: Changes active pattern, triggers 'pattern-changed' event

```javascript
// If current category is 'focus' with pattern 'grid'
Staccade.patterns.next(); // → 'rings'
Staccade.patterns.next(); // → 'afterimage' 
Staccade.patterns.next(); // → 'grid' (cycles back)
```

### UI Control (`Staccade.ui`)

#### `ui.enterMinimal()`
Enters distraction-free minimal mode (only works during active session).
- **Returns**: `boolean` - `true` if minimal mode entered successfully
- **Side effects**: Hides all UI, shows session overlay with breathing indicator

```javascript
// Only works during active session
Staccade.session.start();
Staccade.ui.enterMinimal(); // → true
```

#### `ui.exitMinimal()`
Exits minimal mode and returns to normal session UI.
- **Returns**: `boolean` - `true` if successfully exited minimal mode
- **Side effects**: Shows floating controls, hides session overlay

```javascript
Staccade.ui.exitMinimal(); // → true
```

#### `ui.isMinimal()`
Checks if currently in minimal mode.
- **Returns**: `boolean` - Minimal mode state

```javascript
Staccade.ui.isMinimal(); // → false
```

#### `ui.getState()`
Gets current UI state.
- **Returns**: `string` - One of: 'idle', 'active', 'minimal'

```javascript
Staccade.ui.getState(); // → 'idle'

Staccade.session.start();
Staccade.ui.getState(); // → 'active'

Staccade.ui.enterMinimal();
Staccade.ui.getState(); // → 'minimal'
```

### Settings Management (`Staccade.settings`)

#### `settings.export()`
Exports current configuration for backup or synchronization.
- **Returns**: `Object` - Complete settings object

```javascript
const config = Staccade.settings.export();
// → {
//   pattern: 'breathingdots',
//   intensity: 75,
//   fadeSpeed: 6,
//   color: 'blue',
//   noise: 'brown',
//   volume: 30,
//   duration: 20,
//   category: 'deep'
// }
```

#### `settings.import(config)`
Imports a saved configuration.
- **Parameters**: `config` (Object) - Settings object from `export()`
- **Returns**: `boolean` - `true` if import successful
- **Side effects**: Updates all UI controls and settings

```javascript
const savedConfig = {
    pattern: 'drift',
    intensity: 80,
    color: 'purple',
    category: 'flow'
};

Staccade.settings.import(savedConfig); // → true
```

#### `settings.reset()`
Resets all settings to default values (focus preset).
- **Returns**: `boolean` - Always `true`
- **Side effects**: Applies default focus preset

```javascript
Staccade.settings.reset(); // → true
```

### Event System

#### `Staccade.on(event, callback)`
Registers an event listener.
- **Parameters**: 
  - `event` (string) - Event name
  - `callback` (function) - Event handler function
- **Returns**: `undefined`

#### `Staccade.off(event, callback)`  
Removes an event listener.
- **Parameters**:
  - `event` (string) - Event name  
  - `callback` (function) - Previously registered handler
- **Returns**: `undefined`

#### `Staccade.trigger(event, data)`
Manually triggers an event (primarily for internal use).
- **Parameters**:
  - `event` (string) - Event name
  - `data` (any) - Event payload
- **Returns**: `undefined`

### Available Events

#### `'session-started'`
Fired when a meditation session begins.
```javascript
Staccade.on('session-started', (data) => {
    console.log('Session started at:', new Date(data.timestamp));
});
```

#### `'session-stopped'`
Fired when a meditation session ends.
```javascript  
Staccade.on('session-stopped', (data) => {
    console.log('Session ended at:', new Date(data.timestamp));
});
```

#### `'pattern-changed'`
Fired when the meditation pattern changes.
```javascript
Staccade.on('pattern-changed', (data) => {
    console.log('Pattern changed to:', data.pattern);
    if (data.category) {
        console.log('In category:', data.category);
    }
});
```

#### `'intensity-changed'`  
Fired when effect intensity is adjusted.
```javascript
Staccade.on('intensity-changed', (data) => {
    console.log('Intensity set to:', data.intensity);
});
```

#### `'minimal-entered'`
Fired when entering minimal mode.
```javascript
Staccade.on('minimal-entered', () => {
    console.log('Entered distraction-free mode');
});
```

#### `'minimal-exited'`
Fired when exiting minimal mode.
```javascript
Staccade.on('minimal-exited', () => {
    console.log('Exited minimal mode');
});
```

## 💡 Integration Examples

### Pomodoro Timer Extension
```javascript
class PomodoroStaccade {
    async startFocusSession() {
        // Set up focus configuration
        Staccade.patterns.setCategory('focus');
        Staccade.session.setDuration(25); // 25 minute pomodoro
        Staccade.session.setIntensity(70);
        
        // Start session and enter minimal mode
        Staccade.session.start();
        setTimeout(() => Staccade.ui.enterMinimal(), 1000);
        
        // Handle completion
        Staccade.on('session-stopped', this.onPomodoroComplete.bind(this));
    }
    
    onPomodoroComplete() {
        this.showBreakNotification();
        // Start 5-minute break with gentle pattern
        Staccade.patterns.setCategory('deep');
        Staccade.session.setDuration(5);
        Staccade.session.start();
    }
}
```

### Therapy Application
```javascript
class TherapyIntegration {
    startRelaxationProtocol() {
        // Progressive relaxation session
        const phases = [
            { duration: 5, pattern: 'rings', intensity: 40 },
            { duration: 10, pattern: 'breathingdots', intensity: 30 },
            { duration: 5, pattern: 'lilac', intensity: 20 }
        ];
        
        this.runPhases(phases);
    }
    
    async runPhases(phases) {
        for (const phase of phases) {
            Staccade.session.setPattern(phase.pattern);
            Staccade.session.setIntensity(phase.intensity);
            Staccade.session.setDuration(phase.duration);
            Staccade.session.start();
            
            await new Promise(resolve => {
                Staccade.on('session-stopped', resolve);
            });
        }
    }
}
```

### Research Tool
```javascript
class AttentionResearch {
    constructor() {
        this.dataPoints = [];
        this.setupLogging();
    }
    
    setupLogging() {
        Staccade.on('intensity-changed', (data) => {
            this.log('intensity_change', data);
        });
        
        Staccade.on('pattern-changed', (data) => {
            this.log('pattern_change', data);
        });
        
        Staccade.on('minimal-entered', () => {
            this.log('deep_state_entered', { timestamp: Date.now() });
        });
    }
    
    log(event, data) {
        this.dataPoints.push({
            timestamp: Date.now(),
            event,
            data
        });
    }
    
    exportResearchData() {
        return {
            session_data: this.dataPoints,
            settings: Staccade.settings.export(),
            total_patterns: Staccade.patterns.list().length
        };
    }
}
```

### Wellness Dashboard  
```javascript
class WellnessDashboard {
    constructor() {
        this.sessions = [];
        this.setupTracking();
    }
    
    setupTracking() {
        let sessionStart;
        
        Staccade.on('session-started', (data) => {
            sessionStart = data.timestamp;
        });
        
        Staccade.on('session-stopped', (data) => {
            const duration = data.timestamp - sessionStart;
            this.logSession({
                date: new Date().toISOString().split('T')[0],
                duration: Math.round(duration / 60000), // minutes
                pattern: Staccade.session.getPattern(),
                intensity: Staccade.session.getIntensity()
            });
        });
    }
    
    logSession(session) {
        this.sessions.push(session);
        this.updateStats();
    }
    
    updateStats() {
        const today = new Date().toISOString().split('T')[0];
        const todaySessions = this.sessions.filter(s => s.date === today);
        const totalMinutes = todaySessions.reduce((sum, s) => sum + s.duration, 0);
        
        console.log(`Today: ${todaySessions.length} sessions, ${totalMinutes} minutes`);
    }
}
```

## 🔍 Error Handling

The Staccade API includes built-in error handling for common issues:

```javascript
// All API methods return false/null for invalid operations
Staccade.session.setIntensity(-10);    // → 0 (clamped to minimum)
Staccade.session.setPattern('invalid'); // → false
Staccade.patterns.setCategory('fake');  // → false

// Events include try/catch to prevent callback errors from breaking the app
Staccade.on('session-started', () => {
    throw new Error('Bad callback');
    // Error logged to console, app continues working
});
```

## ⚡ Performance Considerations

- **Event listeners**: Remove listeners when no longer needed to prevent memory leaks
- **Polling**: Use events instead of polling `isRunning()` repeatedly
- **Batch operations**: Set multiple properties before starting session for better UX

```javascript
// ❌ Poor: Multiple updates during session
Staccade.session.start();
Staccade.session.setIntensity(75);    // Causes visual jump
Staccade.session.setPattern('drift'); // Another visual jump

// ✅ Better: Configure before starting  
Staccade.session.setIntensity(75);
Staccade.session.setPattern('drift');
Staccade.session.start(); // Smooth start
```

## 🧪 Testing Your Integration

```javascript
// Check API availability
if (typeof window.Staccade === 'undefined') {
    console.error('Staccade not found. Make sure the page is loaded.');
}

// Test basic functionality
console.assert(Staccade.session.setIntensity(50) === 50, 'Intensity setting failed');
console.assert(Staccade.patterns.categories().length === 4, 'Wrong category count');
console.assert(Staccade.patterns.setCategory('focus') === true, 'Category setting failed');

// Test event system
let eventFired = false;
Staccade.on('session-started', () => { eventFired = true; });
Staccade.session.start();
setTimeout(() => {
    console.assert(eventFired, 'Session started event not fired');
    Staccade.session.stop();
}, 100);
```

---

**The Staccade API enables powerful integrations while maintaining the simplicity and focus of the meditation experience. Happy building! 🧘‍♀️✨**