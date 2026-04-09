# CLAUDE.md — Twende Mobile

> This file is the single source of truth for Claude Code when building Twende mobile apps.
> Read it fully before writing any code. Each package also has its own `CLAUDE.md`
> with package-specific details — read both this file and the relevant package file.

---

## 1. What is Twende?

Twende ("Let's Go" in Swahili) is a **transport platform** for African markets, launching
first in **Tanzania**. Three service categories: **ride-hailing**, **charter transport**,
and **cargo/freight**. The backend is a Java/Spring Boot microservices monorepo at
`twende-platform`. This repo contains the **Flutter mobile apps**.

---

## 2. Repository Structure

Melos monorepo with 3 packages:

```
twende-mobile/
├── CLAUDE.md                         # This file (architecture, conventions)
├── melos.yaml                        # Melos workspace config
├── .gitignore
├── .env.example                      # API URLs template
├── packages/
│   ├── twende_core/                  # Shared package (models, API client, theme, i18n)
│   │   ├── CLAUDE.md                 # Core package details
│   │   ├── lib/
│   │   │   ├── src/
│   │   │   │   ├── network/          # Dio client, WebSocket, interceptors
│   │   │   │   ├── models/           # Shared freezed models
│   │   │   │   ├── theme/            # Light + dark themes, Twende branding
│   │   │   │   ├── l10n/             # Swahili + English ARB files
│   │   │   │   ├── storage/          # Secure storage wrapper
│   │   │   │   ├── providers/        # Shared Riverpod providers
│   │   │   │   ├── widgets/          # Shared UI components
│   │   │   │   └── utils/            # Formatters, validators
│   │   │   └── twende_core.dart      # Barrel export
│   │   ├── test/
│   │   └── pubspec.yaml
│   │
│   ├── twende_rider/                 # Rider app
│   │   ├── CLAUDE.md                 # Rider features, screens, flows
│   │   ├── lib/
│   │   │   ├── features/             # Feature-first modules
│   │   │   ├── app.dart              # MaterialApp.router, theme, GoRouter
│   │   │   └── main.dart             # Entry point, ProviderScope
│   │   ├── test/
│   │   │   ├── unit/                 # Unit tests
│   │   │   └── widget/              # Widget tests
│   │   ├── integration_test/         # Integration tests
│   │   ├── android/
│   │   ├── ios/
│   │   └── pubspec.yaml
│   │
│   └── twende_driver/                # Driver app
│       ├── CLAUDE.md                 # Driver features, screens, flows
│       ├── lib/
│       │   ├── features/
│       │   ├── app.dart
│       │   └── main.dart
│       ├── test/
│       │   ├── unit/
│       │   └── widget/
│       ├── integration_test/
│       ├── android/
│       ├── ios/
│       └── pubspec.yaml
```

---

## 3. Technology Stack

| Technology | Version | Purpose |
|---|---|---|
| Flutter | 3.41.6 | Framework |
| Dart | 3.11.x | Language |
| Riverpod | 2.6.x | State management |
| riverpod_generator | 2.6.x | Riverpod code generation |
| Dio | 5.7.x | HTTP client |
| web_socket_channel | 3.0.x | WebSocket for real-time location |
| google_maps_flutter | 2.10.x | Maps |
| geolocator | 13.x | GPS location |
| firebase_messaging | 15.x | FCM push notifications |
| firebase_core | 3.x | Firebase initialization |
| go_router | 14.x | Navigation/routing |
| flutter_secure_storage | 9.x | JWT token persistence |
| freezed | 2.5.x | Immutable model code generation |
| json_serializable | 6.8.x | JSON serialization code generation |
| intl | 0.19.x | Internationalization |
| flutter_local_notifications | 18.x | Display local notifications |
| permission_handler | 11.x | Location/notification permissions |
| image_picker | 1.1.x | Document/photo upload (driver) |
| cached_network_image | 3.4.x | Cached profile images |

---

## 4. Platform Targets

| Platform | Minimum Version |
|---|---|
| Android | 9.0 (API 28) |
| iOS | 16.0 |

