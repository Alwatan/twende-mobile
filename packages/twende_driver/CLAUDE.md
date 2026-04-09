# CLAUDE.md — Twende Driver App

> Flutter driver app for the Twende transport platform.
> Read the root `CLAUDE.md` first for architecture and conventions.

---

## 1. Overview

The driver app enables drivers to go online, receive ride offers, navigate to pickups,
collect payment, manage subscriptions, browse charter/cargo marketplace, upload documents,
and track earnings.

**Package:** `twende_driver`
**Bundle ID:** `tz.co.twende.driver`
**Min Android:** API 28 (Android 9)
**Min iOS:** 16.0

---

## 2. Features

| Feature | Screens | Backend APIs |
|---|---|---|
| **Auth** | Login (phone + OTP), register as driver | auth-service |
| **Onboarding** | Document upload, vehicle registration, approval wait | driver-service |
| **Go Online** | Status toggle, subscription/flat-fee check | driver-service, subscription-service |
| **Ride Offers** | Offer card (15s countdown), accept/reject | matching-service, ride-service |
| **Active Ride** | Navigate to pickup, OTP entry, navigate to dropoff, complete | ride-service |
| **Marketplace** | Browse charter/cargo bookings, request acceptance | matching-service |
| **Wallet** | Balance, earnings breakdown, withdraw, cash declare | payment-service |
| **Subscription** | Plans by vehicle type, purchase, history | subscription-service |
| **Revenue Model** | Choose subscription or flat fee, switch | subscription-service |
| **Ratings** | My rating summary, trip ratings | rating-service |
| **Profile** | Edit profile, vehicles, documents, service categories | driver-service |
| **Notifications** | Notification inbox, push handling | notification-service (FCM) |
| **Settings** | Language (sw/en), theme (light/dark/system), app info | Local |

---

## 3. Feature Folder Structure

