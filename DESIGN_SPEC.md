# Twende — UI/UX Design Specification

> Complete screen-by-screen specification for the Twende transport platform.
> Two separate mobile apps: **Rider App** and **Driver App**.
> Target: Figma deliverables (components, screens, prototypes) for Android + iOS.

---

## 1. Project Overview

**Twende** ("Let's Go" in Swahili) is a transport platform for **Tanzania**, expanding to
Kenya and Uganda. It offers three services:

1. **Rides** — on-demand ride-hailing (like Uber/Bolt)
2. **Charter** — pre-booked minibuses and buses for events (weddings, funerals, meetings)
3. **Cargo** — pre-booked freight transport (tuk-tuks, trucks)

**Primary market:** Dar es Salaam, Tanzania
**Languages:** English (primary), Swahili
**Currency:** Tanzanian Shilling (TSh) — no decimals (TSh 3,500 not TSh 3,500.00)
**Payment:** Cash only (no digital payment from riders)

### Vehicle Types

**Rides:**
| Type | Icon concept | Description |
|---|---|---|
| Bajaj | Three-wheeled tuk-tuk | Most common in Tanzania, affordable |
| Boda Boda | Motorcycle | Fast for short distances, single passenger |
| Economy Car | Sedan | Comfortable, fits 4 passengers |

**Charter:**
| Type | Quality | Passengers |
|---|---|---|
| Minibus Standard | Basic | 14-18 |
| Minibus Luxury | AC, reclining seats, audio | 14-18 |
| Bus Standard | Basic | 30-50 |
| Bus Luxury | AC, WiFi, reclining seats | 30-50 |

**Cargo:**
| Type | Capacity |
|---|---|
| Cargo Tuk-tuk | Up to 500 kg |
| Light Truck | Up to 3 tonnes |
| Medium Truck | 3-10 tonnes |
| Heavy Truck | 10+ tonnes |

---

## 2. Design Requirements

### Brand Identity

| Element | Specification |
|---|---|
| Primary color | Green (transport/go/growth — think "#00A86B" or similar) |
| Accent color | Amber/Gold (warmth, Africa, premium feel) |
| Error color | Red |
| Typography | Clean sans-serif (Inter, Plus Jakarta Sans, or similar) |
| Tone | Friendly, confident, modern but accessible |
| Logo | Text "Twende" — needs to work on splash screen, app icon, in-app header |

### Design System Requirements

- **Light mode + Dark mode** for all screens
- **Material 3** design language (rounded corners, elevation, color tokens)
- **Responsive** — must work on small phones (5" / 360px) and large phones (6.7" / 412px)
- **RTL-ready** structure (for potential Arabic market expansion)
- Component library in Figma with variants (states, sizes, themes)

### Platform Guidelines

- Follow iOS Human Interface Guidelines and Material Design 3
- Platform-adaptive elements (iOS-style back swipe, Android-style navigation)
- iOS 16+ and Android 9+ visual standards

---

## 3. Figma Deliverables Expected

1. **Design System / Component Library**
   - Color tokens (light + dark)
   - Typography scale
   - Spacing / grid system
   - All reusable components with states (default, hover, pressed, disabled, loading, error)
   - Icons (or icon set recommendation)

2. **Rider App** — all screens listed in Section 4 (both light + dark)

3. **Driver App** — all screens listed in Section 5 (both light + dark)

4. **Interactive Prototype** — key flows clickable in Figma:
   - Rider: Login → Request Ride → Track → Complete
   - Driver: Login → Go Online → Accept Offer → Complete Ride

5. **Custom Map Style** — branded Google Maps color scheme (JSON exportable)

6. **App Icons** — for both rider and driver apps (iOS + Android formats)

7. **Splash Screen** — animated or static, for both apps

---

## 4. Rider App Screens

### 4.1 Onboarding / Auth

#### 4.1.1 Splash Screen
- Twende logo centered
- Brand color background
- Brief loading animation
- Transitions to Login or Home (if already logged in)

#### 4.1.2 Welcome Screen (first launch only)
- 3-slide carousel introducing Twende:
  - Slide 1: "Ride anywhere" — illustration of bajaj/car with city backdrop
  - Slide 2: "Charter for events" — illustration of minibus with wedding party
  - Slide 3: "Move your cargo" — illustration of truck with packages
- "Get Started" button
- "Already have an account? Log in" link
- Page indicator dots