Set in each app's platform config:
- Android: `minSdkVersion 28` in `android/app/build.gradle`
- iOS: `platform :ios, '16.0'` in `ios/Podfile` and deployment target in Xcode

---

## 5. Architecture: Feature-First Clean Architecture

### Three Layers Per Feature

```
┌─────────────────────────────────────────┐
│          Presentation Layer              │
│  Screens (widgets) → Providers          │
│  Widgets ONLY talk to providers         │
│  Never import data layer directly       │
├─────────────────────────────────────────┤
│            Domain Layer                  │
│  Models (freezed, immutable)            │
│  State classes                          │
│  NO dependencies on data or Flutter     │
├─────────────────────────────────────────┤
│             Data Layer                   │
│  Repositories (Dio HTTP, WebSocket)     │
│  DTOs → Domain model mapping            │
│  Local storage access                   │
└─────────────────────────────────────────┘
```

**Dependency rule:** Presentation → Domain ← Data. Domain depends on nothing.

### Feature Module Structure

Every feature follows this structure:

```
features/
└── ride/
    ├── data/
    │   └── ride_repository.dart       # API calls via Dio
    ├── domain/
    │   ├── ride_model.dart            # @freezed immutable model
    │   └── ride_state.dart            # Feature state (sealed class)
    └── presentation/
        ├── providers/
        │   └── ride_provider.dart     # @riverpod AsyncNotifier
        ├── screens/
        │   ├── ride_request_screen.dart
        │   └── ride_tracking_screen.dart
        └── widgets/
            └── vehicle_card.dart      # Feature-specific widgets
```

---

## 6. State Management: Riverpod

### Provider Types

| Use case | Provider type |
|---|---|
| Simple computed value | `@riverpod` function |
| Async data fetch (one-time) | `@riverpod` function returning `Future<T>` |
| Async data with mutations | `@riverpod` class extending `AsyncNotifier<T>` |
| Real-time stream (WebSocket) | `@riverpod` function returning `Stream<T>` |
| Global singleton (Dio, storage) | `@Riverpod(keepAlive: true)` |

### Standard Pattern: AsyncNotifier

```dart
@riverpod
class RideNotifier extends _$RideNotifier {
  @override
  FutureOr<RideState> build() => RideState.initial();

  Future<void> requestRide(CreateRideRequest request) async {
    state = const AsyncLoading();
    state = await AsyncValue.guard(() async {
      final repo = ref.read(rideRepositoryProvider);
      final ride = await repo.createRide(request);
      return RideState.requested(ride);
    });
  }
}
```

### Rules

- **Never use `StateProvider` or `StateNotifierProvider`** — use `@riverpod` code generation only
- **Never put business logic in widgets** — all logic lives in providers or repositories
- **Use `ref.watch` in widgets**, `ref.read` in callbacks/event handlers
- **Use `ref.listen`** for side effects (navigation, snackbars)
- **Dispose happens automatically** — Riverpod handles lifecycle

---

## 7. Network Layer

### Dio Client

```dart
// twende_core/lib/src/network/dio_client.dart
@Riverpod(keepAlive: true)
Dio dio(Ref ref) {
  final dio = Dio(BaseOptions(
    baseUrl: Env.apiBaseUrl,    // e.g. https://api.twende.co.tz
    connectTimeout: const Duration(seconds: 10),
    receiveTimeout: const Duration(seconds: 10),
    headers: {'Accept': 'application/json'},
  ));
  dio.interceptors.add(ref.read(authInterceptorProvider));
  return dio;
}
```

### Auth Interceptor

```dart
// On every request: read JWT from secure storage, add Authorization header
// On 401 response: attempt token refresh via /oauth2/token
// On refresh success: retry original request with new token
// On refresh failure: clear tokens, navigate to login
```

### API Response Mapping

The backend always returns `ApiResponse<T>`:
```json
{ "success": true, "data": { ... }, "message": null, "timestamp": "..." }
```

