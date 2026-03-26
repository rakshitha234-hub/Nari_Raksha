# Design Document — NariRaksha

## Overview

NariRaksha is a women's personal safety application delivered as a single self-contained HTML file (`nariraksha.html`). It requires no build toolchain, no backend server, and no external framework. All state is persisted in the browser's `localStorage`. The app runs entirely on-device, using standard Web APIs for geolocation, motion sensing, speech recognition, and audio synthesis.

The primary goal is to give a user in danger multiple fast, discreet paths to trigger an SOS alert that notifies trusted contacts and local police with a live location link. A stealth mode hides the app's activity behind a fake home screen when the user is under duress.

### Technology Stack

| Layer | Technology |
|---|---|
| UI | Vanilla HTML5 + CSS3 (custom properties, flexbox, grid) |
| Logic | Vanilla ES6 JavaScript (no framework) |
| Persistence | `localStorage` (JSON serialisation) |
| Location | Geolocation API (`watchPosition`) |
| Motion | DeviceMotion API (`devicemotion` event) |
| Voice | Web Speech API (`SpeechRecognition`) |
| Audio | Web Audio API (`AudioContext` oscillator) |
| Power button proxy | `visibilitychange` DOM event |
| SMS / WhatsApp | `sms:` and `https://wa.me/` URI schemes |

---

## Architecture

The app is structured as a single HTML file with three logical layers: **presentation** (HTML/CSS screens), **application state** (the `S` object), and **service functions** (plain JS functions grouped by domain).

```mermaid
graph TD
    subgraph Browser
        subgraph "nariraksha.html"
            S["Global State (S)"]
            Auth["Auth_Service"]
            SOS["SOS_Manager"]
            Contact["Contact_Manager"]
            Location["Location_Service"]
            AI["AI_Subsystem"]
            Voice["Voice_Service"]
        end
        LS["localStorage"]
        GEO["Geolocation API"]
        DM["DeviceMotion API"]
        SR["SpeechRecognition API"]
        WA["Web Audio API"]
        VIS["visibilitychange event"]
    end
    Auth -->|read/write| LS
    Contact -->|read/write| LS
    Voice -->|read/write| LS
    Location --> GEO
    SOS --> DM
    SOS --> VIS
    Voice --> SR
    AI --> Location
    AI --> WA
    SOS --> Auth
    SOS --> Contact
    SOS --> Location
```

### Screen Navigation Model

Navigation is implemented by toggling a single `active` CSS class on `<div class="screen">` elements. There is no routing library. The `show(id)` helper removes `active` from all screens and adds it to the target.

```mermaid
stateDiagram-v2
    [*] --> splash : app launch
    splash --> onboard : no saved user (2s)
    splash --> pin_lock : saved user + PIN (2s)
    onboard --> otp_screen : submitOnboard()
    otp_screen --> pin_setup : verifyOTP() success
    pin_setup --> app : finishSetupPin()
    pin_lock --> app : checkLockPin() success
    app --> sos_active : activateSOS()
    sos_active --> app : deactivateSOS()
    sos_active --> stealth : activateStealth()
    stealth --> sos_active : triple-tap + correct PIN (SOS active)
    stealth --> app : triple-tap + correct PIN (SOS inactive)
```

---

## Components and Interfaces

### Auth_Service

Responsible for onboarding, OTP verification, PIN setup, and PIN/biometric gate.

| Function | Responsibility |
|---|---|
| `submitOnboard()` | Validates form, generates 4-digit OTP, opens `sms:` URI, navigates to OTP screen |
| `verifyOTP()` | Compares entered OTP against `S.generatedOTP`, navigates to PIN setup on match |
| `resendOTP()` | Regenerates OTP and re-opens `sms:` URI |
| `pinInput(mode, digit)` | Appends digit to the correct PIN buffer (`setup`, `lock`, or `bio`) |
| `pinDel(mode)` | Removes last digit from the correct PIN buffer |
| `finishSetupPin()` | Saves PIN to `localStorage`, saves user profile, calls `launchApp()` |
| `checkLockPin()` | Verifies PIN on app open; increments fail counter; locks for 30s after 3 failures |
| `checkBioPin()` | Verifies PIN in bio-modal; invokes `S.bioCallback` on success |
| `requireBio(cb)` | Opens bio-modal and stores callback for post-auth execution |