#### 4.1.3 Login Screen
- Phone number input with Tanzania country code (+255) pre-selected
- Country code picker (dropdown with flag icons: TZ, KE, UG)
- "Continue" button (primary, full width)
- Divider: "or continue with"
- Google Sign In button (outlined)
- Apple Sign In button (outlined, iOS only)
- Terms & Privacy links at bottom

#### 4.1.4 OTP Verification Screen
- Header: "Enter the code we sent to +255 712 XXX XXX"
- 6 individual digit input boxes (auto-advance on entry)
- Countdown timer: "Resend code in 0:45"
- "Resend Code" link (enabled after countdown)
- Auto-submit when all 6 digits entered
- Error state: shake animation + "Incorrect code" message

#### 4.1.5 Registration Screen (new users only)
- Profile photo upload (camera + gallery option, circular crop)
- Full name input
- Role selector: "I'm a Rider" / "I'm a Driver" (card-style toggle)
- "Create Account" button
- Note: social login pre-fills name and photo from Google/Apple

---

### 4.2 Home / Map

#### 4.2.1 Home Screen (Rides tab — default)
- **Full-screen Google Map** as background
  - User's current location (blue pulsing dot)
  - Nearby available drivers as small vehicle icons on map (animated)
  - Custom map style (branded colors, simplified POIs)
- **Bottom panel (draggable sheet)**
  - "Where to?" search bar at top (tappable, opens search screen)
  - Quick access row: Home icon, Work icon, + Saved place (if set)
  - Recent destinations list (address, icon, relative time)
  - Suggestions: "Popular" or "Frequent" destinations
- **Top bar**
  - Hamburger menu (left)
  - Current location name (center, small text)
  - Notifications bell icon with badge count (right)
- **Service category tabs** above the bottom panel
  - Rides (active, default) | Charter | Cargo
  - Tabs are horizontally scrollable if needed

#### 4.2.2 Destination Search Screen
- Search input field (auto-focused, keyboard appears)
- "Current location" option at top with GPS icon
- "Set location on map" option with pin icon
- **Search results** (as user types):
  - Place name (bold)
  - Address (secondary text)
  - Distance from current location (right side)
  - Powered by Google attribution at bottom
- **Saved places section** (when search is empty):
  - Home (if set) — house icon
  - Work (if set) — briefcase icon
  - Saved places list — star icon
  - "+ Add a saved place" button
- **Recent destinations** (when search is empty)

#### 4.2.3 Pick Location on Map Screen
- Full-screen map with a fixed center pin
- Address text at top updating as map moves (reverse geocoding)
- "Confirm Pickup" / "Confirm Destination" button at bottom
- "Use current location" floating button

---

### 4.3 Ride Request Flow

#### 4.3.1 Vehicle Selection Screen
- Map at top (30% of screen) showing pickup → dropoff route with polyline
- Pickup and dropoff addresses displayed as pills above the map
- **Vehicle type cards** (scrollable list):
  - Vehicle icon/illustration (bajaj, boda, car)
  - Vehicle name
  - Estimated fare (TSh 3,500)
  - Estimated arrival time (3 min)
  - Passenger count icon
  - Selected state: highlighted border + checkmark
- **Fare estimate breakdown** (expandable):
  - Base fare: TSh 500
  - Distance (8.2 km): TSh 1,640
  - Time (15 min): TSh 300
  - Total: TSh 3,500
- "Request Ride" button (primary, full width)
- Payment method indicator: "Cash" with cash icon (non-interactive for now)

#### 4.3.2 Searching for Driver Screen
- Map showing pickup location
- **Bottom sheet (non-dismissible)**:
  - "Looking for a driver..." with animated searching indicator
  - Vehicle type + fare display
  - **Rejection counter**: "X drivers passed" (appears after first rejection)
    - Starts hidden, appears with subtle animation when count > 0
  - **Fare boost prompt** (appears after 3 rejections):
    - "Boost your fare to get picked up faster"
    - Slider or preset boost amounts (+TSh 500, +1,000, +1,500)
    - "Boost Fare" button
    - New total fare shown
  - "Cancel" button (text style, bottom)

#### 4.3.3 Driver Assigned Screen
- Transition animation from "searching" to "found"
- Map showing driver's current position + route to pickup
- **Driver info card (bottom sheet)**:
  - Driver profile photo (circular)
  - Driver name
  - Vehicle info: "Yellow Bajaj • T 123 ABC"
  - Rating: ★ 4.8 (312 trips)
  - ETA: "Arriving in 3 min" (live countdown)
  - Progress bar showing driver's approach