```dart
@freezed
class ApiResponse<T> with _$ApiResponse<T> {
  const factory ApiResponse({
    required bool success,
    String? message,
    T? data,
    DateTime? timestamp,
  }) = _ApiResponse<T>;

  factory ApiResponse.fromJson(
    Map<String, dynamic> json,
    T Function(Object?) fromJsonT,
  ) => _$ApiResponseFromJson(json, fromJsonT);
}
```

### Repository Pattern

```dart
class RideRepository {
  final Dio _dio;
  RideRepository(this._dio);

  Future<RideModel> createRide(CreateRideRequest request) async {
    final response = await _dio.post('/api/v1/rides', data: request.toJson());
    final apiResponse = ApiResponse<RideModel>.fromJson(
      response.data, (json) => RideModel.fromJson(json as Map<String, dynamic>),
    );
    if (!apiResponse.success) throw ApiException(apiResponse.message ?? 'Failed');
    return apiResponse.data!;
  }
}
```

---

## 8. WebSocket (Real-Time Location)

### Connection

```
ws://{host}/ws/location?token={jwt}
```

JWT is passed as a query parameter. The location-service validates it on handshake.

### Driver App → Server

```json
{
  "type": "LOCATION_UPDATE",
  "latitude": -6.7924,
  "longitude": 39.2083,
  "bearing": 45,
  "speedKmh": 32,
  "timestamp": "2026-04-07T10:30:00Z"
}
```

Driver app sends this every 3 seconds when online.

### Server → Rider App

```json
{
  "type": "DRIVER_LOCATION",
  "rideId": "uuid",
  "latitude": -6.7924,
  "longitude": 39.2083,
  "bearing": 45,
  "estimatedArrivalSeconds": 180
}
```

### WebSocket Provider

```dart
@riverpod
Stream<DriverLocation> driverLocationStream(Ref ref, String rideId) {
  final wsClient = ref.read(webSocketClientProvider);
  return wsClient.connect().where((msg) => msg.rideId == rideId);
}
```

### Rules

- Auto-reconnect on disconnect (exponential backoff: 1s, 2s, 4s, 8s, max 30s)
- Send PING every 30 seconds, expect PONG
- Close connection when leaving tracking screen
- Driver app: send location updates only when status is ONLINE

---

## 9. Google Maps

### Custom Map Style

Use a custom JSON map style for Twende branding. Load from assets:

```dart
final String mapStyle = await rootBundle.loadString('assets/map_style.json');
GoogleMap(
  style: mapStyle,
  // ...
)
```

Store the style JSON in `twende_core/assets/map_style.json`. Both apps use the same style.

### Map Features

- Driver marker (custom icon) updates in real-time from WebSocket
- Route polyline (decoded from backend response)
- Pickup/dropoff markers
- Camera follows driver during active ride
- Cluster markers for nearby drivers on home screen (rider app)

---

## 10. Localization (i18n)

### Setup

English (`en`, primary) + Swahili (`sw`) from day one using Flutter's `intl` package with ARB files.

```
twende_core/lib/src/l10n/
├── app_sw.arb          # Swahili translations
├── app_en.arb          # English translations (fallback)
└── l10n.dart           # Generated — do not edit
```

### Usage

```dart
Text(context.l10n.rideRequested)       // "Safari imeombwa" or "Ride requested"
Text(context.l10n.fareAmount(3500))     // "TSh 3,500" or "TZS 3,500"
```

### Rules

- **English is the primary language** — Swahili is the secondary locale
- **All user-facing strings in ARB files** — never hardcode strings in widgets
- **ARB files live in twende_core** — shared by both apps
- **App-specific strings** (e.g. driver-only labels) go in the app's own ARB files
- **Plurals and parameterized strings** use ICU message format

---

## 11. Theming

### Dual Theme (Light + Dark)

```dart
// twende_core/lib/src/theme/app_theme.dart
class TwendeTheme {
  static ThemeData light() => ThemeData(
    useMaterial3: true,
    colorScheme: ColorScheme.fromSeed(
      seedColor: TwendeColors.primary,      // Twende green
      brightness: Brightness.light,
    ),
    // Typography, component themes, etc.
  );

  static ThemeData dark() => ThemeData(
    useMaterial3: true,
    colorScheme: ColorScheme.fromSeed(
      seedColor: TwendeColors.primary,
      brightness: Brightness.dark,
    ),
  );
}
```