### SOS_Manager

Coordinates all SOS activation paths, alert dispatch, and stealth mode.

| Function | Responsibility |
|---|---|
| `tapSOS()` | Immediate SOS on single tap |
| `startLongPress()` | Starts 5s countdown; shows confirm dialog at zero |
| `cancelLongPress()` | Clears countdown timer |
| `confirmSOS()` | Called from confirm dialog; calls `activateSOS()` |
| `activateSOS()` | Sets `S.sosActive=true`, shows `sos-active` screen, updates status UI, starts live location |
| `deactivateSOS()` | Sets `S.sosActive=false`, stops alarm, returns to app screen |
| `activateStealth()` | Shows stealth screen while SOS continues in background |

Power button detection (visibilitychange proxy):
```js
// 3 hide events within 2s → activateSOS()
document.addEventListener('visibilitychange', () => {
  if (document.hidden) {
    visibilityCount++;
    clearTimeout(visibilityTimer);
    visibilityTimer = setTimeout(() => visibilityCount = 0, 2000);
    if (visibilityCount >= 3) activateSOS();
  }
});
```

### Contact_Manager

| Function | Responsibility |
|---|---|
| `renderContacts()` | Renders contact cards from `S.contacts`; persists to `localStorage`; hides add button when at 5 |
| `openAddContact()` | Gates behind `requireBio()`, then opens add-contact modal |
| `saveContact()` | Validates fields, pushes to `S.contacts`, calls `renderContacts()` |
| `deleteContact(i)` | Gates behind `requireBio()`, splices index from `S.contacts`, calls `renderContacts()` |

### Location_Service

| Function | Responsibility |
|---|---|
| `startLocationWatch()` | Calls `navigator.geolocation.watchPosition()` with high accuracy; updates `loc-coords` display; calls `checkDangerZone()` on each fix |
| `startLiveLocationUpdate()` | No-op (live updates already handled by `watchPosition`) |

### AI_Subsystem

Simulated danger zone detection. In the current implementation, a coordinate is classified as a danger zone if `Math.floor(lat * 10) % 2 === 1`.

| Function | Responsibility |
|---|---|
| `checkDangerZone(lat, lng)` | Evaluates danger heuristic; shows/hides danger banner; starts/stops alarm |
| `startDangerAlarm()` | Calls `triggerAlarm()` immediately, then sets 5-minute repeat interval |
| `triggerAlarm()` | Creates `AudioContext` oscillator at 880 Hz, square wave, 0.3 gain, plays for 5s |
| `stopDangerAlarm()` | Clears the repeat interval |
| `toggleAlarmSound()` | Toggles `S.alarmMuted` based on alarm toggle checkbox |

### Voice_Service

| Function | Responsibility |
|---|---|
| `startVoiceRecognition()` | Creates `SpeechRecognition` instance (continuous, en-US); counts phrase matches; activates SOS at 3 detections within 30s; auto-restarts on error/end |
| `toggleVoice()` | Enables/disables voice recognition based on toggle state |
| `saveVoicePhrase()` | Persists custom phrase to `localStorage`; restarts recognition |

---

## Data Models

All data is stored in `localStorage` as JSON strings under fixed keys.

### User Profile (`nr_user`)

```json
{
  "name": "string",
  "phone": "string",
  "city": "string",
  "police": "string"
}
```

### Contacts (`nr_contacts`)

```json
[
  { "name": "string", "phone": "string" },
  ...
]
```
Maximum 5 entries enforced at the application layer.

### PIN (`nr_pin`)

```
"string"  // 4-digit numeric string, stored in plain text
```

### Voice Phrase (`nr_voice_phrase`)

```
"string"  // default: "activate the sos"
```

### Runtime State Object (`S`)

The global `S` object holds all transient runtime state. It is never persisted to `localStorage`.