```
lib/
├── main.dart
├── app.dart
├── features/
│   ├── auth/
│   │   ├── data/
│   │   │   └── auth_repository.dart
│   │   ├── domain/
│   │   │   └── auth_state.dart
│   │   └── presentation/
│   │       ├── providers/
│   │       │   └── auth_provider.dart
│   │       └── screens/
│   │           ├── login_screen.dart
│   │           ├── otp_screen.dart
│   │           └── register_screen.dart
│   │
│   ├── onboarding/
│   │   ├── data/
│   │   │   └── onboarding_repository.dart
│   │   ├── domain/
│   │   │   └── onboarding_state.dart
│   │   └── presentation/
│   │       ├── providers/
│   │       │   └── onboarding_provider.dart
│   │       └── screens/
│   │           ├── document_upload_screen.dart
│   │           ├── vehicle_registration_screen.dart
│   │           └── approval_pending_screen.dart
│   │
│   ├── home/
│   │   ├── data/
│   │   │   └── driver_status_repository.dart
│   │   ├── domain/
│   │   │   └── driver_status_state.dart
│   │   └── presentation/
│   │       ├── providers/
│   │       │   ├── driver_status_provider.dart
│   │       │   └── location_sender_provider.dart
│   │       ├── screens/
│   │       │   └── driver_home_screen.dart
│   │       └── widgets/
│   │           ├── go_online_button.dart
│   │           ├── earnings_summary_card.dart
│   │           └── subscription_status_card.dart
│   │
│   ├── ride_offer/
│   │   ├── data/
│   │   │   └── offer_repository.dart
│   │   ├── domain/
│   │   │   └── offer_model.dart
│   │   └── presentation/
│   │       ├── providers/
│   │       │   └── offer_provider.dart
│   │       ├── screens/
│   │       │   └── offer_screen.dart
│   │       └── widgets/
│   │           ├── offer_card.dart
│   │           └── countdown_timer.dart
│   │
│   ├── active_ride/
│   │   ├── data/
│   │   │   └── active_ride_repository.dart
│   │   ├── domain/
│   │   │   └── active_ride_state.dart
│   │   └── presentation/
│   │       ├── providers/
│   │       │   └── active_ride_provider.dart
│   │       ├── screens/
│   │       │   ├── navigate_to_pickup_screen.dart
│   │       │   ├── otp_entry_screen.dart
│   │       │   ├── navigate_to_dropoff_screen.dart
│   │       │   └── ride_complete_screen.dart
│   │       └── widgets/
│   │           ├── otp_input_field.dart
│   │           ├── cash_collect_button.dart
│   │           └── navigation_bar.dart
│   │
│   ├── marketplace/
│   │   ├── data/
│   │   │   └── marketplace_repository.dart
│   │   ├── domain/
│   │   │   └── booking_model.dart
│   │   └── presentation/
│   │       ├── providers/
│   │       │   └── marketplace_provider.dart
│   │       ├── screens/
│   │       │   ├── marketplace_screen.dart
│   │       │   └── booking_detail_screen.dart
│   │       └── widgets/
│   │           ├── booking_card.dart
│   │           └── service_category_tabs.dart
│   │
│   ├── wallet/
│   │   ├── data/
│   │   │   └── wallet_repository.dart
│   │   ├── domain/
│   │   │   └── wallet_model.dart
│   │   └── presentation/
│   │       ├── providers/
│   │       │   └── wallet_provider.dart
│   │       ├── screens/
│   │       │   ├── wallet_screen.dart
│   │       │   ├── earnings_screen.dart
│   │       │   └── withdraw_screen.dart
│   │       └── widgets/
│   │           ├── balance_card.dart
│   │           └── transaction_list.dart
│   │
│   ├── subscription/
│   │   ├── data/
│   │   │   └── subscription_repository.dart
│   │   ├── domain/
│   │   │   └── subscription_model.dart
│   │   └── presentation/
│   │       ├── providers/
│   │       │   └── subscription_provider.dart
│   │       ├── screens/
│   │       │   ├── plans_screen.dart
│   │       │   ├── purchase_screen.dart
│   │       │   └── revenue_model_screen.dart
│   │       └── widgets/
│   │           └── plan_card.dart
│   │
│   ├── ratings/
│   │   ├── data/
│   │   │   └── rating_repository.dart
│   │   └── presentation/
│   │       ├── providers/
│   │       │   └── rating_provider.dart
│   │       └── screens/
│   │           └── rating_summary_screen.dart
│   │
│   ├── profile/
│   │   ├── data/
│   │   │   └── driver_repository.dart
│   │   └── presentation/
│   │       ├── providers/
│   │       │   └── profile_provider.dart
│   │       └── screens/
│   │           ├── profile_screen.dart
│   │           ├── vehicles_screen.dart
│   │           ├── documents_screen.dart
│   │           └── service_categories_screen.dart
│   │
│   ├── notifications/
│   │   └── presentation/
│   │       ├── providers/
│   │       │   └── notification_provider.dart
│   │       └── screens/
│   │           └── notification_inbox_screen.dart
│   │
│   └── settings/
│       └── presentation/
│           ├── providers/
│           │   └── settings_provider.dart
│           └── screens/
│               └── settings_screen.dart
```

---

## 4. Key User Flows

### Go Online Flow

```
Driver Home Screen (offline state)
  → Tap "Go Online" button
  → App checks:
    1. Has active subscription or flat fee? (subscription-service)
    2. Has registered vehicle? (driver-service)
    3. Location permission granted?
    4. Status is APPROVED?
  → If all checks pass: status → ONLINE_AVAILABLE
  → WebSocket connects, starts sending location every 3 seconds
  → Map shows driver is online, earnings card visible
  → If subscription missing: navigate to Plans screen
  → If vehicle missing: navigate to Vehicle Registration
```

### Ride Offer Flow

```
Driver is ONLINE_AVAILABLE
  → Push notification: new ride offer
  → Offer Card appears (overlay on map):
    - Distance to pickup (0.8 km)
    - Trip distance + duration
    - Fare amount (+ "Boosted!" badge if fare boost)
    - 15-second countdown timer
    - Accept / Reject buttons
  → If Accept tapped:
    → POST /internal/matching/driver-actions/{rideId}/accept
    → If won race: navigate to Active Ride → Navigate to Pickup
    → If lost race: show "Ride taken by another driver"
  → If Reject tapped:
    → PUT /internal/matching/driver-actions/{rideId}/reject
    → Return to online state
  → If countdown expires: card dismisses, return to online state
```