### Twende Brand Colors

```dart
class TwendeColors {
  static const primary = Color(0xFF00A86B);     // Twende Green
  static const secondary = Color(0xFFFFC107);   // Amber accent
  static const error = Color(0xFFE53935);
  static const surface = Color(0xFFF5F5F5);     // Light mode background
}
```

### Rules

- **Always use `Theme.of(context)` or `context.colorScheme`** — never hardcode colors
- **Material 3** — use `useMaterial3: true`
- **Theme lives in twende_core** — both apps share the same brand identity
- **System theme follows device setting** by default, with user override option

---

## 12. Navigation (GoRouter)

```dart
// Each app defines its own router
final router = GoRouter(
  initialLocation: '/',
  redirect: (context, state) {
    final isLoggedIn = ref.read(authProvider).isAuthenticated;
    if (!isLoggedIn && !state.matchedLocation.startsWith('/auth')) {
      return '/auth/login';
    }
    return null;
  },
  routes: [
    GoRoute(path: '/auth/login', builder: (_, __) => const LoginScreen()),
    GoRoute(path: '/home', builder: (_, __) => const HomeScreen()),
    GoRoute(path: '/ride/:id', builder: (_, state) =>
      RideTrackingScreen(rideId: state.pathParameters['id']!)),
    // ...
  ],
);
```

### Rules

- **GoRouter for all navigation** — no `Navigator.push` calls
- **Deep linking supported** via GoRouter path parameters
- **Auth guard** redirects to login if no valid JWT
- **Each app has its own router** — routes are different for rider vs driver

---

## 13. Push Notifications (FCM)

### Setup

Both apps register their FCM token on launch:
```
POST /api/v1/notifications/fcm-token
{ "token": "fcm-token-string", "platform": "ANDROID" | "IOS" }
```

### Handling

```dart
// Foreground: show local notification banner
FirebaseMessaging.onMessage.listen((message) {
  // Parse notification type from data payload
  // Show appropriate in-app UI (snackbar, dialog, etc.)
});

// Background/terminated: handle tap
FirebaseMessaging.onMessageOpenedApp.listen((message) {
  // Navigate to relevant screen based on data payload
});
```

### Notification Types

| Type | Action |
|---|---|
| `RIDE_STATUS` | Navigate to ride tracking screen |
| `TRIP_OTP` | Display OTP prominently (rider) |
| `REJECTION_COUNT_UPDATE` | Update counter on ride request screen |
| `FARE_BOOST_NUDGE` | Show fare boost prompt |
| `DRIVER_OFFER` | Show offer card with countdown (driver) |
| `PAYMENT_CONFIRMED` | Show payment confirmation |
| `SUBSCRIPTION_EXPIRED` | Navigate to subscription screen (driver) |
| `FREE_RIDE_EARNED` | Show celebration animation |

---

## 14. Authentication Flow

```
1. User opens app
2. Check secure storage for JWT
3. If JWT exists and not expired: navigate to home
4. If JWT expired: attempt refresh via /oauth2/token
5. If no JWT or refresh fails: show login screen
6. Login: enter phone → request OTP → verify OTP → receive JWT
7. Social login: Google/Apple → receive JWT
8. Store JWT + refresh token in flutter_secure_storage
9. If new user (isNewUser=true): navigate to registration form
```

---

## 15. Backend API Base URLs

```dart
// twende_core/lib/src/config/env.dart
class Env {
  // All requests go through the API Gateway (port 8080)
  // The gateway routes to individual services
  static const apiBaseUrl = String.fromEnvironment(
    'API_BASE_URL',
    defaultValue: 'http://localhost:8080',
  );

  static const wsBaseUrl = String.fromEnvironment(
    'WS_BASE_URL',
    defaultValue: 'ws://localhost:8087',   // location-service WebSocket
  );
}
```

### Backend Service Routing (via API Gateway)

