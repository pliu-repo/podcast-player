# Podcast Player - Flutter Project Setup Guide

## Quick Start (When You Have Desktop Access)

```bash
# 1. Create the project
flutter create podcast_player

# 2. Navigate to project
cd podcast_player

# 3. Add dependencies (replace pubspec.yaml contents)
# See pubspec.yaml file below

# 4. Get packages
flutter pub get

# 5. Run app
flutter run
```

## Project Structure

```
podcast_player/
├── lib/
│   ├── main.dart                 # App entry point
│   ├── models/
│   │   ├── podcast.dart          # Podcast data model
│   │   └── episode.dart          # Episode data model
│   ├── services/
│   │   ├── podcast_service.dart  # RSS feed parsing
│   │   ├── audio_service.dart    # Playback & audio control
│   │   ├── silence_detector.dart # Silence detection algorithm
│   │   └── database_service.dart # SQLite operations
│   ├── screens/
│   │   ├── home_screen.dart      # Main library view
│   │   ├── now_playing_screen.dart # Playback screen
│   │   ├── search_screen.dart    # Podcast discovery
│   │   └── settings_screen.dart  # App settings
│   ├── widgets/
│   │   ├── podcast_tile.dart     # Reusable podcast widget
│   │   └── now_playing_bar.dart  # Mini player bar
│   └── theme/
│       └── theme.dart            # Material Design theme
├── test/
│   └── silence_detection_test.dart
├── pubspec.yaml                  # Dependencies
├── android/                      # Android config (auto-generated)
└── ios/                          # iOS config (auto-generated)
```

## File Templates

### pubspec.yaml
```yaml
name: podcast_player
description: AI-powered podcast player with smart ad-skipping.

version: 1.0.0+1

environment:
  sdk: '>=3.0.0 <4.0.0'

dependencies:
  flutter:
    sdk: flutter
  
  # Audio playback
  just_audio: ^0.9.36
  audio_session: ^0.1.16
  
  # Podcast feed parsing
  webfeed: ^0.7.0
  http: ^1.1.0
  
  # Local database
  sqflite: ^2.3.0
  path_provider: ^2.1.0
  
  # UI & state management
  provider: ^6.0.0
  cached_network_image: ^3.3.0
  
  # Utilities
  intl: ^0.19.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_linter: ^2.0.0

flutter:
  uses-material-design: true
```

### lib/main.dart
```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'theme/theme.dart';
import 'services/audio_service.dart';
import 'services/database_service.dart';
import 'screens/home_screen.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await DatabaseService.initialize();
  runApp(const PodcastPlayerApp());
}

class PodcastPlayerApp extends StatelessWidget {
  const PodcastPlayerApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => AudioService()),
      ],
      child: MaterialApp(
        title: 'Podcast Player',
        theme: appTheme,
        home: const HomeScreen(),
      ),
    );
  }
}
```

### lib/models/podcast.dart
```dart
class Podcast {
  final String id;
  final String title;
  final String description;
  final String imageUrl;
  final String feedUrl;
  final DateTime subscribedAt;

  Podcast({
    required this.id,
    required this.title,
    required this.description,
    required this.imageUrl,
    required this.feedUrl,
    required this.subscribedAt,
  });

  Map<String, dynamic> toMap() {
    return {
      'id': id,
      'title': title,
      'description': description,
      'imageUrl': imageUrl,
      'feedUrl': feedUrl,
      'subscribedAt': subscribedAt.toIso8601String(),
    };
  }

  factory Podcast.fromMap(Map<String, dynamic> map) {
    return Podcast(
      id: map['id'],
      title: map['title'],
      description: map['description'],
      imageUrl: map['imageUrl'],
      feedUrl: map['feedUrl'],
      subscribedAt: DateTime.parse(map['subscribedAt']),
    );
  }
}
```