### Active Ride Flow

```
Ride accepted (DRIVER_ASSIGNED)
  → Navigate to Pickup Screen (Google Maps navigation)
  → Arrive at pickup → tap "I've Arrived"
    → Status → DRIVER_ARRIVED
    → Rider receives OTP via push notification
  → OTP Entry Screen
    → Driver enters 4-digit code from rider
    → If correct: status → IN_PROGRESS, navigate to dropoff
    → If wrong: show "Incorrect code, X attempts remaining"
    → If 3 wrong: new OTP sent to rider automatically
  → Navigate to Dropoff Screen (Google Maps navigation)
  → Arrive at dropoff → tap "Complete Trip"
    → Status → COMPLETED
    → Cash collection: tap "Collect Cash" → declares amount
  → Ride Complete Screen (fare summary, next ride prompt)
```

### Marketplace Flow (Charter/Cargo)

```
Driver Home → "Marketplace" tab
  → Marketplace Screen
    → Tabs: Charter | Cargo
    → Filter by vehicle type, date range
    → List of available bookings (sorted by date)
    → Each card shows: pickup/dropoff, date, fare, vehicle type
    → For cargo: weight tier, cargo description
  → Tap booking → Booking Detail Screen
    → Full details, map with route
    → "Request to Accept" button
  → After requesting: wait for customer confirmation
  → On confirmation: booking appears in "My Bookings" tab
```

---

## 5. WebSocket Location Sending (Driver-Specific)

The driver app sends GPS updates every 3 seconds when online:

```dart
@riverpod
class LocationSender extends _$LocationSender {
  Timer? _timer;
  WebSocketChannel? _channel;

  @override
  FutureOr<void> build() {}

  void startSending() {
    _channel = ref.read(webSocketClientProvider).connect();
    _timer = Timer.periodic(const Duration(seconds: 3), (_) async {
      final position = await Geolocator.getCurrentPosition();
      _channel?.sink.add(jsonEncode({
        'type': 'LOCATION_UPDATE',
        'latitude': position.latitude,
        'longitude': position.longitude,
        'bearing': position.heading,
        'speedKmh': (position.speed * 3.6).round(),
        'timestamp': DateTime.now().toUtc().toIso8601String(),
      }));
    });
  }

  void stopSending() {
    _timer?.cancel();
    _channel?.sink.close();
  }
}
```

### Rules

- **Only send when ONLINE** (ONLINE_AVAILABLE or ONLINE_ON_TRIP)
- **Stop sending on offline/app background** (respect battery)
- **Foreground service on Android** for location when on active ride
- **Background location on iOS** with appropriate Info.plist keys

---

## 6. Implementation Phases

### Phase 1 — Foundation
- [ ] App scaffold (main.dart, app.dart, GoRouter, theme)
- [ ] Auth feature (login, OTP, register)
- [ ] Profile feature (view, edit)
- [ ] Settings feature (language, theme toggle)

### Phase 2 — Onboarding + Go Online
- [ ] Onboarding flow (document upload, vehicle registration)
- [ ] Approval pending screen
- [ ] Go-online toggle with validation
- [ ] WebSocket location sending
- [ ] Subscription purchase flow

### Phase 3 — Ride Offers + Active Ride
- [ ] Offer card with 15s countdown
- [ ] Accept/reject flow
- [ ] Navigate to pickup (Google Maps)
- [ ] OTP entry screen
- [ ] Navigate to dropoff
- [ ] Complete trip + cash collection

### Phase 4 — Marketplace + Wallet
- [ ] Marketplace browser (charter + cargo tabs)
- [ ] Booking detail + request acceptance
- [ ] Wallet screen (balance, transactions)
- [ ] Earnings breakdown (daily/weekly/monthly)
- [ ] Withdrawal flow

### Phase 5 — Polish
- [ ] Revenue model selection (subscription vs flat fee)
- [ ] Rating summary
- [ ] Notification inbox
- [ ] Push notification handling
- [ ] Animations and transitions
- [ ] Error states and empty states