- **Action buttons row**:
  - Call driver (phone icon)
  - Message driver (chat icon, future feature)
  - Share trip (share icon)
  - Cancel ride (X icon)
- Safety badge: "Trip details shared with emergency contacts"

#### 4.3.4 Driver Arrived Screen
- Map zoomed to pickup area
- Driver info card (same as above but ETA replaced with "Your driver is here")
- **OTP Display (prominent)**:
  - Large 4-digit code: **4 8 2 1**
  - Instruction text: "Share this code with your driver to start the trip"
  - The code should be the most prominent element on screen
  - Copy button next to code
- "Driver can't find me" option
- "Cancel ride" option (with cancellation fee warning if applicable)

#### 4.3.5 Ride In Progress Screen
- Map showing:
  - Car/vehicle icon moving along the route (real-time)
  - Dotted polyline for remaining route
  - Solid polyline for completed portion
  - Dropoff marker
- **Ride info bar (minimal bottom strip)**:
  - "On the way to [destination]"
  - ETA: "8 min remaining"
  - Distance remaining: "3.2 km"
- **Emergency/safety button** (floating, small, red SOS)
- **Share trip** button
- Route overview: tap map to zoom to full route

#### 4.3.6 Ride Complete Screen
- **Success animation** (checkmark or confetti)
- **Fare summary card**:
  - "You paid TSh 3,500 in cash"
  - Trip distance: 8.2 km
  - Trip duration: 15 min
  - Route map thumbnail
- **Rating section**:
  - "How was your trip with [Driver Name]?"
  - 5 star rating (tap to rate)
  - Optional comment field
  - Quick feedback chips: "Great conversation", "Clean vehicle", "Smooth driving"
- "Submit" button
- "Skip" text link
- If free ride: "🎉 This ride was FREE! Thanks to your loyalty points."

---

### 4.4 Charter Booking

#### 4.4.1 Charter Tab (Home Screen)
- Same map background
- Bottom sheet changes to charter content:
  - "Book a charter vehicle" header
  - Recent/upcoming bookings (if any)
  - "New Booking" button (primary)

#### 4.4.2 Charter Booking Form
- Step-by-step form or scrollable single page:
  - **Vehicle selection**:
    - Card grid: Minibus Standard, Minibus Luxury, Bus Standard, Bus Luxury
    - Each card shows: illustration, passenger count, quality features
    - Luxury cards have a premium badge/border
  - **Quality tier** (if not implied by vehicle):
    - Standard vs Luxury toggle with feature comparison
    - Luxury features listed: AC, WiFi, reclining seats
  - **Date & time picker**:
    - Calendar date picker (must be future date)
    - Time picker (hour + minute)
  - **Trip type toggle**:
    - One-way | Round trip
    - If round trip: second date/time picker for return
  - **Pickup location** (map or search)
  - **Dropoff location** (map or search)
  - **Fare estimate** (appears after all fields filled):
    - Base fare + distance + hourly rate + quality surcharge
    - Round trip discount shown if applicable
    - "Price is an estimate. Final fare based on actual trip."
  - **Payment note**: "Cash payment — pay upfront or upon completion"
- "Confirm Booking" button

#### 4.4.3 Charter Booking Confirmation
- Success animation
- Booking details summary card
- "Your booking is confirmed for [date] at [time]"
- "A driver will accept your booking. You'll be notified."
- Calendar "Add to Calendar" button
- Booking reference number
- "View My Bookings" button

#### 4.4.4 Charter Booking Status Screen
- Timeline view:
  - ✅ Booking confirmed
  - ⏳ Waiting for driver
  - (when driver accepts): ✅ Driver assigned — show driver info
  - (on trip day): 🚐 Trip in progress
  - ✅ Trip completed
- Driver info card (once assigned)
- Map with route
- "Cancel Booking" option (before driver assigned)
- Contact driver button (after driver assigned)

---

### 4.5 Cargo Booking

#### 4.5.1 Cargo Tab (Home Screen)
- Same map background
- Bottom sheet changes to cargo content:
  - "Book a cargo vehicle" header
  - Recent/upcoming cargo bookings
  - "New Booking" button

#### 4.5.2 Cargo Booking Form
- **Vehicle selection**:
  - Card list: Cargo Tuk-tuk, Light Truck, Medium Truck, Heavy Truck
  - Each shows: illustration, capacity (kg/tonnes), dimensions (optional)