### lib/models/episode.dart
```dart
class Episode {
  final String id;
  final String podcastId;
  final String title;
  final String description;
  final String audioUrl;
  final DateTime pubDate;
  final Duration duration;
  final String? imageUrl;
  bool isDownloaded;
  Duration? currentPosition;
  
  // Ad skip markers
  List<AdSegment> adSegments;

  Episode({
    required this.id,
    required this.podcastId,
    required this.title,
    required this.description,
    required this.audioUrl,
    required this.pubDate,
    required this.duration,
    this.imageUrl,
    this.isDownloaded = false,
    this.currentPosition,
    this.adSegments = const [],
  });

  Map<String, dynamic> toMap() {
    return {
      'id': id,
      'podcastId': podcastId,
      'title': title,
      'description': description,
      'audioUrl': audioUrl,
      'pubDate': pubDate.toIso8601String(),
      'duration': duration.inMilliseconds,
      'imageUrl': imageUrl,
      'isDownloaded': isDownloaded ? 1 : 0,
      'currentPosition': currentPosition?.inMilliseconds,
    };
  }

  factory Episode.fromMap(Map<String, dynamic> map) {
    return Episode(
      id: map['id'],
      podcastId: map['podcastId'],
      title: map['title'],
      description: map['description'],
      audioUrl: map['audioUrl'],
      pubDate: DateTime.parse(map['pubDate']),
      duration: Duration(milliseconds: map['duration']),
      imageUrl: map['imageUrl'],
      isDownloaded: map['isDownloaded'] == 1,
      currentPosition: map['currentPosition'] != null 
          ? Duration(milliseconds: map['currentPosition'])
          : null,
    );
  }
}

class AdSegment {
  final Duration startTime;
  final Duration endTime;
  final String detectionMethod; // 'silence', 'ai', 'manual'

  AdSegment({
    required this.startTime,
    required this.endTime,
    required this.detectionMethod,
  });
}
```

### lib/services/silence_detector.dart
```dart
import 'package:just_audio/just_audio.dart';
import 'dart:math' as math;

class SilenceDetector {
  // Silence detection parameters
  static const double silenceThreshold = -40.0; // dB
  static const int minSilenceDuration = 2000; // ms (2 seconds)
  static const int maxAdLength = 180000; // ms (3 minutes)

  /// Detect silent segments in audio
  /// Returns list of time ranges that appear to be ads (silent segments)
  static List<SilentSegment> detectSilentSegments(
    List<double> audioLevels,
    int sampleRate,
  ) {
    List<SilentSegment> silentSegments = [];
    int? silenceStartSample;

    for (int i = 0; i < audioLevels.length; i++) {
      double level = audioLevels[i];
      
      // Convert linear amplitude to dB
      double levelDb = 20 * math.log(level + 1e-10) / math.ln2 / 3.321928094887362;

      if (levelDb < silenceThreshold) {
        // Start of potential silence
        silenceStartSample ??= i;
      } else if (silenceStartSample != null) {
        // End of silence
        int silenceDuration = ((i - silenceStartSample) / sampleRate * 1000).toInt();

        if (silenceDuration >= minSilenceDuration &&
            silenceDuration <= maxAdLength) {
          int startMs = ((silenceStartSample / sampleRate) * 1000).toInt();
          int endMs = ((i / sampleRate) * 1000).toInt();

          silentSegments.add(
            SilentSegment(
              startTime: Duration(milliseconds: startMs),
              endTime: Duration(milliseconds: endMs),
              confidence: calculateConfidence(silenceDuration),
            ),
          );
        }

        silenceStartSample = null;
      }
    }

    return silentSegments;
  }

  /// Calculate confidence score (0-1) based on duration
  static double calculateConfidence(int durationMs) {
    // Higher confidence for 2-5 second segments (typical ads)
    if (durationMs >= 2000 && durationMs <= 5000) return 0.9;
    if (durationMs >= 1500 && durationMs <= 7000) return 0.7;
    return 0.5;
  }
}

class SilentSegment {
  final Duration startTime;
  final Duration endTime;
  final double confidence; // 0-1

  SilentSegment({
    required this.startTime,
    required this.endTime,
    required this.confidence,
  });

  Duration get duration => endTime - startTime;
}
```

