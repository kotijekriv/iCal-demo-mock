# iCal Mock Feeds

Mock iCal (.ics) files for testing villa rental booking sync systems. These files simulate external calendar feeds from platforms like Airbnb, Booking.com, and VRBO.

## Overview

This repository contains 21 iCal files organized into:
- **5 villa folders** with realistic booking patterns
- **7 edge case calendars** for testing sync edge cases
- **1 update test calendar** for testing sync change detection

**Date range:** December 1, 2025 - January 1, 2027 (13 months)

## How to Use

Use the **raw URL** of each .ics file in your calendar sync system:

```
https://raw.githubusercontent.com/kotijekriv/iCal-demo-mock/main/villa-1/airbnb.ics
```

### Getting the Raw URL

1. Navigate to the .ics file on GitHub
2. Click the "Raw" button
3. Copy the URL from your browser's address bar

## Calendar Descriptions

### Villa Calendars

| File | Villa | Platform | Pattern | Description |
|------|-------|----------|---------|-------------|
| `villa-1/airbnb.ics` | Villa 1 | Airbnb | High demand | 10 bookings, busy summer, mix of short/long stays |
| `villa-1/booking-com.ics` | Villa 1 | Booking.com | High demand | 8 longer stays (7-10 nights), winter bookings |
| `villa-1/vrbo.ics` | Villa 1 | VRBO | High demand | 5 week-long stays, shoulder seasons |
| `villa-2/airbnb.ics` | Villa 2 | Airbnb | Moderate | 6 bookings scattered throughout the year |
| `villa-2/booking-com.ics` | Villa 2 | Booking.com | Moderate | 5 bookings with gaps between |
| `villa-3/airbnb.ics` | Villa 3 | Airbnb | Mixed | 5 bookings |
| `villa-3/booking-com.ics` | Villa 3 | Booking.com | Mixed | 4 bookings |
| `villa-3/owner-blocks.ics` | Villa 3 | Owner | Mixed | 4 owner blocks (vacation, maintenance) |
| `villa-4/airbnb.ics` | Villa 4 | Airbnb | Seasonal | 7 bookings, heavy summer (Jun-Sep) |
| `villa-4/vrbo.ics` | Villa 4 | VRBO | Seasonal | 5 shoulder season bookings (Apr-May, Oct) |
| `villa-5/booking-com.ics` | Villa 5 | Booking.com | Low demand | Only 3 bookings, large gaps |
| `villa-5/manual-blocks.ics` | Villa 5 | Manual | Low demand | 3 maintenance blocks |

### Edge Case Calendars

| File | Test Case | Description |
|------|-----------|-------------|
| `edge-cases/overlapping-bookings.ics` | Overlap handling | 6 events with 3 overlap scenarios: multi-day overlap, 1-day overlap, contained booking |
| `edge-cases/same-day-turnover.ics` | Same-day check-in/out | 4 consecutive bookings where checkout = next check-in |
| `edge-cases/long-stay-bookings.ics` | Extended stays | 3 bookings of 45-60 days each |
| `edge-cases/single-day-blocks.ics` | Minimal blocks | 9 single-day blocks (cleaning, inspection, maintenance) |
| `edge-cases/back-to-back-bookings.ics` | Continuous occupancy | 5 back-to-back bookings with no gaps (Dec 1 - Jan 4) |
| `edge-cases/fully-booked.ics` | 100% blocked | Single event blocking entire 13-month period |
| `edge-cases/mostly-empty.ics` | Minimal bookings | Only 2 bookings in 13 months |

### Update Test Calendar

| File | Purpose |
|------|---------|
| `update-test/changing-calendar.ics` | Test sync change detection |

## Update Testing Instructions

The `update-test/changing-calendar.ics` file is designed to test how your sync system detects calendar changes.

### Initial State (v1)
The file starts with 3 bookings:
- Event 1: Dec 15-20, 2025
- Event 2: Jan 10-17, 2026
- Event 3: Feb 5-12, 2026

### Testing Workflow

1. **Import** the calendar into your system (3 bookings)
2. **Edit** the file on GitHub to simulate changes
3. **Re-sync** to verify your system detects the changes

### Version 2 (Copy-paste to test additions and deletions)

Replace the file content with this to add a booking and remove Event 2:

```ics
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//Mock iCal Generator//EN
CALSCALE:GREGORIAN
METHOD:PUBLISH
X-WR-CALNAME:Update Test - Changing Calendar (v2)
BEGIN:VEVENT
DTSTART;VALUE=DATE:20251215
DTEND;VALUE=DATE:20251220
DTSTAMP:20251201T091534Z
UID:update-test-001@ical-mock-feeds.github.io
SUMMARY:Airbnb (HM5829174360)
DESCRIPTION:Reservation from Airbnb - Event 1
STATUS:CONFIRMED
END:VEVENT
BEGIN:VEVENT
DTSTART;VALUE=DATE:20260205
DTEND;VALUE=DATE:20260212
DTSTAMP:20260115T102437Z
UID:update-test-003@ical-mock-feeds.github.io
SUMMARY:Reserved - VRBO
DESCRIPTION:Booking reference: HA9182735 - Event 3
STATUS:CONFIRMED
END:VEVENT
BEGIN:VEVENT
DTSTART;VALUE=DATE:20260301
DTEND;VALUE=DATE:20260307
DTSTAMP:20260215T143826Z
UID:update-test-004@ical-mock-feeds.github.io
SUMMARY:Booking.com (8291736450)
DESCRIPTION:CLOSED - Not available - Event 4 (NEW)
STATUS:CONFIRMED
END:VEVENT
END:VCALENDAR
```