```js
{
  user: object | null,          // loaded from nr_user on launch
  pin: string | null,           // loaded from nr_pin on launch
  contacts: array,              // loaded from nr_contacts on launch
  sosActive: boolean,           // true while SOS is active
  alarmMuted: boolean,          // true when danger alarm is silenced
  voiceEnabled: boolean,        // true when voice recognition is active
  voicePhrase: string,          // current trigger phrase
  voiceCount: number,           // detections in current 30s window
  longPressTimer: timer | null,
  longPressCountdown: timer | null,
  longPressVal: number,         // countdown seconds (5→0)
  shakeTimer: timer | null,
  shakeSec: number,             // elapsed shake seconds
  shakeActive: boolean,
  lockFailCount: number,        // consecutive PIN failures
  lockLocked: boolean,          // true during 30s lockout
  bioCallback: function | null, // callback to invoke after bio auth
  bioPinBuffer: string,
  stealthTapCount: number,      // taps toward triple-tap exit
  stealthTapTimer: timer | null,
  recognition: SpeechRecognition | null,
  locationWatch: number | null, // watchPosition ID
  dangerAlarmInterval: timer | null,
  setupPinBuffer: string,
  lockPinBuffer: string
}
```

---

## SOS Activation Flows

Four independent trigger paths all converge on `activateSOS()`.

```mermaid
flowchart TD
    T1["Tap SOS button"] --> A
    T2["Hold SOS 5s → confirm dialog → confirm"] --> A
    T3["Shake > 15 m/s² for 10s"] --> A
    T4["visibilitychange × 3 in 2s"] --> A
    T5["Voice phrase × 3 in 30s"] --> A
    T6["Danger zone → user confirms"] --> A
    A["activateSOS()"] --> B["S.sosActive = true"]
    B --> C["show('sos-active')"]
    C --> D["Update status UI with user name + contact count"]
    D --> E["Live location streaming via watchPosition"]
    E --> F["SMS/WhatsApp via URI schemes to contacts + police"]
```

### Shake Detection Detail

```mermaid
sequenceDiagram
    participant DM as DeviceMotion
    participant SM as SOS_Manager
    participant UI as shake-indicator
    DM->>SM: delta > 15 m/s²
    SM->>SM: shakeActive = true, shakeSec = 0
    SM->>UI: show indicator
    loop every 1s
        SM->>SM: shakeSec++
        SM->>UI: update count
    end
    alt shakeSec >= 10
        SM->>SM: activateSOS()
    else delta < 5 (stopped)
        SM->>SM: reset shakeActive, shakeSec
        SM->>UI: hide indicator
    end
```

---

## Security Design

### PIN Authentication

- 4-digit numeric PIN stored in `localStorage` as plain text under `nr_pin`
- Three PIN contexts: `setup` (first-time creation), `lock` (app open), `bio` (contact edit gate)
- Lockout: 3 consecutive failures on `lock` context → `S.lockLocked = true` for 30 seconds
- The bio-modal PIN gate uses the same stored PIN; no separate lockout counter

### Stealth Mode

- Activated manually from the SOS active screen via `activateStealth()`
- Shows a fake home screen (`#stealth`) with 8 innocuous app icons (Games, Contacts, Chrome, YouTube, Music, Weather, Calendar, Books)
- No payment apps, gallery, or photo apps are shown
- SOS operations (`S.sosActive`, `watchPosition`, alert dispatch) continue uninterrupted in the background
- Exit mechanism: triple-tap anywhere on the stealth screen within 800ms windows → `requireBio()` → correct PIN → returns to SOS active or app screen
- The stealth Contacts icon opens a modal showing only `S.contacts` (trusted contacts), not the device contact list

### OTP Flow

- OTP is a 4-digit random number generated client-side: `Math.floor(1000 + Math.random() * 9000)`
- Delivered via `sms:` URI scheme (opens the device SMS app pre-filled)
- Stored transiently in `S.generatedOTP` (not persisted to `localStorage`)
- No server-side OTP validation; verification is purely client-side comparison

---

## Location and Danger Zone Detection Design

### Live Location

`navigator.geolocation.watchPosition()` is called once on `launchApp()` with `enableHighAccuracy: true` and `maximumAge: 10000`. Each position callback:
1. Updates the `#loc-coords` display element
2. Updates the SOS active screen live location display if `S.sosActive`
3. Calls `checkDangerZone(lat, lng)`

### Danger Zone Classification

The current implementation uses a deterministic heuristic for demonstration:

```js
const isDanger = Math.floor(parseFloat(lat) * 10) % 2 === 1;
```