- **Weight tier selector** (important — determines price):
  - Three large tappable cards:
    - **Light** — "Small items, few boxes" — illustration of boxes
    - **Medium** — "Partial truck load" — illustration of furniture
    - **Full** — "Full truck capacity" — illustration of full truck
  - Selected state with checkmark
  - Note: "Select the tier that best describes your load"
- **Cargo description**:
  - Text field: "What are you transporting?"
  - Placeholder: "e.g., Office furniture, household items..."
- **Date & time picker** (same as charter)
- **Pickup + dropoff locations** (same as charter)
- **Fare display** (fixed price, not estimate):
  - "Your price: TSh 25,000"
  - "Price is fixed — won't change regardless of loading time"
  - Fare breakdown: base + distance + weight tier surcharge
- **Loading help toggle**:
  - "Do you need the driver to help with loading?"
  - Toggle switch
  - Note: "Loading help is arranged directly with the driver"
- "Confirm Booking" button

#### 4.5.3 Cargo Booking Confirmation
- Same pattern as charter confirmation
- Shows: vehicle type, weight tier, cargo description, fixed price
- "Your cargo booking is confirmed for [date]"

---

### 4.6 Loyalty / Free Rides

#### 4.6.1 Loyalty Screen
- **Header**: "Your Twende Rewards"
- **Progress cards** (one per vehicle type the rider uses):
  - Vehicle icon + name
  - Circular progress indicator (rides completed / required)
  - "12 of 20 rides" text
  - Distance progress bar: "65 of 100 km"
  - "Complete 8 more rides to earn a free ride!"
- **Active offers** section:
  - Free ride offer card:
    - "🎉 Free Bajaj Ride!"
    - "Max distance: 5 km"
    - "Expires in 3 days" (with countdown urgency)
    - "Use on next ride" button
  - Empty state: "Complete more rides to earn free rides"
- **How it works** expandable section:
  - Simple infographic explaining the loyalty programme

---

### 4.7 Profile & Settings

#### 4.7.1 Side Navigation Menu (Drawer)
- Profile photo + name + phone at top
- Menu items:
  - My Rides (history)
  - Payments
  - Loyalty Rewards
  - Saved Places
  - Notifications
  - Settings
  - Help & Support
  - About Twende
- "Log Out" at bottom

#### 4.7.2 Profile Screen
- Profile photo (editable)
- Full name (editable)
- Phone number (with "Change" option — triggers OTP flow)
- Email (optional, editable)
- Linked accounts: Google ✓, Apple ✓ (or "Link" buttons)

#### 4.7.3 My Rides Screen (History)
- Tab bar: All | Rides | Charter | Cargo
- List of past trips:
  - Date + time
  - Pickup → Dropoff addresses (truncated)
  - Vehicle type icon
  - Fare paid
  - Status badge (Completed, Cancelled)
- Tap to expand: full details, route map thumbnail, rating given
- Empty state: illustration + "No rides yet"

#### 4.7.4 Saved Places Screen
- Home (set/edit)
- Work (set/edit)
- Other saved places (list with delete)
- "+ Add Place" button
- Each place: name, address, icon

#### 4.7.5 Notifications Screen
- Chronological list:
  - Icon (ride, payment, loyalty, system)
  - Title (bold if unread)
  - Body text (truncated)
  - Relative time ("2h ago")
- Unread indicator (dot)
- Empty state: "No notifications"

#### 4.7.6 Settings Screen
- **Language**: Swahili / English (radio buttons)
- **Theme**: Light / Dark / System (radio buttons)
- **Notifications**: Push notification toggle
- **About**: Version, Terms of Service, Privacy Policy
- **Delete Account**: destructive action with confirmation

---

## 5. Driver App Screens

### 5.1 Onboarding / Auth

#### 5.1.1 Splash Screen
- Same Twende branding as rider but with driver-specific tagline
- "Drive with Twende" or "Partner with Twende"

#### 5.1.2 Login Screen
- Same as rider login (phone + OTP + social)
- Role is set to DRIVER during registration

#### 5.1.3 Registration Screen
- Full name
- Profile photo
- "Register as Driver" button
- Note: "You'll need to upload documents and register your vehicle"

