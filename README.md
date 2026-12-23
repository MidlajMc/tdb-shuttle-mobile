# TDB Shuttle
 
Pilgrim shuttle-bus seat booking app for iOS, built with SwiftUI and an in-app mock API.
 
> The assessment sheet specifies Flutter. This submission is native SwiftUI.
 
## App screenshots
| Splash | Seat selection |
|---|---|
| <img src="docs/screens/splash.png" width="220" alt="Splash screen"> | <img src="docs/screens/seats.png" width="220" alt="Seat map"> |
 
## Design mock-ups
These are design references, so the app may differ in detail.
 
| Trips | Book seats | My bookings | States |
|---|---|---|---|
| <img src="docs/screens/trips.png" width="220" alt="Trips design"> | <img src="docs/screens/book.png" width="220" alt="Booking design"> | <img src="docs/screens/bookings.png" width="220" alt="My bookings design"> | <img src="docs/screens/states.png" width="220" alt="States design"> |
 
## Features
- **Trips:** pick a route and one of the next 7 days; departure times in IST and seats left.
- **Booking:** name, 10-digit phone number and seat map; full and departed trips can't be booked.
- **Safe submit:** the button is disabled while sending, and a retry reuses the request key.
- **My bookings:** look up by phone, cancel with confirmation, roll back if the call fails.
- **Deep link and restore:** route and date are saved and can be opened from a link.
- **Language and accessibility:** English and Malayalam, VoiceOver labels and announcements.
 
## Run
1. Clone the repo and open `TDBShuttleApp.xcodeproj` in Xcode.
2. In Target → Info → URL Types, check that the scheme `tdbshuttle` exists.
3. Choose an iPhone simulator (iOS 17.6+) and press Cmd+R.
 
## Test
Press Cmd+U. Tests in `TDBShuttleAppTests/` cover seat counts, overbooking, repeated requests, stale responses and deep links. There are no UI (widget) tests.
 
## Deep link
```bash
xcrun simctl openurl booted "tdbshuttle://trips?route=NLK-PMB&date=YYYY-MM-DD"
```
Use a date within the next 7 days.
 
## Structure
| Path | Contents |
|---|---|
| `Model/` | Route, Trip, Booking, errors, IST helpers |
| `Service/MockAPI.swift` | In-memory actor acting as the server |
| `ViewModel/TripsViewModel.swift` | Selection, loading state, retry, deep link |
| `TripScreen/` | Route and date pickers, trip list |
| `BookingScreen/` | Form, seat map, success view |
| `MyBookingScreen/` | Lookup and cancellation |
| `Utilities/` | Colours, copy, loading and message cards |
 
## Mock API
Every call takes 200–1500 ms and fails 20% of the time. It seeds 3 routes with 7 days of trips. Data resets when the app restarts.
 
| Function | Purpose |
|---|---|
| `getRoutes()` | List routes |
| `getTrips(routeID:date:)` | Trips for a day |
| `getTakenSeats(tripID:)` | Seats already sold |
| `createBooking(_:)` | Book seats; the same key books once |
| `getBookings(phone:)` | A pilgrim's bookings |
| `cancelBooking(id:)` | Cancel and release seats |
 
## Decisions and assumptions
- `MockAPI` is an actor, so concurrent bookings can't corrupt seat counts.
- Network errors on loads are retried up to 3 times.
- Seat selection is an addition beyond the sheet.
- iOS has no system back button, so "Previous selection" does that job.
 
## Known limitations
- The retry key is lost if you leave the booking screen.
- `createBooking` checks the seat count, not the specific seat numbers.
- Early work was committed directly to `main`.
 
## Pull requests
| Problem | PR |
|---|---|
| P1 Trip list and booking | <link> |
| P2 Deep links and restore | <link> |
| P3 Safe submit | <link> |
| P4 My bookings | <link> |
| P5 Accessibility and Malayalam | <link> |
 