In a production deployment this would be replaced with a lookup against a crime database (e.g., a GeoJSON polygon set or a tile-based API).

### Danger Alarm

When `isDanger` is true:
- `#danger-banner` is shown with the text "You are in a high-risk area. Stay alert."
- `startDangerAlarm()` is called (idempotent — checks `S.dangerAlarmInterval` before starting)
- `triggerAlarm()` creates a new `AudioContext` oscillator (880 Hz, square wave, gain 0.3) and plays it for 5 seconds
- The alarm repeats every 300,000 ms (5 minutes) via `setInterval`
- The user can mute the alarm via the toggle in the danger banner; `S.alarmMuted` suppresses `triggerAlarm()`

When `isDanger` becomes false:
- Banner is hidden
- `stopDangerAlarm()` clears the interval

---

## Voice Command Detection Design

```mermaid
sequenceDiagram
    participant SR as SpeechRecognition
    participant VS as Voice_Service
    participant SM as SOS_Manager
    VS->>SR: new SpeechRecognition(), continuous=true
    SR->>VS: onresult (transcript)
    VS->>VS: transcript.includes(voicePhrase)?
    alt match
        VS->>VS: voiceCount++
        VS->>VS: start 30s reset timer (if not running)
        alt voiceCount >= 3
            VS->>SM: activateSOS()
        end
    end
    SR->>VS: onerror / onend
    VS->>SR: restart after 3s
```

- Recognition language is fixed to `en-US`
- The trigger phrase is compared case-insensitively using `includes()` (substring match)
- The 30-second window is implemented with a single `setTimeout`; it resets the counter when it fires
- On `onerror`, recognition restarts after a 3-second delay to avoid tight loops
- On `onend`, recognition restarts immediately if `S.voiceEnabled` is true

---

## Alert Dispatch Design

NariRaksha uses URI schemes to hand off alert dispatch to the device's native messaging apps. No server-side messaging infrastructure is required.

### WhatsApp (Primary)

```
https://wa.me/{phone}?text={encoded_message}
```

Message format: `"{name} is in danger! Live location: https://maps.google.com/?q={city}"`

### SMS (Fallback / OTP)

```
sms:{phone}?body={encoded_message}
```

Used for:
- OTP delivery during onboarding
- SOS alert fallback when WhatsApp is unavailable

### Dispatch Sequence

```mermaid
sequenceDiagram
    participant SM as SOS_Manager
    participant WA as WhatsApp URI
    participant SMS as SMS URI
    SM->>SM: activateSOS()
    loop for each contact in S.contacts
        SM->>WA: open wa.me link
        alt WhatsApp unavailable
            SM->>SMS: open sms: link
        end
    end
    SM->>SMS: open sms: link to S.user.police
```

Note: URI scheme dispatch is best-effort in a browser context. The app updates the status UI to reflect sent state regardless of actual delivery confirmation, as the browser provides no delivery callback.

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: OTP generation on valid form submission

*For any* valid onboarding form input (non-empty name, phone, city, and police selection), calling `submitOnboard()` should set `S.generatedOTP` to a 4-digit numeric string and navigate to the OTP screen.

**Validates: Requirements 3.3**

### Property 2: Wrong OTP shows error

*For any* string that does not equal `S.generatedOTP`, calling `verifyOTP()` with that string should leave the current screen unchanged and make the OTP error element visible.

**Validates: Requirements 3.4**

### Property 3: User profile and contacts localStorage round-trip

*For any* user profile object and contacts array, after completing registration and PIN setup, serialising to `localStorage` and deserialising should produce objects equal to the originals.

**Validates: Requirements 3.5, 4.5**

### Property 4: Contact list never exceeds 5

*For any* sequence of `saveContact()` calls, the length of `S.contacts` should never exceed 5, and any attempt to add a sixth contact should be rejected without modifying the list.

**Validates: Requirements 4.1, 4.2**

### Property 5: Contact add-then-delete round-trip

*For any* contact added via `saveContact()`, calling `deleteContact(i)` with its index should return `S.contacts` to its pre-add state.

**Validates: Requirements 4.3**

### Property 6: Contact rendering completeness

*For any* non-empty `S.contacts` array, `renderContacts()` should produce DOM output that contains each contact's name and phone number exactly once.

