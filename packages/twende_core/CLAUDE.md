# CLAUDE.md — Twende Core Package

> Shared Dart/Flutter package imported by both rider and driver apps.
> Read the root `CLAUDE.md` first for architecture and conventions.

---

## 1. Overview

`twende_core` contains everything shared between the rider and driver apps:
networking, models, theme, localization, storage, shared providers, and reusable widgets.

**Package:** `twende_core`
**Type:** Flutter package (not an app — no main.dart, no platform folders)

---

## 2. Package Structure

```
lib/
├── twende_core.dart                  # Barrel export (export everything public)
└── src/
    ├── config/
    │   ├── env.dart                  # API_BASE_URL, WS_BASE_URL from environment
    │   └── app_constants.dart        # Timeouts, pagination defaults, OTP length
    │
    ├── network/
    │   ├── dio_client.dart           # Riverpod provider: Dio instance + interceptors
    │   ├── auth_interceptor.dart     # JWT injection, 401 refresh, logout on failure
    │   ├── api_response.dart         # Maps backend ApiResponse<T> wrapper
    │   ├── api_exception.dart        # Typed API error
    │   ├── websocket_client.dart     # WebSocket connection, auto-reconnect, PING/PONG
    │   └── websocket_messages.dart   # LocationUpdate, DriverLocation message models
    │
    ├── models/                       # Shared freezed models (used by both apps)
    │   ├── user_model.dart           # UserProfile, UserRole
    │   ├── ride_model.dart           # Ride, RideStatus, CreateRideRequest
    │   ├── driver_model.dart         # DriverProfile, DriverStatus, Vehicle
    │   ├── pricing_model.dart        # FareEstimate, FareBreakdown
    │   ├── booking_model.dart        # Charter/Cargo booking
    │   ├── payment_model.dart        # Transaction, Wallet, WalletEntry
    │   ├── subscription_model.dart   # Plan, Subscription
    │   ├── rating_model.dart         # Rating, RatingSummary
    │   ├── loyalty_model.dart        # Progress, FreeRideOffer
    │   ├── notification_model.dart   # Notification
    │   ├── location_model.dart       # LatLng, Place, Route, GeocodingResult
    │   └── config_model.dart         # CountryConfig, VehicleTypeConfig
    │
    ├── storage/
    │   └── secure_storage.dart       # flutter_secure_storage wrapper (JWT, refresh token)
    │
    ├── providers/
    │   ├── dio_provider.dart         # @Riverpod(keepAlive: true) Dio instance
    │   ├── auth_provider.dart        # Shared auth state (isAuthenticated, userId, role)
    │   ├── storage_provider.dart     # SecureStorage provider
    │   └── config_provider.dart      # CountryConfig cache
    │
    ├── theme/
    │   ├── app_theme.dart            # TwendeTheme.light() / .dark()
    │   ├── colors.dart               # TwendeColors (primary green, accent amber)
    │   ├── typography.dart           # Text styles
    │   └── component_themes.dart     # Button, Card, Input themes
    │
    ├── l10n/
    │   ├── app_en.arb                # English translations
    │   ├── app_sw.arb                # Swahili translations
    │   └── l10n.dart                 # Generated localization delegates
    │
    ├── widgets/
    │   ├── twende_button.dart        # Primary, secondary, outline variants
    │   ├── twende_text_field.dart    # Styled input with validation
    │   ├── loading_overlay.dart      # Full-screen loading with Twende logo
    │   ├── error_view.dart           # Error state with retry button
    │   ├── empty_state.dart          # Empty list state with illustration
    │   ├── phone_input.dart          # Phone number input with country code
    │   ├── otp_input.dart            # OTP digit input fields
    │   ├── map_widget.dart           # Styled Google Map with Twende theme
    │   └── currency_text.dart        # Formatted currency display (TSh 3,500)
    │
    └── utils/
        ├── currency_formatter.dart   # Format BigDecimal string to display (TSh 3,500)
        ├── phone_formatter.dart      # Format E.164 to display (+255 712 345 678)
        ├── date_formatter.dart       # Relative time ("2 min ago"), date formats
        ├── distance_formatter.dart   # "0.8 km", "320 m"
        └── validators.dart           # Phone, email, OTP validation
```

---

## 3. Key Components

### Network: Dio Client + Auth Interceptor

The Dio client is the single HTTP gateway. All API calls from both apps go through it.

- Base URL: API Gateway (port 8080) — routes to all backend services
- Auth interceptor: reads JWT from secure storage, injects `Authorization: Bearer {token}`
- On 401: tries refresh token → if success: retry request → if fail: clear tokens, emit logout
- Timeout: 10 seconds connect, 10 seconds receive

### Network: WebSocket Client

- Connects to `ws://{host}/ws/location?token={jwt}`
- Auto-reconnect with exponential backoff (1s → 2s → 4s → 8s → max 30s)
- PING every 30s, expect PONG
- Exposes `Stream<Map<String, dynamic>>` for consumers

### Models: freezed + json_serializable

Every model follows this pattern:

```dart
@freezed
class RideModel with _$RideModel {
  const factory RideModel({
    required String id,
    required String status,
    required String vehicleType,
    required double pickupLat,
    required double pickupLng,
    String? pickupAddress,
    // ...
  }) = _RideModel;

  factory RideModel.fromJson(Map<String, dynamic> json) =>
      _$RideModelFromJson(json);
}
```

**Rules:**
- All models are immutable (`@freezed`)
- All models have `fromJson` factory
- Money comes from backend as strings — display with `CurrencyFormatter`
- Timestamps come as ISO 8601 strings — parse with `DateTime.parse`

### Theme: Light + Dark

Both themes use Material 3 with `ColorScheme.fromSeed`. Primary color is Twende Green.
Apps switch theme based on device setting by default, with user override stored locally.

### Localization: Swahili + English

ARB files define all user-facing strings. English is the fallback. Both apps import
localization from `twende_core`.

### Widgets: Shared Components

Reusable across both apps. All widgets are theme-aware (use `Theme.of(context)`).
All text content uses localized strings (never hardcoded).

---

## 4. Implementation Phases

### Phase 1 — Foundation
- [ ] pubspec.yaml with all dependencies
- [ ] Env config (API URLs)
- [ ] Dio client + auth interceptor
- [ ] API response model
- [ ] Secure storage wrapper
- [ ] Core Riverpod providers (dio, storage, auth)

### Phase 2 — Models
- [ ] All freezed models matching backend DTOs
- [ ] JSON serialization for all models
- [ ] Model unit tests

### Phase 3 — Theme + Localization
- [ ] Light + dark themes
- [ ] Twende colors, typography
- [ ] Component themes (buttons, inputs, cards)
- [ ] English ARB file (all strings)
- [ ] Swahili ARB file (all strings)
- [ ] Custom Google Maps style JSON

### Phase 4 — Shared Widgets
- [ ] TwendeButton, TwendeTextField
- [ ] PhoneInput, OtpInput
- [ ] LoadingOverlay, ErrorView, EmptyState
- [ ] MapWidget (styled Google Map)
- [ ] CurrencyText

### Phase 5 — WebSocket + Utils
- [ ] WebSocket client with auto-reconnect
- [ ] Currency, phone, date, distance formatters
- [ ] Validators
