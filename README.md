# Podcast Player - AI-Powered Ad Skipping

**Status**: Phase 1 MVP (Silence Detection) - Ready for Development

## Overview

A full-featured Flutter podcast player with **intelligent ad-skipping**:
- 🤐 **Silence Detection**: Automatically detects and skips silent ad segments
- 🤖 **AI Detection** (Phase 2): Cloud-based ML model for high-accuracy ad detection
- 🏷️ **Manual Marking**: Users can mark custom ad segments
- 📱 **Cross-Platform**: iOS and Android from one codebase
- 🔒 **Privacy-First**: Local processing by default, optional cloud features

## Quick Setup (Desktop Only)

```bash
# Prerequisites
# - Flutter SDK (flutter.dev/docs/get-started/install)
# - Dart (included with Flutter)
# - Android Studio / Xcode (for emulator/device)

# 1. Clone repository
git clone https://github.com/pliu-repo/podcast-player.git
cd podcast-player

# 2. Get dependencies
flutter pub get

# 3. Run app
flutter run

# 4. Run tests
flutter test
```

## Project Structure

```
lib/
├── main.dart                           # App entry point
├── models/
│   ├── podcast.dart                   # Podcast data model
│   └── episode.dart                   # Episode + ad segments
├── services/
│   ├── audio_service.dart             # Playback engine (ChangeNotifier)
│   ├── podcast_service.dart           # RSS feed parsing
│   ├── silence_detector.dart          # Ad detection algorithm
│   └── database_service.dart          # SQLite operations
├── screens/
│   ├── home_screen.dart               # Podcast library
│   ├── now_playing_screen.dart        # Playback UI
│   ├── search_screen.dart             # Discover podcasts
│   └── settings_screen.dart           # Preferences
├── widgets/
│   ├── podcast_tile.dart              # Reusable podcast card
│   └── now_playing_bar.dart           # Mini player
└── theme/
    └── theme.dart                     # Material Design theme
```

## Features

### Phase 1: MVP (Weeks 1-4) ✅ Ready to Build
- ✅ Core audio playback (play/pause/seek)
- ✅ RSS feed parsing (Podcast discovery)
- ✅ Local database (SQLite)
- ✅ **Silence detection algorithm**
- ✅ Episode library & subscriptions
- ✅ Manual ad marking
- ✅ Basic UI (Home, Now Playing, Settings)

### Phase 2: AI Detection (Weeks 5-8) 🔜 Future
- 🔜 Backend API (Node.js + ML)
- 🔜 Cloud-based ad detection
- 🔜 Results caching (Firestore)
- 🔜 In-app purchases (Freemium)
- 🔜 Analytics

### Phase 3+: Advanced (Weeks 9+) 🚀 Stretch Goals
- 🚀 On-device ML (TensorFlow Lite)
- 🚀 Social features (Share skips)
- 🚀 Recommendations
- 🚀 Bookmarks & transcripts

## Core Technologies

### Frontend
- **Flutter**: Cross-platform UI framework
- **Dart**: Programming language
- **Provider**: State management (ChangeNotifier)
- **Material 3**: Design system

### Audio
- **just_audio**: Audio playback engine
- **audio_session**: Background audio handling
- **Custom algorithm**: Silence detection (peak analysis)

### Data
- **sqflite**: Local SQLite database
- **webfeed**: RSS/Atom feed parsing
- **cached_network_image**: Image optimization

### Backend (Phase 2)
- **Node.js**: REST API
- **OpenAI Whisper / Custom ML**: Audio classification
- **Firebase/Firestore**: Results caching
- **RevenueCat**: In-app purchases

## Development Workflow

### 1. Local Development
```bash
# Start dev server with hot reload
flutter run

# Run tests (watch mode)
flutter test --watch

# Build for iOS
flutter build ios

# Build for Android
flutter build apk
```

### 2. Code Organization
- Keep services stateless where possible
- Use ChangeNotifier for UI state only
- Always use sqflite transactions for data consistency
- Test silence detection with real podcast audio

### 3. Git Workflow
```bash
# Create feature branch
git checkout -b feat/silence-detection

# Commit with message
git commit -m "feat: implement silence detection algorithm"

# Push and create PR
git push origin feat/silence-detection
```

## Testing

### Run Unit Tests
```bash
flutter test
```

### Test Silence Detection
```dart
// test/silence_detection_test.dart
test('Detects typical 30-second ad', () {
  final segments = SilenceDetector.detectSilentSegments(
    testAudioLevels,
    44100,
  );
  expect(segments.isNotEmpty, true);
  expect(segments[0].duration.inSeconds, closeTo(30, 5));
});
```

### Integration Tests
```bash
flutter test integration_test/app_test.dart
```

## Debugging

### Audio Issues
```bash
# Enable verbose logging
flutter run -v

# Check AudioSession for iOS background playback
# Check RECORD_AUDIO permission on Android
```

### Database Issues
```dart
// Print all podcasts
print(await DatabaseService.getAllPodcasts());

// Check database file location
var databasesPath = await getDatabasesPath();
print('Database: $databasesPath/podcast_player.db');
```

### UI Issues
```bash
# Use Flutter DevTools for widget inspection
flutter pub global activate devtools
devtools
```

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feat/your-feature`
3. Commit changes: `git commit -m "feat: description"`
4. Push: `git push origin feat/your-feature`
5. Create Pull Request

## Roadmap

| Phase | Timeline | Features |
|-------|----------|----------|
| **Phase 1** | Weeks 1-4 | Silence detection, basic UI, library |
| **Phase 2** | Weeks 5-8 | Cloud AI detection, freemium, analytics |
| **Phase 3** | Weeks 9+ | On-device ML, social features, recommendations |

## Monetization

**Free Tier**:
- Basic playback
- Silence detection
- Manual ad marking
- 5 subscriptions

**Premium ($2.99/month)**:
- Unlimited subscriptions
- Cloud AI detection
- Cloud sync
- Ad-free experience

## License

MIT License

## Support & Questions

- **Issues**: GitHub Issues
- **Discussions**: GitHub Discussions

---

**Last Updated**: Dec 24, 2024
**Current Status**: Phase 1 Ready for Development
**Target Launch**: Q1 2025