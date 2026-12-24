# Implementation Checklist - Phase 1 MVP

## Week 1-2: Core Infrastructure

### Project Setup
- [ ] Run `flutter create podcast_player`
- [ ] Add dependencies to `pubspec.yaml`
  - [ ] just_audio (0.9.36+)
  - [ ] webfeed (0.7.0+)
  - [ ] sqflite (2.3.0+)
  - [ ] provider (6.0.0+)
  - [ ] cached_network_image (3.3.0+)
- [ ] Run `flutter pub get`
- [ ] Test that iOS & Android builds succeed

### Database Foundation
- [ ] Create `lib/services/database_service.dart`
  - [ ] Implement `_initDatabase()`
  - [ ] Create podcasts table
  - [ ] Create episodes table
  - [ ] Create ad_segments table
- [ ] Test database operations

### Models
- [ ] Create `lib/models/podcast.dart`
  - [ ] Add fields: id, title, description, imageUrl, feedUrl, subscribedAt
  - [ ] Implement toMap() and fromMap()
- [ ] Create `lib/models/episode.dart`
  - [ ] Add fields: id, podcastId, title, description, audioUrl, pubDate, duration, imageUrl, isDownloaded, currentPosition
  - [ ] Add adSegments list
  - [ ] Implement toMap() and fromMap()
- [ ] Create AdSegment class

---

## Week 2-3: Audio Foundation

### Audio Service
- [ ] Create `lib/services/audio_service.dart`
  - [ ] Initialize AudioPlayer in constructor
  - [ ] Implement playUrl(url, episodeId)
  - [ ] Implement pause() and resume()
  - [ ] Implement seek(duration)
  - [ ] Implement skipForward() and skipBackward()
  - [ ] Implement skipAd(endTime)
  - [ ] Add listeners for position, duration, playing state
  - [ ] Extend ChangeNotifier to notify UI on state changes
- [ ] Test audio playback

### Podcast Feed Parsing
- [ ] Create `lib/services/podcast_service.dart`
  - [ ] Implement fetchFeedEpisodes(feedUrl, podcastId)
  - [ ] Parse RSS/Atom feeds with webfeed
  - [ ] Extract audio URL from enclosure
  - [ ] Extract duration from iTunes tags
  - [ ] Extract image URL
  - [ ] Handle errors gracefully
  - [ ] Save episodes to database

---

## Week 3-4: Silence Detection

### Core Algorithm
- [ ] Create `lib/services/silence_detector.dart`
  - [ ] Implement detectSilentSegments(audioLevels, sampleRate)
  - [ ] Convert audio to dB: 20 * log(level)
  - [ ] Identify regions below -40dB threshold
  - [ ] Merge contiguous silence
  - [ ] Filter by duration (2-180 seconds)
  - [ ] Calculate confidence scores (0-1)
  - [ ] Return list of SilentSegment
- [ ] Create unit tests
  - [ ] Test with synthetic audio
  - [ ] Test with podcast audio
  - [ ] Verify accuracy ~85%+ on known ads
  - [ ] Test edge cases

### Integration with Audio
- [ ] Hook silence detection into AudioService
  - [ ] After audio loaded, run detection
  - [ ] Store results in episode.adSegments
  - [ ] Save to database
  - [ ] Load cached results on replay
- [ ] Add auto-skip feature

---

## Week 4+: UI & Polish

### Theme & Design
- [ ] Create `lib/theme/theme.dart`
  - [ ] Define Material 3 color scheme (blue seed)
  - [ ] Define typography
  - [ ] Define component styles
- [ ] Create dark theme variant

### Home Screen (Library)
- [ ] Create `lib/screens/home_screen.dart`
  - [ ] Display list of subscribed podcasts
  - [ ] Show podcast artwork
  - [ ] Show podcast title & episode count
  - [ ] Handle loading/error states
- [ ] Create `lib/widgets/podcast_tile.dart`
  - [ ] Reusable podcast card widget
  - [ ] Cached image with placeholder
  - [ ] Tap to show episodes

### Now Playing Screen
- [ ] Create `lib/screens/now_playing_screen.dart`
  - [ ] Display episode artwork (large)
  - [ ] Show title & podcast name
  - [ ] Show progress bar with current position / duration
  - [ ] Play/pause button (prominent)
  - [ ] Previous/next buttons
  - [ ] Skip forward/backward (15s)
  - [ ] Speed control (0.75x, 1.0x, 1.25x, 1.5x, 2.0x)
  - [ ] Show skip ads button (if ads detected)
  - [ ] Show detected ad segments on timeline

### Settings Screen
- [ ] Create `lib/screens/settings_screen.dart`
  - [ ] Toggle auto-skip ads
  - [ ] Adjust silence detection sensitivity
  - [ ] Download quality (low, medium, high)
  - [ ] Clear cache
  - [ ] About & version info

### Search Screen
- [ ] Create `lib/screens/search_screen.dart`
  - [ ] Search bar for podcast discovery
  - [ ] Integrate ListenNotes API (free tier) OR Apple Podcasts API
  - [ ] Display search results
  - [ ] Subscribe button
  - [ ] Loading states

---

## Testing & Validation

### Unit Tests
- [ ] Test silence detection accuracy
- [ ] Test database operations
- [ ] Test podcast parsing

### Integration Tests
- [ ] Full app flow
  - [ ] Subscribe to podcast
  - [ ] Load episodes
  - [ ] Play episode
  - [ ] Silence detection runs
  - [ ] Auto-skip works

### Manual Testing
- [ ] Test on iOS device/emulator
- [ ] Test on Android device/emulator
- [ ] Real podcast testing

---

## Success Criteria

✅ Phase 1 MVP is complete when:
- Podcast library works (subscribe/unsubscribe)
- Audio playback is stable (no crashes)
- Silence detection accuracy >85% on common podcasts
- App can run offline after first load
- <100MB memory usage
- <80MB APK size
- 50+ beta testers can use app without issues
- Product Hunt launch ready

---

**Last Updated**: Dec 24, 2024