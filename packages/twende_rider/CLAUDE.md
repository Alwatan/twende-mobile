# CLAUDE.md — Twende Rider App

> Flutter rider app for the Twende transport platform.
> Read the root `CLAUDE.md` first for architecture and conventions.

---

## 1. Overview

The rider app allows customers to request on-demand rides (Bajaj, Boda, Car), book
charter transport (minibus/bus for events), and schedule cargo delivery. All three
service categories share the same app with category-specific flows.

**Package:** `twende_rider`
**Bundle ID:** `tz.co.twende.rider`
**Min Android:** API 28 (Android 9)
**Min iOS:** 16.0

---

## 2. Features

| Feature | Screens | Backend APIs |
|---|---|---|
| **Auth** | Login (phone + OTP), social login (Google/Apple), register | auth-service |
| **Home** | Map with nearby drivers, destination search (autocomplete) | location-service |
| **Ride Request** | Vehicle select, fare estimate, confirm request | ride-service, pricing-service |
| **Fare Boost** | Boost fare during REQUESTED status, rejection counter | ride-service |
| **Ride Tracking** | Live driver location on map, ETA, trip OTP display | ride-service, location-service (WS) |
| **Ride Complete** | Rating (1-5 stars + comment), receipt | ride-service, rating-service |
| **Charter Booking** | Date/time picker, vehicle + quality tier, round trip toggle | ride-service, pricing-service |
| **Cargo Booking** | Date/time picker, weight tier, cargo description | ride-service, pricing-service |
| **Booking Status** | Track scheduled bookings, driver confirmations | ride-service |
| **Payments** | Payment history (cash receipts) | payment-service |
| **Profile** | Edit name/photo, saved places, phone change | user-service |
| **Loyalty** | Progress per vehicle type, free ride offers | loyalty-service |
| **Notifications** | Notification inbox, push handling | notification-service (FCM) |
| **Settings** | Language (sw/en), theme (light/dark/system), app info | Local |

---

## 3. Feature Folder Structure

```
lib/
├── main.dart
├── app.dart                           # MaterialApp.router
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
│   │           ├── register_screen.dart
│   │           └── social_login_screen.dart
│   │
│   ├── home/
│   │   ├── data/
│   │   │   ├── location_repository.dart
│   │   │   └── suggestion_repository.dart
│   │   ├── domain/
│   │   │   └── place_model.dart
│   │   └── presentation/
│   │       ├── providers/
│   │       │   ├── home_provider.dart
│   │       │   ├── autocomplete_provider.dart
│   │       │   └── nearby_drivers_provider.dart
│   │       ├── screens/
│   │       │   └── home_screen.dart
│   │       └── widgets/
│   │           ├── destination_search_bar.dart
│   │           ├── saved_places_row.dart
│   │           └── nearby_driver_markers.dart
│   │
│   ├── ride/
│   │   ├── data/
│   │   │   └── ride_repository.dart
│   │   ├── domain/
│   │   │   ├── ride_model.dart
│   │   │   └── ride_state.dart
│   │   └── presentation/
│   │       ├── providers/
│   │       │   ├── ride_provider.dart
│   │       │   ├── fare_estimate_provider.dart
│   │       │   └── driver_location_provider.dart
│   │       ├── screens/
│   │       │   ├── vehicle_select_screen.dart
│   │       │   ├── ride_request_screen.dart
│   │       │   ├── ride_tracking_screen.dart
│   │       │   └── ride_complete_screen.dart
│   │       └── widgets/
│   │           ├── vehicle_card.dart
│   │           ├── fare_boost_sheet.dart
│   │           ├── rejection_counter.dart
│   │           ├── otp_display.dart
│   │           └── rating_dialog.dart
│   │
│   ├── booking/
│   │   ├── data/
│   │   │   └── booking_repository.dart
│   │   ├── domain/
│   │   │   └── booking_model.dart
│   │   └── presentation/
│   │       ├── providers/
│   │       │   └── booking_provider.dart
│   │       ├── screens/
│   │       │   ├── charter_booking_screen.dart
│   │       │   ├── cargo_booking_screen.dart
│   │       │   └── booking_status_screen.dart
│   │       └── widgets/
│   │           ├── date_time_picker.dart
│   │           ├── quality_tier_selector.dart
│   │           └── weight_tier_selector.dart
│   │
│   ├── payments/
│   │   ├── data/
│   │   │   └── payment_repository.dart
│   │   ├── domain/
│   │   │   └── payment_model.dart
│   │   └── presentation/
│   │       ├── providers/
│   │       │   └── payment_provider.dart
│   │       └── screens/
│   │           └── payment_history_screen.dart
│   │
│   ├── profile/
│   │   ├── data/
│   │   │   └── user_repository.dart
│   │   ├── domain/
│   │   │   └── user_model.dart
│   │   └── presentation/
│   │       ├── providers/
│   │       │   └── profile_provider.dart
│   │       └── screens/
│   │           ├── profile_screen.dart
│   │           ├── edit_profile_screen.dart
│   │           └── saved_places_screen.dart
│   │
│   ├── loyalty/
│   │   ├── data/
│   │   │   └── loyalty_repository.dart
│   │   ├── domain/
│   │   │   └── loyalty_model.dart
│   │   └── presentation/
│   │       ├── providers/
│   │       │   └── loyalty_provider.dart
│   │       └── screens/
│   │           └── loyalty_screen.dart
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

### Ride Request Flow

```
Home Screen (map + search bar)
  → User taps destination search bar
  → Autocomplete results appear (from location-service)
  → User selects destination
  → Vehicle Select Screen (BAJAJ / BODA / CAR with fare estimates)
  → User selects vehicle type
  → Ride Request Screen (confirm pickup, see fare, request button)
  → Backend creates ride (REQUESTED status)
  → Waiting Screen (searching for driver, rejection counter)
    → If 3 rejections: fare boost prompt appears
    → If driver found: transition to tracking
    → If no driver found: show "no drivers available"
  → Ride Tracking Screen (live driver location on map)
    → DRIVER_ASSIGNED: show driver info, ETA
    → DRIVER_ARRIVED: show OTP prominently
    → IN_PROGRESS: show route progress
  → Ride Complete Screen (fare, rating stars, comment)