### lib/services/database_service.dart
```dart
import 'package:sqflite/sqflite.dart';
import 'package:path/path.dart';
import '../models/podcast.dart';
import '../models/episode.dart';

class DatabaseService {
  static Database? _database;

  static Future<void> initialize() async {
    _database ??= await _initDatabase();
  }

  static Future<Database> _initDatabase() async {
    String path = join(await getDatabasesPath(), 'podcast_player.db');
    return openDatabase(
      path,
      version: 1,
      onCreate: _createTables,
    );
  }

  static Future<void> _createTables(Database db, int version) async {
    // Podcasts table
    await db.execute('''
      CREATE TABLE podcasts (
        id TEXT PRIMARY KEY,
        title TEXT NOT NULL,
        description TEXT,
        imageUrl TEXT,
        feedUrl TEXT NOT NULL,
        subscribedAt TEXT NOT NULL
      )
    ''');

    // Episodes table
    await db.execute('''
      CREATE TABLE episodes (
        id TEXT PRIMARY KEY,
        podcastId TEXT NOT NULL,
        title TEXT NOT NULL,
        description TEXT,
        audioUrl TEXT NOT NULL,
        pubDate TEXT NOT NULL,
        duration INTEGER NOT NULL,
        imageUrl TEXT,
        isDownloaded INTEGER DEFAULT 0,
        currentPosition INTEGER,
        FOREIGN KEY (podcastId) REFERENCES podcasts(id)
      )
    ''');

    // Ad segments table
    await db.execute('''
      CREATE TABLE ad_segments (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        episodeId TEXT NOT NULL,
        startTime INTEGER NOT NULL,
        endTime INTEGER NOT NULL,
        detectionMethod TEXT NOT NULL,
        FOREIGN KEY (episodeId) REFERENCES episodes(id)
      )
    ''');
  }

  // Podcast operations
  static Future<void> insertPodcast(Podcast podcast) async {
    await _database?.insert('podcasts', podcast.toMap(),
        conflictAlgorithm: ConflictAlgorithm.replace);
  }

  static Future<List<Podcast>> getAllPodcasts() async {
    final List<Map<String, dynamic>> maps =
        await _database?.query('podcasts') ?? [];
    return List.generate(maps.length, (i) => Podcast.fromMap(maps[i]));
  }

  static Future<void> deletePodcast(String id) async {
    await _database?.delete('podcasts', where: 'id = ?', whereArgs: [id]);
  }

  // Episode operations
  static Future<void> insertEpisode(Episode episode) async {
    await _database?.insert('episodes', episode.toMap(),
        conflictAlgorithm: ConflictAlgorithm.replace);
  }

  static Future<List<Episode>> getEpisodesByPodcast(String podcastId) async {
    final List<Map<String, dynamic>> maps = await _database?.query('episodes',
            where: 'podcastId = ?',
            whereArgs: [podcastId],
            orderBy: 'pubDate DESC') ??
        [];
    return List.generate(maps.length, (i) => Episode.fromMap(maps[i]));
  }

  static Future<Episode?> getEpisode(String id) async {
    final List<Map<String, dynamic>> maps =
        await _database?.query('episodes', where: 'id = ?', whereArgs: [id]) ??
            [];
    if (maps.isNotEmpty) {
      return Episode.fromMap(maps[0]);
    }
    return null;
  }

  static Future<void> updateEpisodePosition(
      String episodeId, Duration position) async {
    await _database?.update(
      'episodes',
      {'currentPosition': position.inMilliseconds},
      where: 'id = ?',
      whereArgs: [episodeId],
    );
  }
}
```