#### 5.1.4 Document Upload Screen (onboarding step 1)
- Checklist of required documents:
  - ☐ National ID
  - ☐ Driving License
  - ☐ Vehicle Insurance
  - ☐ TIN Certificate
- Each item tappable → opens camera/gallery
- Upload progress indicator per document
- Status per document: Pending Review, Verified ✓, Rejected ✗ (with reason)
- "Continue" button (enabled when all mandatory docs uploaded)

#### 5.1.5 Vehicle Registration Screen (onboarding step 2)
- **Vehicle type selector**:
  - Grid of vehicle types with illustrations
  - Ride vehicles: Bajaj, Boda Boda, Economy Car
  - Charter vehicles: Minibus Standard/Luxury, Bus Standard/Luxury
  - Cargo vehicles: Cargo Tuk-tuk, Light/Medium/Heavy Truck
- **Vehicle details form**:
  - Plate number
  - Make (e.g., "Bajaj", "Toyota")
  - Model (optional)
  - Year (optional)
  - Color
  - Vehicle photo (front + side)
- "Register Vehicle" button

#### 5.1.6 Service Categories Screen (onboarding step 3)
- "What services will you offer?"
- Checkboxes:
  - ☑ Rides (on-demand ride-hailing)
  - ☐ Charter (pre-booked group transport)
  - ☐ Cargo (freight delivery)
- Note: "Charter and Cargo require appropriate vehicles"
- "Save" button

#### 5.1.7 Approval Pending Screen
- Illustration: clock or review icon
- "Your application is under review"
- "We'll notify you when your account is approved (usually within 24 hours)"
- Document status list (same as upload screen, read-only)
- "Contact Support" link
- Push notification when approved

---

### 5.2 Revenue Model Selection

#### 5.2.1 Choose Revenue Model Screen (first time after approval)
- "How do you want to earn?"
- **Two large cards side by side**:
  - **Subscription** card:
    - "Pay a bundle, keep 100%"
    - "Daily/Weekly/Monthly plans"
    - "Best for full-time drivers"
    - Price range shown
  - **Flat Fee** card:
    - "No upfront cost"
    - "Twende takes 15% per trip"
    - "Best for part-time drivers"
- Comparison table below:
  - | Feature | Subscription | Flat Fee |
  - | Upfront cost | Yes (bundle) | None |
  - | Earnings per trip | 100% | 85% |
  - | Best for | Daily drivers | Occasional drivers |
- "Choose" button per card
- Note for charter/cargo: "Charter and cargo services use flat fee only"

---

### 5.3 Home / Online Status

#### 5.3.1 Driver Home Screen (Offline)
- **Map** showing driver's current location
- **Large "Go Online" button** (bottom center, prominent)
  - Circular or pill shape, green, with power icon
  - "Tap to go online" text below
- **Summary cards** (above go-online button):
  - Today's earnings: TSh 0
  - Today's trips: 0
  - Online time: 0h 0m
- **Bottom navigation**:
  - Home | Marketplace | Wallet | Profile
- **Subscription status banner** (if expired or none):
  - "⚠️ Purchase a bundle to go online"
  - Tappable → navigates to Plans screen

#### 5.3.2 Driver Home Screen (Online)
- **Map** with wider view (showing the area, waiting for rides)
- **"Go Offline" button** (replaces go-online, now red/gray)
- **Status indicator**: green pulsing dot + "You're online"
- **Summary cards** (updating in real-time):
  - Today's earnings: TSh 15,000
  - Today's trips: 6
  - Online time: 3h 25m
- **Heat map overlay** (optional, future): showing demand areas
- **Service indicator**: "Accepting: Rides, Charter" (based on registered categories)

---

### 5.4 Ride Offer Flow

#### 5.4.1 Ride Offer Card (Overlay)
- **Slides up over the map** with haptic feedback
- **Countdown timer**: 15-second circular progress bar (prominent, top of card)
- **Trip details**:
  - Pickup area name: "Kariakoo Market" (NOT exact address)
  - Distance to pickup: "0.8 km away"
  - Estimated trip: "5.2 km • 12 min"
  - Direction arrow pointing toward pickup
- **Fare section**:
  - Fare amount: "TSh 3,500" (large, bold)
  - If boosted: "TSh 4,500" with "🔥 Boosted!" badge, original fare crossed out
  - Vehicle type icon
- **Action buttons**:
  - "Accept" (large, green, takes most of the width)
  - "Decline" (smaller, outlined/gray)