```

### Charter Booking Flow

```
Home Screen → "Charter" tab
  → Charter Booking Screen
    → Select vehicle type (Minibus Standard/Luxury, Bus Standard/Luxury)
    → Select quality tier
    → Pick date/time (must be future)
    → One-way or round trip toggle
    → If round trip: pick return date/time
    → Pick pickup + dropoff locations
    → See fare estimate
    → Confirm booking
  → Booking Status Screen
    → REQUESTED: waiting for driver
    → DRIVER_ASSIGNED: show driver details
    → Day of trip: show tracking (same as ride tracking)
```

### Cargo Booking Flow

```
Home Screen → "Cargo" tab
  → Cargo Booking Screen
    → Select vehicle type (Cargo Tuk-tuk, Light/Medium/Heavy Truck)
    → Select weight tier (LIGHT / MEDIUM / FULL)
    → Enter cargo description
    → Pick date/time
    → Pick pickup + dropoff locations
    → See fixed price (no time component)
    → Confirm booking
  → Booking Status Screen (same pattern as charter)
```

---

## 5. Implementation Phases

### Phase 1 — Foundation
- [ ] App scaffold (main.dart, app.dart, GoRouter, theme)
- [ ] Auth feature (login, OTP, register, social login)
- [ ] Profile feature (view, edit)
- [ ] Settings feature (language, theme toggle)

### Phase 2 — Ride Flow
- [ ] Home screen (map, destination search, autocomplete)
- [ ] Vehicle select + fare estimate
- [ ] Ride request + waiting (rejection counter, fare boost)
- [ ] Ride tracking (WebSocket live location)
- [ ] Ride complete (rating, receipt)

### Phase 3 — Bookings + Payments
- [ ] Charter booking screen
- [ ] Cargo booking screen
- [ ] Booking status tracking
- [ ] Payment history

### Phase 4 — Loyalty + Notifications
- [ ] Loyalty progress screen
- [ ] Free ride offer display
- [ ] Notification inbox
- [ ] Push notification handling (FCM)

### Phase 5 — Polish
- [ ] Saved places (home, work, favorites)
- [ ] Destination suggestions (frequent + recent)
- [ ] Animations and transitions
- [ ] Error states and empty states
- [ ] Accessibility