### lib/services/audio_service.dart
```dart
import 'package:flutter/foundation.dart';
import 'package:just_audio/just_audio.dart';

class AudioService extends ChangeNotifier {
  late AudioPlayer _audioPlayer;
  
  Duration _currentPosition = Duration.zero;
  Duration _duration = Duration.zero;
  bool _isPlaying = false;
  String? _currentEpisodeId;

  AudioService() {
    _audioPlayer = AudioPlayer();
    _setupListeners();
  }

  void _setupListeners() {
    _audioPlayer.positionStream.listen((position) {
      _currentPosition = position;
      notifyListeners();
    });

    _audioPlayer.durationStream.listen((duration) {
      _duration = duration ?? Duration.zero;
      notifyListeners();
    });

    _audioPlayer.playingStream.listen((isPlaying) {
      _isPlaying = isPlaying;
      notifyListeners();
    });
  }

  // Getters
  Duration get currentPosition => _currentPosition;
  Duration get duration => _duration;
  bool get isPlaying => _isPlaying;
  String? get currentEpisodeId => _currentEpisodeId;

  // Playback controls
  Future<void> playUrl(String url, String episodeId) async {
    try {
      _currentEpisodeId = episodeId;
      await _audioPlayer.setUrl(url);
      await _audioPlayer.play();
      notifyListeners();
    } catch (e) {
      debugPrint('Error playing audio: $e');
    }
  }

  Future<void> pause() async {
    await _audioPlayer.pause();
    notifyListeners();
  }

  Future<void> resume() async {
    await _audioPlayer.play();
    notifyListeners();
  }

  Future<void> seek(Duration position) async {
    await _audioPlayer.seek(position);
    notifyListeners();
  }

  Future<void> skipForward({Duration amount = const Duration(seconds: 15)}) async {
    final newPosition = _currentPosition + amount;
    await seek(newPosition);
  }

  Future<void> skipBackward({Duration amount = const Duration(seconds: 15)}) async {
    final newPosition = _currentPosition - amount;
    await seek(newPosition > Duration.zero ? newPosition : Duration.zero);
  }

  /// Skip to end of ad segment (auto-skip ads)
  Future<void> skipAd(Duration endTime) async {
    await seek(endTime);
  }

  @override
  void dispose() {
    _audioPlayer.dispose();
    super.dispose();
  }
}
```

### lib/services/podcast_service.dart
```dart
import 'package:webfeed/webfeed.dart';
import 'package:http/http.dart' as http;
import '../models/podcast.dart';
import '../models/episode.dart';
import 'database_service.dart';

class PodcastService {
  static const Duration cacheDuration = Duration(hours: 24);

  /// Fetch and parse RSS feed
  static Future<List<Episode>> fetchFeedEpisodes(String feedUrl, String podcastId) async {
    try {
      final response = await http.get(Uri.parse(feedUrl))
          .timeout(const Duration(seconds: 30));

      if (response.statusCode != 200) {
        throw Exception('Failed to fetch feed: ${response.statusCode}');
      }

      final rssFeed = RssFeed.parse(response.body);
      List<Episode> episodes = [];

      for (var item in rssFeed.items ?? []) {
        final episode = Episode(
          id: item.guid ?? item.link ?? '${podcastId}_${item.pubDate}',
          podcastId: podcastId,
          title: item.title ?? 'Unknown Episode',
          description: item.description ?? '',
          audioUrl: _extractAudioUrl(item),
          pubDate: item.pubDate ?? DateTime.now(),
          duration: _extractDuration(item),
          imageUrl: item.itunes?.image?.href,
        );
        
        episodes.add(episode);
        await DatabaseService.insertEpisode(episode);
      }

      return episodes;
    } catch (e) {
      debugPrint('Error fetching feed: $e');
      return [];
    }
  }

  static String _extractAudioUrl(RssItem item) {
    // Check enclosure first (standard RSS)
    if (item.enclosure?.url != null) {
      return item.enclosure!.url!;
    }
    
    // Fallback to link
    return item.link ?? '';
  }

  static Duration _extractDuration(RssItem item) {
    final durationStr = item.itunes?.duration;
    if (durationStr != null) {
      // Handle format: "1:23:45" or "1234" (seconds)
      final parts = durationStr.split(':');
      if (parts.length == 3) {
        return Duration(
          hours: int.parse(parts[0]),
          minutes: int.parse(parts[1]),
          seconds: int.parse(parts[2]),
        );
      } else if (parts.length == 2) {
        return Duration(
          minutes: int.parse(parts[0]),
          seconds: int.parse(parts[1]),
        );
      } else {
        return Duration(seconds: int.parse(durationStr));
      }
    }
    return Duration.zero;
  }

  /// Subscribe to podcast
  static Future<void> subscribeToPodcast(String feedUrl, {
    required String title,
    required String description,
    required String imageUrl,
  }) async {
    final podcast = Podcast(
      id: feedUrl.hashCode.toString(),
      title: title,
      description: description,
      imageUrl: imageUrl,
      feedUrl: feedUrl,
      subscribedAt: DateTime.now(),
    );

    await DatabaseService.insertPodcast(podcast);
    await fetchFeedEpisodes(feedUrl, podcast.id);
  }
}
```

