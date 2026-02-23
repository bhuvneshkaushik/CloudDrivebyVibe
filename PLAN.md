# CloudDrivebyVibe — React Native App Planning (App-Only Phase)

> Goal: Build a **standalone** cloud-drive style mobile app (Android + iOS) without reliance on Google Drive/OneDrive. Backend will be added later on **Azure**. For now, focus on **local app architecture, UI, offline file management, and future-ready interfaces**.

---

## 1) Product Scope (Phase 1: App Only)

### Core MVP Features
- Local file manager (browse, create folders, rename, delete)
- Local file import (from device picker)
- Local file preview (images, PDF, text)
- Local file search
- Light/dark theme **from system** (default)
- Basic settings screen (storage usage, app info)

### Out of Scope (Phase 1)
- Cloud sync
- Sharing with external users
- Authentication / accounts
- Azure backend integration (Phase 2+)

---

## 2) Tech Stack
- **React Native** (TypeScript)
- Navigation: `@react-navigation/native` + stack/tabs
- State management: Context + Reducer (later upgrade to Zustand/Redux if needed)
- Local storage:
  - File system: `react-native-fs` (or `expo-file-system` if using Expo)
  - Metadata indexing: SQLite (`react-native-sqlite-storage`) or MMKV
- File picker: `react-native-document-picker`
- Theming: `react-native-appearance` or RN `useColorScheme`

---

## 3) Folder Structure (App)
```
cloud-drive-by-vibe/
  app/
    App.tsx
    src/
      assets/
        icons/
        images/
      components/
        Button/
          Button.tsx
          styles.ts
        FileListItem/
          FileListItem.tsx
          styles.ts
        FolderListItem/
          FolderListItem.tsx
          styles.ts
        EmptyState/
          EmptyState.tsx
          styles.ts
      config/
        constants.ts
      hooks/
        useTheme.ts
        useFileSearch.ts
      navigation/
        RootNavigator.tsx
        TabsNavigator.tsx
        types.ts
      screens/
        Home/
          HomeScreen.tsx
          styles.ts
        Folder/
          FolderScreen.tsx
          styles.ts
        Search/
          SearchScreen.tsx
          styles.ts
        Settings/
          SettingsScreen.tsx
          styles.ts
        Preview/
          PreviewScreen.tsx
          styles.ts
      services/
        fileSystem/
          fileSystem.ts
          indexer.ts
          types.ts
        storage/
          metadataStore.ts
      theme/
        colors.ts
        typography.ts
        spacing.ts
        index.ts
      utils/
        format.ts
        permissions.ts
      types/
        file.ts
  ios/
  android/
```

---

## 4) File & Function-Level Breakdown

### `App.tsx`
- Wrap navigation + theme provider
- Load system theme

### `src/theme/index.ts`
- Export theme object based on system scheme

### `src/hooks/useTheme.ts`
- `useTheme()` returns colors, spacing, typography

### `src/services/fileSystem/fileSystem.ts`
- `getRootDir()`
- `listFiles(path)`
- `createFolder(path, name)`
- `renameItem(path, newName)`
- `deleteItem(path)`
- `importFile(fileUri, destPath)`

### `src/services/fileSystem/indexer.ts`
- Builds local metadata index for fast search
- `indexAllFiles(rootPath)`
- `searchIndex(query)`

### `src/services/storage/metadataStore.ts`
- SQLite/MMKV wrapper
- `saveItem(meta)`
- `getItem(id)`
- `queryItems(filters)`

### `src/screens/Home/HomeScreen.tsx`
- Lists root folders/files
- Action buttons: create folder, import file

### `src/screens/Folder/FolderScreen.tsx`
- Lists contents of a folder

### `src/screens/Search/SearchScreen.tsx`
- Search across indexed metadata

### `src/screens/Preview/PreviewScreen.tsx`
- File preview (image/pdf/text)

### `src/screens/Settings/SettingsScreen.tsx`
- Storage usage info
- App version

### `src/components/FileListItem`
- Shows file name, size, last modified

---

## 5) UX Flow (Phase 1)
- **Launch → Home** (root directory)
- **Tap folder** → Folder screen
- **Tap file** → Preview screen
- **Search tab** → Search results
- **Settings tab** → Storage + app info

---

## 6) Phased Plan

### Phase 1 — App-Only MVP (No Backend)
- Setup RN project + navigation
- Build file system services
- Build UI screens & components
- Implement local indexing + search
- Theming from system

### Phase 2 — Backend Foundation (Azure)
- Azure Storage Blob integration
- Auth (Azure AD B2C or custom)
- Sync service (upload/download)

### Phase 3 — Advanced Features
- Sharing links
- Collaboration
- Offline-first sync

---

## 7) Next Steps (Actionable)
1. Confirm RN workflow: Expo vs bare React Native
2. Create repo structure + baseline project setup
3. Implement file system helpers
4. Build UI skeleton

---

## Open Decisions
- Expo or bare RN?
- SQLite vs MMKV for metadata index
- Preview libs (PDF/Doc)

---

**Status:** App-only Phase 1 plan ready. Backend (Azure) to be planned in Phase 2.
