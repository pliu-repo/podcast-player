# Architecture & Technical Guide

## System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Flutter UI Layer                      │
├─────────────────────────────────────────────────────────┤
│  Home Screen │ Now Playing │ Search │ Settings           │
├─────────────────────────────────────────────────────────┤
│           State Management (Provider)                    │
├─────────────────────────────────────────────────────────┤
│                   Service Layer                          │
│  ┌────────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐ │
│  │ AudioServ  │  │PodcastServ│  │DatabaseServ │SilenceD  │
│  └────────────┘  └──────────┘  └──────────┘  └────────┘ │
├─────────────────────────────────────────────────────────┤
│              Data Layer & External APIs                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐               │
│  │ SQLite   │  │just_audio│  │ RSS Feeds│               │
│  └──────────┘  └──────────┘  └──────────┘               │
└─────────────────────────────────────────────────────────┘
```

## Module Responsibilities

### UI Layer (lib/screens, lib/widgets)
- Display podcast library
- Show now-playing controls
- Handle user interactions
- Reflect audio state changes

### Service Layer (lib/services)
- **AudioService**: Manages playback state, communicates with just_audio
- **PodcastService**: Fetches and parses RSS feeds
- **DatabaseService**: CRUD operations on SQLite
- **SilenceDetector**: Analyzes audio for silence/ads

### Data Models (lib/models)
- **Podcast**: Contains title, description, feed URL, subscribed date
- **Episode**: Contains audio URL, duration, ad segments
- **AdSegment**: Represents a detected or marked ad (time range + method)

## Silence Detection Algorithm

### How It Works

1. **Audio Level Analysis**
   - Convert audio samples to dB values
   - Compare against silence threshold (-40dB)
   - Identify silent regions

2. **Segment Detection**
   - Merge contiguous silence into segments
   - Filter by duration (2-180 seconds = typical ad length)
   - Calculate confidence score based on duration

3. **Confidence Scoring**
   - 2-5 seconds: 90% confidence (typical ad)
   - 1.5-7 seconds: 70% confidence (possible ad)
   - Other: 50% confidence (suspicious)

## State Management with Provider

### Key Services (ChangeNotifier)

```dart
class AudioService extends ChangeNotifier {
  Duration _currentPosition;      // Auto-notifies listeners
  bool _isPlaying;               // Auto-notifies on change
  List<AdSegment> _adSegments;   // Auto-notifies when updated
  
  void skipAd(Duration endTime) {
    seek(endTime);
    notifyListeners();  // UI rebuilds automatically
  }
}
```

## Database Schema

### podcasts table
```sql
id (TEXT, PRIMARY KEY)
title (TEXT)
description (TEXT)
imageUrl (TEXT)
feedUrl (TEXT) - Used to refresh episodes
subscribedAt (TEXT) - ISO 8601 timestamp
```

### episodes table
```sql
id (TEXT, PRIMARY KEY)
podcastId (TEXT, FOREIGN KEY)
title (TEXT)
description (TEXT)
audioUrl (TEXT) - Actual audio file location
pubDate (TEXT) - Original publish date
duration (INTEGER) - Milliseconds
imageUrl (TEXT)
isDownloaded (INTEGER) - 0 or 1
currentPosition (INTEGER) - User's last position in ms
```

### ad_segments table
```sql
id (INTEGER, PRIMARY KEY AUTO)
episodeId (TEXT, FOREIGN KEY)
startTime (INTEGER) - Milliseconds
endTime (INTEGER) - Milliseconds
detectionMethod (TEXT) - 'silence', 'ai', 'manual'
```

## Security & Privacy

### Local-First Design
- All processing on device
- Database encrypted at rest (use sqflite_common_ffi with encryption)
- No tracking of skip behavior
- No audio sent to servers (unless user enables premium)

### Feed URLs
- Sanitize URLs before fetching
- Validate SSL certificates
- Handle malicious XML gracefully

---

**Last Updated**: Dec 24, 2024