| App endpoint | Gateway routes to |
|---|---|
| `/api/v1/auth/**` | auth-service (8081) |
| `/api/v1/rides/**` | ride-service (8085) |
| `/api/v1/locations/**` | location-service (8087) |
| `/api/v1/pricing/**` | pricing-service (8088) |
| `/api/v1/payments/**` | payment-service (8089) |
| `/api/v1/subscriptions/**` | subscription-service (8090) |
| `/api/v1/notifications/**` | notification-service (8091) |
| `/api/v1/ratings/**` | rating-service (8092) |
| `/api/v1/analytics/**` | analytics-service (8093) |
| `/api/v1/loyalty/**` | loyalty-service (8095) |
| `/api/v1/drivers/**` | driver-service (8084) |
| `/api/v1/users/**` | user-service (8083) |
| `/api/v1/config/**` | country-config-service (8082) |
| `/api/v1/marketplace/**` | matching-service (8086) |
| `/ws/location` | location-service WebSocket (8087) |

---

## 16. Testing Strategy

### Test Structure Per Package

```
test/
├── unit/                    # Pure Dart tests (no Flutter/widgets)
│   ├── models/              # Model serialization, equality
│   ├── repositories/        # Repository with mocked Dio
│   ├── providers/           # Provider logic with mocked repos
│   └── utils/               # Utility function tests
└── widget/                  # Widget tests (needs Flutter)
    ├── screens/             # Screen rendering, user interaction
    └── widgets/             # Component-level tests

integration_test/            # Full app integration tests
└── flows/
    ├── auth_flow_test.dart
    └── ride_flow_test.dart
```

### Unit Tests

Test pure logic without Flutter. Use `mockito` for mocking.

```dart
@GenerateMocks([RideRepository])
void main() {
  late MockRideRepository mockRepo;
  late ProviderContainer container;

  setUp(() {
    mockRepo = MockRideRepository();
    container = ProviderContainer(overrides: [
      rideRepositoryProvider.overrideWithValue(mockRepo),
    ]);
  });

  test('requestRide should return ride on success', () async {
    when(mockRepo.createRide(any)).thenAnswer(
      (_) async => RideModel(id: '123', status: RideStatus.requested),
    );

    final notifier = container.read(rideNotifierProvider.notifier);
    await notifier.requestRide(CreateRideRequest(...));

    final state = container.read(rideNotifierProvider);
    expect(state.value, isA<RideState>());
  });
}
```

**Rules for unit tests:**
- Test provider logic, repository methods, model serialization
- Mock all external dependencies (Dio, storage, location)
- Use `ProviderContainer` for testing Riverpod providers
- Use `@GenerateMocks` from mockito for generating mock classes
- **No widget dependencies** — pure Dart only
- Name: `{class}_test.dart`

### Widget Tests

Test UI rendering and user interaction.

```dart
void main() {
  testWidgets('LoginScreen shows OTP field after phone entry', (tester) async {
    await tester.pumpWidget(
      ProviderScope(
        overrides: [authProvider.overrideWith(() => MockAuthNotifier())],
        child: const MaterialApp(home: LoginScreen()),
      ),
    );

    await tester.enterText(find.byType(TextField), '+255712345678');
    await tester.tap(find.text('Request OTP'));
    await tester.pumpAndSettle();

    expect(find.text('Enter OTP'), findsOneWidget);
  });
}
```

**Rules for widget tests:**
- Test screen rendering, button taps, form validation
- Override providers with mocks via `ProviderScope(overrides: [...])`
- Use `pumpAndSettle` for animations
- Test both light and dark theme rendering
- Test Swahili and English locale rendering
- Name: `{screen}_test.dart`

### Integration Tests

Full app flow tests using `integration_test` package.

```dart
void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  testWidgets('Full ride flow: login → request → track → complete', (tester) async {
    await tester.pumpWidget(const TwendeRiderApp());
    // Login flow
    // Request ride
    // Track driver
    // Complete and rate
  });
}
```

