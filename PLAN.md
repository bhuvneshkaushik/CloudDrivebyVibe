# CloudDrivebyVibe — React Native Cloud Storage App Planning

> **Goal:** Build a **standalone** cloud storage mobile app (Android + iOS). **Phase 1** is app-only (local storage + UI), **Phase 2** adds Azure backend + sync. The plan aligns with **standard cloud storage apps** (Google Drive/Dropbox/OneDrive) while staying independent.

---

## 1) Product Scope (Standard Cloud Storage App Parity)

### Phase 1 — App-Only MVP (Local-First)
**Core features typical in cloud storage apps (local-only initially):**
- File manager: list, create folders, rename, move, delete
- File import: device picker + camera/gallery
- File preview: images, PDF, text (basic)
- Quick actions: share (local), copy path, open with
- Search across files/folders
- Favorites (local tag)
- Recents
- Storage usage (local)
- System theme (light/dark)

### Phase 2 — Cloud Sync (Azure)
- Auth (Azure AD B2C or custom)
- Cloud file sync (upload/download)
- Conflict resolution
- Background sync
- Cloud search
- Share links (view/download)

### Phase 3 — Pro Features
- Offline pinned files
- Collaboration (shared folders)
- Advanced preview (docx/xlsx, media)
- Version history + restore

---

## 2) UX Reference (Standard Apps)
**Navigation:**
- Bottom tabs: **Home**, **Files**, **Search**, **Favorites**, **Settings**

**Home screen widgets:**
- Recent files
- Quick upload button
- Storage usage

**Files screen:**
- Folder tree + list
- Multi-select actions

**Search:**
- Global search
- Filters: type, date, size

**Settings:**
- Storage, theme, account (Phase 2)

---

## 3) Tech Stack
- **React Native** (TypeScript)
- Navigation: `@react-navigation/native` + stack/tabs
- State management: Context + Reducer (upgrade to Zustand/Redux later)
- File system: `react-native-fs`
- File picker: `react-native-document-picker`
- Metadata index: SQLite (`react-native-sqlite-storage`) or MMKV
- Theming: RN `useColorScheme`

---

## 4) App Folder Structure (Planned)
```
cloud-drive-by-vibe/
  app/
    App.tsx
    src/
      assets/
      components/
        FileListItem/
        FolderListItem/
        QuickActionBar/
        EmptyState/
        SearchBar/
      config/
        constants.ts
      hooks/
        useTheme.ts
        useFileSearch.ts
        useStorageUsage.ts
      navigation/
        RootNavigator.tsx
        TabsNavigator.tsx
      screens/
        Home/
        Files/
        Folder/
        Search/
        Favorites/
        Settings/
        Preview/
      services/
        fileSystem/
          fileSystem.ts
          fileOps.ts
          indexer.ts
          types.ts
        storage/
          metadataStore.ts
        sync/        # Phase 2 placeholder
          syncEngine.ts
          queue.ts
      theme/
        colors.ts
        typography.ts
        spacing.ts
      utils/
        format.ts
        permissions.ts
        mime.ts
      types/
        file.ts
  ios/
  android/
```

---

## 5) File & Function-Level Details (Phase 1)

### `App.tsx`
- Initialize theme + navigation

### `services/fileSystem/fileSystem.ts`
- `getRootDir()`
- `listFiles(path)`
- `createFolder(path, name)`
- `moveItem(src, dest)`
- `renameItem(path, newName)`
- `deleteItem(path)`
- `importFile(fileUri, destPath)`

### `services/fileSystem/indexer.ts`
- `indexAllFiles(rootPath)`
- `searchIndex(query, filters)`
- `updateIndexOnChange()`

### `services/storage/metadataStore.ts`
- `saveItem(meta)`
- `getItem(id)`
- `queryItems(filters)`
- `saveRecent(fileId)`
- `toggleFavorite(fileId)`

### `screens/Home`
- Recent files + quick upload

### `screens/Files`
- Full file browser with multi-select

### `screens/Favorites`
- Favorite list

### `screens/Search`
- Global search + filters

### `screens/Preview`
- Image/PDF/Text preview

---

## 6) Phase Plan

### Phase 1 — App-Only MVP
- RN setup + navigation + theme
- Local file manager + preview
- Index + search
- Recents + favorites
- Storage usage

### Phase 2 — Azure Backend
- Auth
- Cloud storage + sync engine
- Conflict resolution
- Share links

### Phase 3 — Advanced
- Offline-first sync
- Sharing & collaboration
- Version history

---

## 7) Open Decisions
- Expo vs bare RN
- SQLite vs MMKV for metadata
- Preview libs (PDF/doc)

---

## Next Steps
1. Confirm RN workflow (Expo/bare)
2. Setup repo structure + scaffold RN app
3. Implement local file manager + indexer
4. Build UI skeleton (Home/Files/Search)

---

**Status:** Plan updated to match standard cloud storage app behavior while keeping Phase 1 local-only.