**Changes from v1:**
- Removed: Event 2 (Jan 10-17)
- Added: Event 4 (Mar 1-7, 2026)

### Version 3 (Copy-paste to test modifications)

Replace with this to modify Event 3's dates:

```ics
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//Mock iCal Generator//EN
CALSCALE:GREGORIAN
METHOD:PUBLISH
X-WR-CALNAME:Update Test - Changing Calendar (v3)
BEGIN:VEVENT
DTSTART;VALUE=DATE:20251215
DTEND;VALUE=DATE:20251220
DTSTAMP:20251201T091534Z
UID:update-test-001@ical-mock-feeds.github.io
SUMMARY:Airbnb (HM5829174360)
DESCRIPTION:Reservation from Airbnb - Event 1
STATUS:CONFIRMED
END:VEVENT
BEGIN:VEVENT
DTSTART;VALUE=DATE:20260205
DTEND;VALUE=DATE:20260215
DTSTAMP:20260220T102437Z
UID:update-test-003@ical-mock-feeds.github.io
SUMMARY:Reserved - VRBO
DESCRIPTION:Booking reference: HA9182735 - Event 3 (EXTENDED)
STATUS:CONFIRMED
END:VEVENT
BEGIN:VEVENT
DTSTART;VALUE=DATE:20260301
DTEND;VALUE=DATE:20260307
DTSTAMP:20260215T143826Z
UID:update-test-004@ical-mock-feeds.github.io
SUMMARY:Booking.com (8291736450)
DESCRIPTION:CLOSED - Not available - Event 4
STATUS:CONFIRMED
END:VEVENT
END:VCALENDAR
```

**Changes from v2:**
- Modified: Event 3 extended from Feb 12 to Feb 15

## iCal Format Reference

All files follow the iCalendar standard (RFC 5545):

```ics
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//Mock iCal Generator//EN
CALSCALE:GREGORIAN
METHOD:PUBLISH
X-WR-CALNAME:Calendar Name
BEGIN:VEVENT
DTSTART;VALUE=DATE:20251215
DTEND;VALUE=DATE:20251220
DTSTAMP:20251201T120000Z
UID:unique-id@ical-mock-feeds.github.io
SUMMARY:Airbnb (HM1234567890)
DESCRIPTION:Reservation from Airbnb
STATUS:CONFIRMED
END:VEVENT
END:VCALENDAR
```

### Key Points

- **DTEND** is exclusive (checkout date - guest leaves on this day)
- **VALUE=DATE** indicates all-day events (no time component)
- Each event has a unique **UID**
- **DTSTAMP** is the timestamp when the event was created/modified

### Platform-Specific Formats

| Platform | SUMMARY Format | DESCRIPTION |
|----------|----------------|-------------|
| Airbnb | `Airbnb (HMXXXXXXXXXX)` | `Reservation from Airbnb` |
| Booking.com | `Booking.com (XXXXXXXXXX)` | `CLOSED - Not available` |
| VRBO | `Reserved - VRBO` | `Booking reference: HAXXXXXXX` |
| Owner/Manual | `Blocked` or `Not available` | Custom description |

## Raw URL Quick Reference

```
# Villa 1
https://raw.githubusercontent.com/kotijekriv/iCal-demo-mock/main/villa-1/airbnb.ics
https://raw.githubusercontent.com/kotijekriv/iCal-demo-mock/main/villa-1/booking-com.ics
https://raw.githubusercontent.com/kotijekriv/iCal-demo-mock/main/villa-1/vrbo.ics

# Villa 2
https://raw.githubusercontent.com/kotijekriv/iCal-demo-mock/main/villa-2/airbnb.ics
https://raw.githubusercontent.com/kotijekriv/iCal-demo-mock/main/villa-2/booking-com.ics

# Villa 3
https://raw.githubusercontent.com/kotijekriv/iCal-demo-mock/main/villa-3/airbnb.ics
https://raw.githubusercontent.com/kotijekriv/iCal-demo-mock/main/villa-3/booking-com.ics
https://raw.githubusercontent.com/kotijekriv/iCal-demo-mock/main/villa-3/owner-blocks.ics

# Villa 4
https://raw.githubusercontent.com/kotijekriv/iCal-demo-mock/main/villa-4/airbnb.ics
https://raw.githubusercontent.com/kotijekriv/iCal-demo-mock/main/villa-4/vrbo.ics

# Villa 5
https://raw.githubusercontent.com/kotijekriv/iCal-demo-mock/main/villa-5/booking-com.ics
https://raw.githubusercontent.com/kotijekriv/iCal-demo-mock/main/villa-5/manual-blocks.ics

# Edge Cases
https://raw.githubusercontent.com/kotijekriv/iCal-demo-mock/main/edge-cases/overlapping-bookings.ics
https://raw.githubusercontent.com/kotijekriv/iCal-demo-mock/main/edge-cases/same-day-turnover.ics
https://raw.githubusercontent.com/kotijekriv/iCal-demo-mock/main/edge-cases/long-stay-bookings.ics
https://raw.githubusercontent.com/kotijekriv/iCal-demo-mock/main/edge-cases/single-day-blocks.ics
https://raw.githubusercontent.com/kotijekriv/iCal-demo-mock/main/edge-cases/back-to-back-bookings.ics
https://raw.githubusercontent.com/kotijekriv/iCal-demo-mock/main/edge-cases/fully-booked.ics
https://raw.githubusercontent.com/kotijekriv/iCal-demo-mock/main/edge-cases/mostly-empty.ics

# Update Test
https://raw.githubusercontent.com/kotijekriv/iCal-demo-mock/main/update-test/changing-calendar.ics
```

## License

MIT License - Feel free to use these files for testing purposes.
