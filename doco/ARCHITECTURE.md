# Architecture Overview

## Technology Stack

- **Frontend**: Vue.js 3 (Composition API)
- **Mobile Wrapper**: Capacitor
- **State Management**: Pinia
- **Local Storage**: IndexedDB via Dexie.js
- **UI Framework**: TailwindCSS
- **Build Tool**: Vite

## Layered Architecture

```
┌─────────────────────────────────────┐
│           UI Layer (Vue)            │
│   Components, Views, Composables   │
├─────────────────────────────────────┤
│        Domain Layer (Logic)         │
│   Use Cases, Business Rules        │
├─────────────────────────────────────┤
│         Data Layer (Repo)          │
│   Repositories, Data Sources       │
├─────────────────────────────────────┤
│      Storage Abstraction           │
│   Dexie.js (Local) / Future API    │
└─────────────────────────────────────┘
```

## Directory Structure

```
src/
├── assets/           # Static assets
├── components/      # Reusable UI components
├── composables/     # Vue composition functions
├── domain/          # Business logic
│   ├── entities/    # Data models
│   ├── usecases/    # Business operations
│   └── interfaces/  # Repository interfaces
├── infrastructure/  # External implementations
│   ├── storage/     # Dexie.js implementation
│   └── capacitor/  # Native device features
├── stores/          # Pinia stores
├── views/           # Page components
├── router/          # Vue Router config
├── App.vue          # Root component
└── main.ts          # Entry point
```

## Design Patterns

1. **Repository Pattern**: Abstracts data source, enables future cloud sync
2. **Composition API**: Reusable logic via composables
3. **Pinia Stores**: Global state management
4. **Dependency Injection**: Via composables and provide/inject