### lib/screens/home_screen.dart
```dart
import 'package:flutter/material.dart';
import '../services/database_service.dart';
import '../models/podcast.dart';
import '../widgets/podcast_tile.dart';

class HomeScreen extends StatefulWidget {
  const HomeScreen({Key? key}) : super(key: key);

  @override
  State<HomeScreen> createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  late Future<List<Podcast>> _podcastsFuture;

  @override
  void initState() {
    super.initState();
    _podcastsFuture = DatabaseService.getAllPodcasts();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Podcasts'),
        elevation: 0,
      ),
      body: FutureBuilder<List<Podcast>>(
        future: _podcastsFuture,
        builder: (context, snapshot) {
          if (snapshot.connectionState == ConnectionState.waiting) {
            return const Center(child: CircularProgressIndicator());
          }

          if (snapshot.hasError) {
            return Center(child: Text('Error: ${snapshot.error}'));
          }

          final podcasts = snapshot.data ?? [];

          if (podcasts.isEmpty) {
            return Center(
              child: Column(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  const Text('No podcasts yet'),
                  const SizedBox(height: 16),
                  ElevatedButton(
                    onPressed: () {
                      // Navigate to search
                    },
                    child: const Text('Search Podcasts'),
                  ),
                ],
              ),
            );
          }

          return ListView.builder(
            itemCount: podcasts.length,
            itemBuilder: (context, index) {
              return Text(podcasts[index].title);
            },
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          // Navigate to search screen
        },
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

### lib/theme/theme.dart
```dart
import 'package:flutter/material.dart';

final ThemeData appTheme = ThemeData(
  useMaterial3: true,
  colorScheme: ColorScheme.fromSeed(
    seedColor: Colors.blue,
    brightness: Brightness.light,
  ),
  appBarTheme: const AppBarTheme(
    centerTitle: false,
    elevation: 0,
  ),
);

final ThemeData darkTheme = ThemeData(
  useMaterial3: true,
  colorScheme: ColorScheme.fromSeed(
    seedColor: Colors.blue,
    brightness: Brightness.dark,
  ),
);
```

## Next Steps

1. Create Flutter project: `flutter create podcast_player`
2. Copy these files into the appropriate directories
3. Run `flutter pub get`
4. Run `flutter run` to test

## Dependencies Overview

- **just_audio**: Audio playback engine
- **webfeed**: RSS/Atom feed parsing  
- **sqflite**: Local database
- **provider**: State management
- **cached_network_image**: Image caching
- **http**: HTTP requests

## Development Checklist (Phase 1)

- [ ] Project setup complete
- [ ] Podcast feed parsing working
- [ ] Audio playback functional
- [ ] Silence detection algorithm implemented
- [ ] Local database operations working
- [ ] Home screen displaying podcasts
- [ ] Now-playing screen with controls
- [ ] Settings screen with skip sensitivity slider