# Quick Reference Guide

## Getting Started (First Day on Desktop)

```bash
# 1. Install Flutter (if not already installed)
# From https://flutter.dev/docs/get-started/install

# 2. Clone the repository
git clone https://github.com/pliu-repo/podcast-player.git
cd podcast-player

# 3. Get dependencies
flutter pub get

# 4. Run app
flutter run

# 5. Run tests
flutter test
```

## Key Files & Their Purpose

| File | Purpose | Priority |
|------|---------|----------|
| `lib/main.dart` | App entry point | High |
| `lib/services/audio_service.dart` | Playback + state | High |
| `lib/services/silence_detector.dart` | Ad detection ⭐ | High |
| `lib/services/podcast_service.dart` | RSS parsing | High |
| `lib/services/database_service.dart` | SQLite operations | High |
| `lib/screens/now_playing_screen.dart` | Main UI | High |
| `lib/models/episode.dart` | Data models | Medium |
| `lib/theme/theme.dart` | UI theming | Medium |

## Common Commands

```bash
# Run app
flutter run

# Run with verbose output (debugging)
flutter run -v

# Run specific test
flutter test test/silence_detection_test.dart

# Run all tests
flutter test

# Format code
flutter format .

# Analyze code
flutter analyze

# Clean build artifacts
flutter clean

# Build for iOS
flutter build ios

# Build for Android
flutter build appbundle
```

## Common Errors & Solutions

### Error: "just_audio version conflicts"
```bash
# Solution: Get latest compatible versions
flutter pub get
flutter pub upgrade
```

### Error: "SQLite locked"
```dart
// Solution: Use transactions
await db.transaction((txn) async {
  await txn.insert('episodes', episodeMap);
});
```

### Error: "Audio not playing on Android"
```dart
// Solution: Check permissions in AndroidManifest.xml
// <uses-permission android:name="android.permission.INTERNET"/>
// Use permission_handler package for runtime permissions
```

### Error: "iOS background audio not working"
```dart
// Solution: Configure in Xcode
// Info.plist: Add "App plays audio"
// Signing & Capabilities: Add "Background Modes" > "Audio"
```

## Architecture Decision Guide

### When to use ChangeNotifier?
✅ **Use for**: UI state, audio playback status, user preferences
❌ **Don't use for**: One-time operations, data fetching

### When to use DatabaseService?
✅ **Use for**: Persistent storage, offline data, caching
❌ **Don't use for**: Temporary app state

### When to use silence_detector?
✅ **Use when**: Episode starts playing
❌ **Don't use**: For real-time streaming (use metadata instead)

## State Flow Example

```
User taps "Play"
  ↓
HomeScreen → AudioService.playUrl(url)
  ↓
AudioService → just_audio.play()
  ↓
SilenceDetector.detectSilentSegments() runs (async)
  ↓
Results saved to DatabaseService
  ↓
AudioService._adSegments updated → notifyListeners()
  ↓
NowPlayingScreen rebuilds with skip buttons
  ↓
User taps "Skip Ad"
  ↓
AudioService.skipAd(endTime) → seek(endTime)
  ↓
UI shows current position after ad
```

## Testing Checklist

Before committing:
```bash
# 1. Format
flutter format .

# 2. Analyze
flutter analyze

# 3. Test
flutter test

# 4. Manual test
flutter run
```

## Useful Resources

### Official
- [Flutter Docs](https://flutter.dev/docs)
- [Dart Docs](https://dart.dev/guides)
- [just_audio GitHub](https://github.com/ryanheise/just_audio)
- [sqflite GitHub](https://github.com/tekartik/sqflite)

### Learning
- [Flutter Codelabs](https://flutter.dev/docs/codelabs)
- [Riverpod State Management](https://riverpod.dev) (alternative to Provider)
- [Audio Basics](https://www.audacityteam.org) (for testing audio files)

### Tools
- [Flutter DevTools](https://flutter.dev/docs/development/tools/devtools)
- [Android Studio](https://developer.android.com/studio)
- [Xcode](https://apps.apple.com/us/app/xcode/id497799835)
- [Visual Studio Code](https://code.visualstudio.com) + Flutter extension

## Development Tips

### 1. Hot Reload
```bash
# Press 'r' in terminal during flutter run
# Reloads code without restarting app
# Fast iteration!
```

### 2. Debugging
```dart
// Print debug info
debugPrint('Current position: $position');

// Use DevTools
// Open: chrome://inspect (Android) or Xcode Console (iOS)
```

### 3. Test Real Data
```dart
// Don't hardcode test data - use real podcast URLs
// Example test feeds:
// - https://feeds.acast.com/public/shows/the-daily
// - https://feeds.acast.com/public/shows/this-american-life
```

### 4. Performance Profiling
```bash
# Open DevTools during run
flutter run --profile

# Check:
# - CPU usage during playback
# - Memory growth over time
# - Jank during UI updates
```

### 5. Database Debugging
```dart
// Print database contents
var allPodcasts = await DatabaseService.getAllPodcasts();
for (var podcast in allPodcasts) {
  debugPrint('${podcast.title}: ${podcast.feedUrl}');
}
```

## Phase Transition Checklist

### Phase 1 → Phase 2 (Silence Detection → AI Detection)

Before moving to Phase 2:
- [ ] 50+ beta testers
- [ ] >85% silence detection accuracy
- [ ] <1% crash rate
- [ ] User feedback collected
- [ ] No critical bugs in backlog

Preparing for Phase 2:
- [ ] Design backend API spec
- [ ] Choose ML model (Whisper, etc.)
- [ ] Set up Firestore for caching
- [ ] Research RevenueCat for in-app purchases
- [ ] Plan analytics implementation

## Git Workflow

```bash
# Start new feature
git checkout -b feat/feature-name

# Commit frequently
git add .
git commit -m "feat: add feature description"

# Keep commits small and focused
# Use conventional commits:
# feat: new feature
# fix: bug fix
# docs: documentation
# test: test addition
# refactor: code refactoring

# Push to GitHub
git push origin feat/feature-name

# Create Pull Request on GitHub
# Request review
# Merge after approval
```

## Production Checklist

Before releasing:

**Functionality**
- [ ] All Phase 1 features working
- [ ] No crashes after 1 hour of use
- [ ] Silence detection accurate on 10+ podcasts
- [ ] Offline playback works

**Performance**
- [ ] Startup time <2 seconds
- [ ] Memory usage <100MB
- [ ] APK/IPA <80MB
- [ ] No jank during playback

**Security**
- [ ] No hardcoded secrets
- [ ] HTTPS for all API calls (Phase 2)
- [ ] No personal data in logs
- [ ] Permissions justified

**UX**
- [ ] Onboarding clear
- [ ] Error messages helpful
- [ ] Loading states shown
- [ ] Dark mode works

**Documentation**
- [ ] README complete
- [ ] Architecture documented
- [ ] Code comments where needed
- [ ] Contributors guide

---

**Remember**: 
- Start small, iterate quickly
- Test with real podcast data
- Get user feedback early
- Ship Phase 1 MVP, then improve

Good luck! 🚀