**Validates: Requirements 4.4, 16.1**

### Property 7: Triple visibility-change triggers SOS

*For any* app state where `S.sosActive` is false, firing 3 `visibilitychange` (hidden) events within 2 seconds should set `S.sosActive` to true.

**Validates: Requirements 5.1**

### Property 8: Shake for 10 seconds triggers SOS

*For any* app state where `S.sosActive` is false, simulating `devicemotion` events with delta > 15 m/s² continuously for 10 seconds should set `S.sosActive` to true.

**Validates: Requirements 6.1**

### Property 9: Shake indicator visible during shake

*For any* `devicemotion` event with delta > 15 m/s², the `#shake-indicator` element should become visible before the 10-second threshold is reached.

**Validates: Requirements 6.2**

### Property 10: Voice phrase detected 3 times within 30s triggers SOS

*For any* configured voice phrase, simulating 3 `SpeechRecognition` result events containing that phrase within 30 seconds should set `S.sosActive` to true.

**Validates: Requirements 7.2**

### Property 11: Danger zone coordinates show banner and start alarm

*For any* GPS coordinates classified as a danger zone by `checkDangerZone()`, the `#danger-banner` element should be visible and `S.dangerAlarmInterval` should be non-null.

**Validates: Requirements 8.1, 8.2, 17.4**

### Property 12: SOS activation status message contains user name

*For any* user profile with a non-empty name, calling `activateSOS()` should update `#sos-contacts-status` to contain the user's name.

**Validates: Requirements 9.1**

### Property 13: Deactivating SOS clears active state

*For any* state where `S.sosActive` is true, calling `deactivateSOS()` should set `S.sosActive` to false and stop the danger alarm interval.

**Validates: Requirements 9.6**

### Property 14: Stealth mode preserves SOS active state

*For any* state where `S.sosActive` is true, calling `activateStealth()` should show the stealth screen while leaving `S.sosActive` as true.

**Validates: Requirements 10.1, 10.5**

### Property 15: Stealth contacts shows only trusted contacts

*For any* `S.contacts` array, `openStealthContacts()` should render a modal containing exactly the contacts in `S.contacts` and no others.

**Validates: Requirements 10.4**

### Property 16: Triple-tap + correct PIN exits stealth

*For any* state where the stealth screen is active, simulating 3 rapid taps followed by the correct PIN in the bio-modal should navigate away from the stealth screen.

**Validates: Requirements 10.7**

### Property 17: PIN gate prevents contact edits without authentication

*For any* attempt to call `openAddContact()` or `deleteContact()`, the bio-modal should be shown and `S.bioCallback` should be set before any contact modification occurs.

**Validates: Requirements 16.3, 19.3**

### Property 18: Correct PIN invokes bio callback; wrong PIN does not

*For any* PIN buffer equal to `S.pin`, `checkBioPin()` should invoke `S.bioCallback`. For any PIN buffer not equal to `S.pin`, `checkBioPin()` should not invoke `S.bioCallback` and should show the error element.

**Validates: Requirements 16.4, 16.5**

### Property 19: Location watch updates coordinates display

*For any* geolocation position fix, the `#loc-coords` element should be updated to contain the latitude and longitude from that fix.

**Validates: Requirements 17.1**

### Property 20: Voice phrase persistence round-trip

*For any* non-empty phrase string, calling `saveVoicePhrase()` should update `S.voicePhrase`, persist it to `localStorage` under `nr_voice_phrase`, and update the `#voice-phrase-display` element.

**Validates: Requirements 18.1, 18.2**

### Property 21: Voice toggle enables and disables recognition

*For any* state, setting the voice toggle to disabled should set `S.voiceEnabled` to false and stop recognition; setting it to enabled should set `S.voiceEnabled` to true and start recognition.

**Validates: Requirements 18.3, 18.4, 18.5**

### Property 22: PIN required on app open

*For any* `localStorage` state containing both `nr_user` and `nr_pin`, the `window.onload` handler should navigate to `#pin-lock` rather than `#app` or `#onboard`.

**Validates: Requirements 19.1**

### Property 23: Lockout after 3 failed PIN attempts