- **Auto-dismiss** when countdown reaches 0 (slide down animation)
- **Sounds**: notification sound when offer appears

#### 5.4.2 Ride Accepted — Navigate to Pickup
- Map with:
  - Driver's position (moving)
  - Pickup point marker with rider icon
  - Navigation route polyline
  - ETA bubble
- **Bottom card**:
  - Rider name + photo (if available)
  - Rider rating: ★ 4.9
  - Pickup address
  - "Navigate" button (opens Google Maps/Waze)
  - Call rider button
- **"I've Arrived" button** (appears when close to pickup, or always available)
  - Prominent, full width

#### 5.4.3 At Pickup — OTP Entry
- Driver info card minimized
- **OTP Entry section** (prominent):
  - "Enter the code from your rider"
  - 4 large digit input boxes
  - Numeric keypad (or use system keyboard)
  - "Start Trip" button (disabled until 4 digits entered)
- **Error states**:
  - Wrong code: shake animation + "Incorrect code. 2 attempts remaining."
  - Max attempts: "New code sent to rider. Ask again."
- **"Can't reach rider?"** option

#### 5.4.4 Ride In Progress — Navigate to Dropoff
- Map with:
  - Route to dropoff
  - Progress indicator
  - ETA
- **Bottom card**:
  - Dropoff address
  - "Navigate" button
  - Trip timer running
  - Distance remaining
- **"Complete Trip" button** (appears near dropoff)

#### 5.4.5 Trip Complete Screen
- **Fare summary**:
  - Total fare: TSh 3,500
  - Your earnings: TSh 3,500 (subscription) or TSh 2,975 (flat fee with 15% deducted)
  - If flat fee: "Twende fee: TSh 525 (15%)" shown
  - Trip distance + duration
- **Cash collection**:
  - "Collect TSh 3,500 in cash"
  - "Confirm Cash Received" button
- **Rating section**:
  - "Rate your rider"
  - 5 stars + optional comment
- "Done" button → back to online home

---

### 5.5 Marketplace (Charter + Cargo)

#### 5.5.1 Marketplace Screen
- **Tab bar**: Charter | Cargo
- **Filter bar** (horizontal chips):
  - Vehicle type filter (only types driver has)
  - Date range: "Today", "This Week", "This Month"
  - Quality tier: Standard / Luxury (charter only)
- **Booking list** (cards):
  - Each card:
    - Service badge: "Charter" (blue) or "Cargo" (orange)
    - Date + time: "Sat, Apr 12 • 8:00 AM"
    - Pickup → Dropoff (truncated addresses)
    - Vehicle type: "Minibus Standard"
    - Fare: "TSh 150,000"
    - For charter: passenger count, quality tier, trip direction
    - For cargo: weight tier badge (Light/Medium/Full), cargo description preview
    - "View Details" link
- **Empty state**: "No bookings available matching your vehicle"
- **Pull to refresh**

#### 5.5.2 Booking Detail Screen
- **Map** showing pickup → dropoff route
- **Booking details**:
  - Full pickup + dropoff addresses
  - Date, time, duration estimate
  - Vehicle type + quality tier (charter)
  - Weight tier + cargo description (cargo)
  - Loading help needed: Yes/No (cargo)
  - Fare: TSh 150,000
  - Payment: "Cash — upfront" or "Cash — on completion"
  - Trip direction: "One-way" or "Round trip" (charter)
- **"Request to Accept" button** (primary, full width)
  - After tapping: "Request Sent ✓ — Waiting for customer confirmation"
  - Disabled state after requesting
- **"Go Back" button**

---

### 5.6 Wallet & Earnings

#### 5.6.1 Wallet Screen
- **Balance card** (prominent, colored):
  - "Wallet Balance"
  - TSh 45,000 (large)
  - "Withdraw" button
- **Quick stats**:
  - Today: TSh 15,000
  - This week: TSh 85,000
  - This month: TSh 320,000
- **Transaction history** (chronological list):
  - Each entry:
    - Icon (green ↑ for credit, red ↓ for debit)
    - Description: "Ride earnings — Kariakoo to Mlimani"
    - Amount: +TSh 3,500 or -TSh 525 (flat fee)
    - Date + time
    - Type badge: Earnings, Withdrawal, Subscription, Flat Fee
- **Filter**: All | Credits | Debits

#### 5.6.2 Earnings Screen
- **Period selector**: Daily | Weekly | Monthly (tab bar)
- **Summary card**:
  - Total earned
  - Trip count
  - Online hours
  - Average per trip
