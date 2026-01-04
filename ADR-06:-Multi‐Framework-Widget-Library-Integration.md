# ADR 06: Multi-Framework Widget Library Integration

**Status**: Accepted

**Date**: 2026-01-03

**Author**: Anderson Arruda

## Context

The custom widget ordering library (see ADR 0005) is designed to work across multiple JavaScript frameworks. Supporting vanilla JavaScript, React, and Vue maximizes the library's reach and demonstrates architectural versatility.

This multi-framework approach:
- Expands potential user base (not limited to single framework)
- Showcases architectural design skills to recruiters
- Enables LPB users to choose their preferred frontend stack
- Future-proofs against framework obsolescence

## Decision

Implement the widget ordering library with **three distinct integration channels**:

### Channel 1: Vanilla JavaScript (Core)

**Target Users**: No framework, legacy projects, maximum performance needs

**API Design**:
```javascript
import { WidgetOrdering } from '@anderson/widget-ordering/vanilla';

const ordering = new WidgetOrdering({
  container: document.getElementById('widget-container'),
  widgets: [
    { id: 'widget-1', x: 0, y: 0, width: 100, height: 100 },
    { id: 'widget-2', x: 120, y: 0, width: 100, height: 100 }
  ],
  onDragEnd: (widget, newPosition) => {
    console.log(`Widget ${widget.id} moved to`, newPosition);
  }
});

// Manual updates
ordering.addWidget({ id: 'widget-3', x: 0, y: 120 });
ordering.removeWidget('widget-1');
ordering.destroy();
```

**Implementation**:
- Pure DOM manipulation (no virtual DOM)
- Event listeners attached directly to elements
- Manual lifecycle management (init/destroy)
- Smallest bundle size (~5KB gzipped)
- Maximum performance (direct DOM access)

**Use Cases**:
- Legacy codebases without frameworks
- Server-rendered pages with progressive enhancement
- Performance-critical applications
- Embedded widgets in third-party sites

### Channel 2: React Integration

**Target Users**: React applications, modern SPAs

**API Design**:
```jsx
import { DraggableWidgets, Widget } from '@anderson/widget-ordering/react';

function PageBuilder() {
  const [widgets, setWidgets] = useState([
    { id: 'widget-1', x: 0, y: 0, width: 100, height: 100, content: 'Hello' },
    { id: 'widget-2', x: 120, y: 0, width: 100, height: 100, content: 'World' }
  ]);

  return (
    <DraggableWidgets
      widgets={widgets}
      onDragEnd={(updatedWidgets) => setWidgets(updatedWidgets)}
    >
      {widgets.map(widget => (
        <Widget key={widget.id} id={widget.id} position={{ x: widget.x, y: widget.y }}>
          {widget.content}
        </Widget>
      ))}
    </DraggableWidgets>
  );
}
```

**Implementation**:
- React hooks (useState, useEffect, useRef)
- Component-based API
- Automatic cleanup on unmount
- TypeScript definitions included
- Dev tools integration (display name, warnings)

**Features**:
- Controlled/uncontrolled modes
- Context API for nested configuration
- React 18 concurrent mode compatible
- Server-side rendering support (hydration-safe)

### Channel 3: Vue Integration

**Target Users**: Vue 2/3 applications, Laravel + Inertia projects (like LPB)

**API Design**:
```vue
<template>
  <DraggableWidgets v-model:widgets="widgets" @drag-end="handleDragEnd">
    <Widget
      v-for="widget in widgets"
      :key="widget.id"
      :id="widget.id"
      :position="{ x: widget.x, y: widget.y }"
    >
      {{ widget.content }}
    </Widget>
  </DraggableWidgets>
</template>

<script setup>
import { ref } from 'vue';
import { DraggableWidgets, Widget } from '@anderson/widget-ordering/vue';

const widgets = ref([
  { id: 'widget-1', x: 0, y: 0, width: 100, height: 100, content: 'Hello' },
  { id: 'widget-2', x: 120, y: 0, width: 100, height: 100, content: 'World' }
]);

const handleDragEnd = (updatedWidgets) => {
  console.log('Widgets updated', updatedWidgets);
};
</script>
```

**Implementation**:
- Vue 3 Composition API (primary)
- Vue 2 Options API (backward compatibility)
- v-model support for two-way binding
- Slots for custom widget rendering
- Reactivity using ref/reactive
- Devtools integration

**Features**:
- Composable functions (useDraggable, useDropZone)
- Directive alternative: v-draggable
- Teleport support for modals/portals
- Transition/animation hooks