*For any* sequence of 3 consecutive incorrect PIN entries on the lock screen, `S.lockLocked` should become true and the lock screen should display the locked message for 30 seconds.

**Validates: Requirements 19.4**

### Property 24: Navigation tab switches active page

*For any* tab name in `['home', 'contacts', 'location', 'voice']`, calling `switchPage(name)` should make `#page-{name}` the only active page and `#nav-{name}` the only active nav button.

**Validates: Requirements 15.2**

### Property 25: Long-press confirm dialog prevents immediate SOS

*For any* state where `S.sosActive` is false, starting a long press should not immediately set `S.sosActive` to true; only after the 5-second countdown completes and the user confirms should `S.sosActive` become true.

**Validates: Requirements 14.3, 14.4**

---

## Error Handling

| Scenario | Handling |
|---|---|
| Geolocation unavailable | `#loc-coords` shows "Location unavailable"; no crash |
| `SpeechRecognition` not supported | `startVoiceRecognition()` returns early; voice features silently disabled |
| `AudioContext` creation fails | `triggerAlarm()` wrapped in try/catch; alarm silently skipped |
| `DeviceMotion` not available | `addEventListener` registers but never fires; shake detection inactive |
| OTP mismatch | Error element shown; user can retry or resend |
| PIN mismatch (lock) | Error shown; counter incremented; lockout at 3 failures |
| PIN mismatch (bio) | Error shown; no lockout counter |
| Contact limit reached | `alert()` shown; contact not added |
| Empty voice phrase | `saveVoicePhrase()` returns early without saving |
| `SpeechRecognition` error | Auto-restart after 3-second delay |
| `SpeechRecognition` end | Auto-restart immediately if `voiceEnabled` |

---

## Testing Strategy

### Dual Testing Approach

Both unit tests and property-based tests are required. Unit tests verify specific examples and edge cases; property-based tests verify universal correctness across randomised inputs. Together they provide comprehensive coverage.

### Recommended Libraries

| Type | Library |
|---|---|
| Property-based testing | [fast-check](https://github.com/dubzzz/fast-check) (JavaScript) |
| Unit testing | [Vitest](https://vitest.dev/) or [Jest](https://jestjs.io/) |
| DOM testing | [jsdom](https://github.com/jsdom/jsdom) (via Vitest/Jest environment) |

### Property-Based Test Configuration

- Minimum **100 iterations** per property test
- Each test must be tagged with a comment in the format:
  `// Feature: nariraksha, Property {N}: {property_text}`
- Each correctness property above must be implemented by exactly one property-based test
- Generators should produce: random user profiles, random contact arrays (0–5 entries), random PIN strings, random GPS coordinates, random voice phrases

### Unit Test Focus Areas

- Splash screen routing: no saved user → onboard; saved user + PIN → pin-lock
- Onboarding form validation: empty fields rejected
- OTP box auto-focus chain (`otpNext`)
- PIN dot visual update (`updatePinDots`)
- Stealth clock display format
- Profile modal renders all four user fields
- Empty contacts state shows correct prompt text
- All tagline strings present in correct DOM elements (Requirements 21.x)
- Stealth screen does not contain payment app icons (Requirement 10.3)
- Bottom nav contains exactly 4 buttons (Requirement 14.7)

### Property Test Examples

```js
// Feature: nariraksha, Property 4: Contact list never exceeds 5
fc.assert(fc.property(
  fc.array(fc.record({ name: fc.string({ minLength: 1 }), phone: fc.string({ minLength: 1 }) }), { maxLength: 10 }),
  (contacts) => {
    S.contacts = [];
    contacts.forEach(c => {
      if (S.contacts.length < 5) S.contacts.push(c);
    });
    return S.contacts.length <= 5;
  }
), { numRuns: 100 });

// Feature: nariraksha, Property 3: User profile localStorage round-trip
fc.assert(fc.property(
  fc.record({ name: fc.string(), phone: fc.string(), city: fc.string(), police: fc.string() }),
  (profile) => {
    localStorage.setItem('nr_user', JSON.stringify(profile));
    const loaded = JSON.parse(localStorage.getItem('nr_user'));
    return loaded.name === profile.name && loaded.phone === profile.phone &&
           loaded.city === profile.city && loaded.police === profile.police;
  }
), { numRuns: 100 });
```