- **Daily breakdown chart** (bar chart):
  - X axis: days
  - Y axis: earnings
  - Tappable bars show detail
- **By vehicle type** breakdown:
  - Pie chart or segmented bar
  - Bajaj: TSh 50,000 (25 trips)
  - Car: TSh 35,000 (17 trips)
- **Detailed list** (each day expandable):
  - Date, trips, earned, hours

#### 5.6.3 Withdraw Screen
- Current balance: TSh 45,000
- Amount input (numeric, with max button)
- Mobile money number (pre-filled from profile, editable)
- Provider: Selcom (Tanzania)
- "Withdraw" button
- Fee notice: "Withdrawal fee: TSh 500" (if applicable)
- Processing notice: "Funds arrive within 24 hours"

---

### 5.7 Subscription Plans

#### 5.7.1 Plans Screen
- **Header**: "Choose your bundle"
- **Vehicle type tabs** (if driver has multiple): Bajaj | Car
- **Plan cards** (3 cards, stacked or horizontal scroll):
  - **Daily** — TSh 2,000 (Bajaj) — "24 hours"
  - **Weekly** — TSh 10,000 (Bajaj) — "7 days" — "Save 29%"
  - **Monthly** — TSh 30,000 (Bajaj) — "30 days" — "Best value"
- Each card:
  - Plan name + duration
  - Price (large)
  - Savings percentage vs daily
  - "Keep 100% of earnings" tagline
  - "Purchase" button
- **Current plan info** (if active):
  - "Active: Weekly Bundle"
  - "Expires: Apr 15, 2026"
  - Days remaining progress bar
- **Flat fee alternative** section:
  - "Or drive with flat fee — no upfront cost"
  - "Twende takes 15% per trip"
  - "Switch to Flat Fee" link

#### 5.7.2 Purchase Confirmation Screen
- Plan summary: "Weekly Bajaj Bundle — TSh 10,000"
- Payment method: Mobile Money
- Mobile number: +255 712 XXX XXX
- "Confirm Purchase" button
- Processing state: "Processing payment..."
- Success state: "Bundle activated! You can now go online."
- Failure state: "Payment failed. Please try again."

---

### 5.8 Driver Profile

#### 5.8.1 Profile Screen
- Profile photo (editable)
- Name, phone, email
- Rating: ★ 4.8 (312 trips)
- Member since: "January 2026"
- Revenue model: "Subscription" or "Flat Fee" (with "Switch" link)
- Service categories: Rides ✓, Charter ✓
- "Edit Profile" button

#### 5.8.2 My Vehicles Screen
- List of registered vehicles:
  - Vehicle type icon
  - Plate number
  - Make + color
  - Active badge (green) or Inactive badge (gray)
  - "Set Active" button for inactive vehicles
- "+ Register Vehicle" button

#### 5.8.3 My Documents Screen
- Document checklist (same as onboarding):
  - Document type
  - Status: ✅ Verified, ⏳ Pending, ❌ Rejected (with reason)
  - Expiry date (if applicable)
  - "Re-upload" button for rejected docs
- "+ Upload Document" button

#### 5.8.4 Rating Summary Screen
- Overall rating: ★ 4.8 (large)
- Total ratings: 312
- Distribution bar chart:
  - 5 stars: ████████████ 210
  - 4 stars: █████ 65
  - 3 stars: ██ 25
  - 2 stars: █ 8
  - 1 star: █ 4
- Recent comments section:
  - Rider name (anonymized: "A***a")
  - Stars given
  - Comment text
  - Date

---

### 5.9 Settings & Navigation

#### 5.9.1 Bottom Navigation Bar
- 4 tabs:
  - **Home** (map icon) — online/offline, ride flow
  - **Marketplace** (store icon) — charter/cargo bookings
  - **Wallet** (wallet icon) — balance, earnings, withdraw
  - **Profile** (person icon) — profile, vehicles, documents, settings

#### 5.9.2 Settings Screen (inside Profile tab)
- Language: Swahili / English
- Theme: Light / Dark / System
- Notifications: Push toggle
- Navigation app: Google Maps / Waze (for ride navigation)
- About: Version, Terms, Privacy
- Delete Account
- Log Out

---

## 6. Shared UI Patterns

These patterns appear across both apps and should be part of the design system:

### 6.1 Loading States
- **Skeleton/shimmer** for list loading (NOT spinner)
- **Button loading**: text replaced with small spinner, button disabled
- **Full-screen loading**: Twende logo + pulsing animation
- **Pull to refresh**: custom branded refresh indicator

### 6.2 Empty States
- Illustration (custom, not generic)
- Short message
- Action button (when applicable)
- Examples: No rides yet, No notifications, No bookings

### 6.3 Error States
- Illustration (error-themed)
- Error message (human-friendly, not technical)
- "Try Again" button
- "Contact Support" link for persistent errors

### 6.4 Toasts / Snackbars
- Success: green background, checkmark icon
- Error: red background, X icon
- Info: blue background, info icon
- Auto-dismiss after 3 seconds
- Swipe to dismiss

### 6.5 Bottom Sheets
- Drag handle at top
- Snap points: collapsed, half, expanded
- Rounded top corners
- Scrim/overlay behind

### 6.6 Map Markers
- **Custom driver markers**: small vehicle icons (bajaj, boda, car) facing direction of travel
- **Pickup marker**: green circle with arrow
- **Dropoff marker**: red/orange pin
- **Route polyline**: primary color, medium weight, with direction arrows

---

## 7. Micro-Interactions & Animations

| Interaction | Animation |
|---|---|
| Go Online toggle | Ripple + color transition + haptic |
| Ride offer appears | Slide up from bottom with bounce + sound |
| Countdown timer | Smooth circular countdown depletion |
| OTP digit entry | Scale pop on each digit entered |
| Rating stars | Sequential fill with stagger delay |
| Fare boost | Fare number animates up (counter effect) |
| Rejection counter | Pulse + number increment animation |
| Free ride earned | Confetti + celebration animation |
| Status transitions | Smooth cross-fade between states |
| Map camera | Smooth animated camera movements |
| Pull to refresh | Custom branded animation (vehicle driving) |
| Skeleton loading | Shimmer left-to-right sweep |

---

## 8. Accessibility Requirements

- Minimum touch target: 48x48 dp
- Color contrast ratio: 4.5:1 minimum (WCAG AA)
- All images have alt text / semantic labels
- Screen reader compatible (test with TalkBack + VoiceOver)
- Font scaling support (up to 200%)
- No information conveyed by color alone (use icons + text)

---

## 9. Screen Count Summary

| App | Category | Screens |
|---|---|---|
| **Rider** | Auth/Onboarding | 5 |
| | Home/Map | 3 |
| | Ride Flow | 6 |
| | Charter | 4 |
| | Cargo | 3 |
| | Loyalty | 1 |
| | Profile/Settings | 6 |
| | **Rider Total** | **~28 screens** |
| **Driver** | Auth/Onboarding | 7 |
| | Revenue Model | 1 |
| | Home/Status | 2 |
| | Ride Offer Flow | 5 |
| | Marketplace | 2 |
| | Wallet/Earnings | 3 |
| | Subscription | 2 |
| | Profile/Settings | 5 |
| | **Driver Total** | **~27 screens** |
| **Total** | | **~55 unique screens** |

Each screen needs: light mode + dark mode = **~110 screen designs**.
Plus component library, prototypes, and assets.

---

## 10. Reference Apps for Inspiration

Study these apps for UI patterns and interactions:

| App | What to study |
|---|---|
| **Uber** | Map interaction, ride flow, driver earnings |
| **Bolt** | Clean UI, vehicle selection, fare display |
| **InDrive** | Fare negotiation UI (similar to our fare boost) |
| **Careem** | Multi-service tabs (ride/food/delivery) |
| **Gojek** | Multi-service home screen, Southeast Asian market |
| **SafeBoda** | African market ride-hailing (Uganda) |

---

## 11. Timeline & Deliverable Expectations

### Phase 1 (Priority): Design System + Rider Ride Flow
- Design system (colors, typography, components)
- Rider auth screens (5)
- Rider home + ride request + tracking + complete (9)
- ~14 screens + component library

### Phase 2: Rider Booking + Driver Core
- Charter booking flow (4)
- Cargo booking flow (3)
- Rider remaining screens (6)
- Driver auth + onboarding (7)
- Driver home + ride flow (7)
- ~27 screens

### Phase 3: Driver Remaining + Polish
- Driver marketplace + wallet + subscription (7)
- Driver profile + settings (5)
- All remaining screens
- Prototype creation
- Final polish + handoff
- ~14 screens + prototypes