**Rules for integration tests:**
- Test end-to-end user flows
- Use real app with mocked HTTP (via Dio interceptor or test server)
- Located in `integration_test/` directory (not `test/`)
- Run with: `flutter test integration_test/`

### Coverage Target

- **80% line coverage** on all packages
- Run: `melos run test` or per-package `flutter test --coverage`
- Excluded from coverage: generated files (`*.g.dart`, `*.freezed.dart`), main.dart

---

## 17. Code Generation

### Setup

All three packages use `build_runner` for code generation:

```bash
# Generate for all packages
melos run build_runner

# Generate for a single package
cd packages/twende_core && dart run build_runner build --delete-conflicting-outputs
```

### What Gets Generated

| Tool | Input | Output | Purpose |
|---|---|---|---|
| freezed | `@freezed` classes | `*.freezed.dart` | Immutable models, copyWith, equality |
| json_serializable | `@JsonSerializable` classes | `*.g.dart` | JSON fromJson/toJson |
| riverpod_generator | `@riverpod` annotations | `*.g.dart` | Typed providers |
| go_router_builder | `@TypedGoRoute` (optional) | `*.g.dart` | Type-safe routes |

### Rules

- **Never edit generated files** (`*.g.dart`, `*.freezed.dart`)
- **Generated files are gitignored** — regenerate after clone
- **Run `melos run build_runner` after changing models or providers**
- **Use `part` directive** for generated files:
  ```dart
  part 'ride_model.freezed.dart';
  part 'ride_model.g.dart';
  ```

---

## 18. Error Handling

### API Errors

```dart
class ApiException implements Exception {
  final String message;
  final int? statusCode;
  ApiException(this.message, {this.statusCode});
}
```

Map backend error responses to `ApiException`:
```dart
// In Dio error interceptor:
// 400 → "Validation failed" with field errors
// 401 → trigger token refresh or logout
// 404 → "Not found"
// 409 → "Conflict" (e.g. duplicate rating)
// 500 → "Something went wrong. Please try again."
```

### UI Error Display

```dart
// In provider consumers:
ref.listen(rideNotifierProvider, (prev, next) {
  next.whenOrNull(
    error: (error, _) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text(error.toString())),
      );
    },
  );
});
```

### Rules

- **Never show raw error messages to users** — map to user-friendly strings
- **All error strings in ARB files** for localization
- **Log errors** to console in debug mode
- **Retry logic** for transient network errors (Dio interceptor)

---

## 19. Build Commands

```bash
# Bootstrap all packages (install dependencies, link local packages)
melos bootstrap

# Run code generation
melos run build_runner

# Run all tests
melos run test

# Run analysis
melos run analyze

# Check formatting
melos run format

# Clean all packages
melos run clean

# Build rider app (Android)
cd packages/twende_rider && flutter build apk --release

# Build rider app (iOS)
cd packages/twende_rider && flutter build ios --release

# Build driver app (Android)
cd packages/twende_driver && flutter build apk --release
```

---

## 20. Global Conventions

**These apply to every file in every package. Never deviate.**

1. **Feature-first folder structure** — group by feature, not by type
2. **Riverpod for all state** — no setState, no InheritedWidget, no other state management
3. **freezed for all models** — immutable, with copyWith and equality
4. **GoRouter for all navigation** — no Navigator.push
5. **Dio for all HTTP** — no http package, no direct HttpClient
6. **All strings localized** — no hardcoded user-facing strings
7. **Material 3** — use `useMaterial3: true` everywhere
8. **Theme-aware colors** — use `Theme.of(context)`, never hardcode colors
9. **Responsive layout** — test on small (5") and large (6.7") screens
10. **No platform-specific code in shared package** — twende_core is pure Dart + Flutter
11. **Barrel files** — each feature exports via a single barrel file
12. **Consistent naming** — `snake_case` for files, `PascalCase` for classes, `camelCase` for variables
13. **Max 300 lines per file** — split large widgets into smaller components
14. **No `print()` in production** — use `debugPrint()` or a logging package
15. **BigDecimal equivalent** — use `double` for display only, `String` for money transport from backend (backend handles all money arithmetic in BigDecimal)