### Shared Architecture

All three channels share the **same core engine** (from ADR 0005):

```
┌─────────────────────────────────────────┐
│     Framework-Specific Adapters         │
│  ┌────────┐  ┌────────┐  ┌──────────┐  │
│  │Vanilla │  │ React  │  │   Vue    │  │
│  │   JS   │  │Adapter │  │ Adapter  │  │
│  └────┬───┘  └───┬────┘  └────┬─────┘  │
│       │          │            │         │
│       └──────────┼────────────┘         │
│                  │                      │
├──────────────────┼──────────────────────┤
│                  ▼                      │
│        Core Mathematical Engine         │
│  • Position calculation                 │
│  • Collision detection                  │
│  • Event system                         │
│  • State management                     │
│  • Serialization                        │
└─────────────────────────────────────────┘
```

**Benefits of Shared Core**:
- Bug fixes benefit all frameworks simultaneously
- Consistent behavior across all integrations
- Single test suite for mathematical logic
- Smaller maintenance burden

### Package Distribution

**NPM Packages**:
```json
{
  "@anderson/widget-ordering": "^1.0.0",           // Meta package (all adapters)
  "@anderson/widget-ordering-core": "^1.0.0",      // Mathematical engine only
  "@anderson/widget-ordering-vanilla": "^1.0.0",   // Vanilla JS
  "@anderson/widget-ordering-react": "^1.0.0",     // React
  "@anderson/widget-ordering-vue": "^1.0.0"        // Vue
}
```

**Installation Options**:
```bash
# Full package (all frameworks)
npm install @anderson/widget-ordering

# Or individual packages for smaller bundle
npm install @anderson/widget-ordering-vue  # For Vue projects only
npm install @anderson/widget-ordering-react  # For React projects only
```

**Tree-Shaking Support**:
- Each adapter can be imported independently
- Unused code eliminated by bundlers (Webpack, Vite)
- Minimal bundle size impact

## Consequences

**Positive**:
- **Maximum Reach**: Library usable by any JavaScript project
- **Flexibility**: Users choose their preferred framework
- **Portfolio Value**: Demonstrates cross-framework expertise
- **Future-Proof**: Not tied to single framework's lifecycle
- **Bundle Optimization**: Users only import what they need
- **Recruitment Appeal**: Shows versatility and architectural thinking

**Negative**:
- **Development Overhead**: Must maintain 3 separate adapters
- **Testing Complexity**: Need test suite for each framework
- **Documentation**: Triple the API documentation effort
- **Version Sync**: All packages must stay compatible
- **Learning Curve**: Must master idiomatic patterns for each framework

**Mitigation**:
- **Shared Core**: Mathematical engine code shared (80% of codebase)
- **Phased Rollout**: Vanilla JS first, then Vue (for LPB), then React
- **Automated Testing**: E2E tests run against all frameworks
- **Monorepo**: Use Nx or Turborepo for coordinated releases
- **Documentation Site**: Single site with framework selector

## Implementation Priority

**Phase 1**: Vanilla JavaScript (Foundation)
- Implement core engine
- Build vanilla JS adapter
- Establish testing patterns
- Create basic documentation

**Phase 2**: Vue Adapter (LPB Integration)
- Build Vue 3 adapter
- Integrate into Laravel Page Builder
- Production testing with real users
- Refine API based on feedback

**Phase 3**: React Adapter (Completion)
- Build React adapter
- Comprehensive examples
- Final documentation polish
- Official v1.0 release

## Alternative Considered

**Single Framework Only** (Rejected):
- Limiting to Vue would simplify development
- But reduces project reach and recruitment value
- Doesn't demonstrate architectural versatility
- Framework lock-in risk

**More Frameworks** (Deferred):
- Could add Angular, Svelte, Solid, etc.
- Rejected for MVP: three frameworks sufficient to prove concept
- Can be added later based on demand

## Integration with LPB

**For Laravel Page Builder**:
```javascript
// resources/js/Pages/Admin/PageBuilder.vue
import { DraggableWidgets, Widget } from '@anderson/widget-ordering/vue';

// Use Vue adapter for seamless Inertia.js integration
// Positions stored in database as JSON
// See ADR 0002 for frontend stack details
```

The multi-framework support enables:
- LPB users to embed widget builder in their own apps (any framework)
- Potential for public-facing customizable widgets (vanilla JS)
- Future admin interface alternatives (React admin panel)
