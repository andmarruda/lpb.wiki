# ADR 05: Custom Widget Ordering Library

**Status**: Accepted

**Date**: 2026-01-03

**Author**: Anderson Arruda

## Context

Laravel Page Builder requires a robust drag-and-drop system for widget ordering in the admin interface. Existing solutions like SortableJS and react-beautiful-dnd are framework-specific and lack the mathematical precision needed for complex layouts with nested containers, responsive grids, and collision detection.

To maximize project reach and demonstrate advanced engineering skills, we need a custom solution that works across multiple frameworks and uses a mathematically sound approach to spatial positioning.

## Decision

Develop a **custom widget ordering library** in a separate repository with the following characteristics:

### Mathematical Foundation

The library will implement a **coordinate-based positioning system** using mathematical concepts:

- **2D Coordinate Space**: Each widget has precise (x, y) coordinates
- **Spatial Indexing**: Efficient lookups using quadtree or R-tree data structures
- **Collision Detection**: Mathematical algorithms to prevent overlaps
- **Snap-to-Grid**: Optional grid quantization for alignment
- **Interpolation**: Smooth animations using Bézier curves or physics-based motion
- **Distance Metrics**: Euclidean distance for proximity calculations

This approach provides:
- Deterministic behavior across all frameworks
- Predictable performance (O(log n) lookups)
- Precise control over positioning logic
- Easier testing (pure mathematical functions)
- Foundation for advanced features (magnetic guides, smart alignment)

### Architecture

**Core Layer** (Framework-agnostic):
```
- Position calculation engine (pure math)
- Collision detection algorithms
- State management (positions, dimensions, constraints)
- Event system (dragstart, dragmove, dragend)
- Serialization (save/restore widget positions)
```

**Adapter Layer** (Framework-specific):
- Vanilla JavaScript adapter
- React adapter
- Vue adapter

See ADR 0006 for multi-framework integration details.

### Development Strategy

**Separate Repository**:
- Library developed in standalone GitHub repo
- Semantic versioning (semver)
- Comprehensive test coverage (unit + integration)
- Documentation with interactive examples
- Published to npm for reusability

**Benefits of Separate Repo**:
- Portfolio showcase for recruiters
- Reusable in other projects
- Clear separation of concerns
- Independent release cycle
- Community contributions possible

### Feature Set

**Phase 1** (MVP):
- Basic drag-and-drop
- Single-level ordering (flat list)
- Mouse and touch support
- Position persistence

**Phase 2** (Advanced):
- Nested containers
- Grid layout support
- Keyboard accessibility
- Collision prevention
- Auto-scroll on edge drag

**Phase 3** (Expert):
- Magnetic guidelines (smart alignment)
- Multi-select drag
- Undo/redo support
- Performance optimization for 100+ widgets

## Consequences

**Positive**:
- **Framework Flexibility**: Works with vanilla JS, React, and Vue (see ADR 0006)
- **Portfolio Value**: Demonstrates mathematical skills and architecture design
- **Precision**: Mathematical approach enables advanced features
- **Reusability**: Can be used in other projects beyond LPB
- **Performance**: Optimized algorithms for large widget counts
- **Testability**: Pure functions easier to test than DOM manipulation
- **Career Growth**: Showcases full-stack and mathematical skills to recruiters

**Negative**:
- **Development Time**: Building custom library takes longer than using existing solution
- **Maintenance Burden**: Responsible for bug fixes and updates
- **Documentation Overhead**: Need comprehensive docs for multiple frameworks
- **Initial Complexity**: Mathematical approach has learning curve

**Mitigation**:
- Start with MVP (Phase 1) to get working solution quickly
- Extensive unit tests to catch regressions early
- Use existing battle-tested algorithms (no need to reinvent collision detection)
- Community feedback via GitHub issues
- Gradual rollout: vanilla JS → React → Vue

## Alternative Considered

**Using Existing Libraries** (Rejected):
- SortableJS: Vanilla JS only, limited to list ordering
- react-beautiful-dnd: React only, deprecated
- @dnd-kit: React only, complex API
- VueDraggable: Vue only, wrapper around SortableJS

All existing solutions are framework-specific, limiting project reach. None provide the mathematical precision or multi-framework support needed.

## Implementation Notes

**Repository Structure**:
```
widget-ordering-lib/
├── packages/
│   ├── core/           # Mathematical engine (framework-agnostic)
│   ├── vanilla/        # Vanilla JS adapter
│   ├── react/          # React adapter
│   └── vue/            # Vue adapter
├── examples/           # Interactive demos for each framework
├── docs/               # API documentation
└── tests/              # Comprehensive test suite
```

**Integration with LPB**:
- Install via npm: `npm install @anderson/widget-ordering`
- Import Vue adapter in LPB admin interface
- Use mathematical positioning for widget persistence
- Store widget positions in database as coordinates
