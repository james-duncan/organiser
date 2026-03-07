# Next Steps & Research

## Device-Side Storage

Use **Dexie.js** (IndexedDB wrapper) for local storage:

- Works natively in browser/mobile via Capacitor
- TypeScript support
- Simple API
- Easy to swap out later for cloud sync

### Future Self-Hosted Sync Options

When ready to add sync:

1. **PouchDB + CouchDB** - Most mature, proven replication
2. **RxDB + Custom Backend** - Modern, reactive
3. **rqlite** - Lightweight SQLite over HTTP
4. **Custom REST API + SQLite** - Full control

Start local-first with Dexie.js, add sync layer when needed.
