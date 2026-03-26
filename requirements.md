# Requirements Document

## Introduction

Nariraksha is a women's personal safety mobile application designed to provide rapid SOS alerting, live location sharing, and stealth protection features. The app enables users to trigger emergency alerts through multiple activation methods — including physical gestures, voice commands, and AI-based danger zone detection — and notifies trusted contacts and local police instantly. A fake screen (stealth mode) protects the user from being forced to reveal the app's activity.

## Glossary

- **Nariraksha**: The women's safety mobile application described in this document.
- **User**: The registered individual using the Nariraksha app.
- **SOS**: An emergency alert triggered by the user or the system to signal danger.
- **Trusted_Contact**: A person selected by the user (up to 5) to receive SOS alerts.
- **Emergency_Contact**: Synonym for Trusted_Contact in this document.
- **Local_Police**: The police station number selected by the user during onboarding, used as an SOS recipient.
- **Live_Location**: The real-time GPS coordinates of the user's device, continuously updated.
- **Danger_Zone**: A geographic area identified by the AI subsystem as having a high historical crime rate.
- **Safe_Route**: A navigation path suggested by the AI subsystem that avoids Danger_Zones.
- **Stealth_Mode**: A fake home screen displayed on the device to conceal SOS activity from a threat actor.
- **Fake_Screen**: The UI presented during Stealth_Mode, showing only non-sensitive apps and emergency contacts.
- **Onboarding**: The initial setup flow completed after a fresh install, including sign-in and configuration.
- **AI_Subsystem**: The component responsible for crime zone detection and safe route suggestion.
- **SOS_Manager**: The component responsible for coordinating SOS activation, alert dispatch, and stealth mode.
- **Location_Service**: The component responsible for acquiring and streaming the user's GPS coordinates.
- **Contact_Manager**: The component responsible for storing and managing Trusted_Contacts.
- **Auth_Service**: The component responsible for user registration and authentication via phone number.

---

## Requirements

### Requirement 1: App Branding and Logo

**User Story:** As a user, I want the app to have a recognizable identity, so that I can easily identify Nariraksha on my device.

#### Acceptance Criteria

1. THE Nariraksha SHALL display a logo consisting of two hands forming a U-shape with a women's symbol appearing within the U.
2. THE Nariraksha SHALL use the name "Nariraksha" as the application title on the device home screen and splash screen.

---

### Requirement 2: App Permissions

**User Story:** As a user, I want the app to request only the permissions it needs, so that I understand what access is being granted.

#### Acceptance Criteria

1. WHEN Nariraksha is launched for the first time, THE Nariraksha SHALL request Location permission and explain that it is required for SOS and danger zone detection.
2. WHEN Nariraksha is launched for the first time, THE Nariraksha SHALL request Contacts permission and explain that it is required for selecting Trusted_Contacts.
3. WHEN Nariraksha is launched for the first time, THE Nariraksha SHALL request Microphone permission and explain that it is required for voice-command SOS activation.
4. WHERE the user grants Camera permission, THE Nariraksha SHALL enable camera-based features during SOS activation.
5. IF the user denies Location permission, THEN THE Nariraksha SHALL display an explanation that location access is mandatory and prevent progression past the permission screen until it is granted.
6. IF the user denies Contacts permission, THEN THE Nariraksha SHALL display an explanation that contacts access is mandatory and prevent progression past the permission screen until it is granted.
7. IF the user denies Microphone permission, THEN THE Nariraksha SHALL display an explanation that microphone access is mandatory and prevent progression past the permission screen until it is granted.

---

### Requirement 3: Onboarding and Registration

**User Story:** As a new user, I want to register with my phone number and personal details, so that the app can identify me and personalise SOS messages.

#### Acceptance Criteria

1. WHEN Nariraksha is freshly installed and launched, THE Auth_Service SHALL present the Onboarding flow before any other screen.
2. THE Auth_Service SHALL collect the user's phone number, full name, and at least one additional personal detail (e.g., city or state of residence) during Onboarding.
3. WHEN the user submits the registration form, THE Auth_Service SHALL verify the phone number via a one-time passcode (OTP) sent to that number.
4. IF the OTP entered by the user does not match the sent OTP, THEN THE Auth_Service SHALL display an error message and allow the user to retry.
5. WHEN registration is complete, THE Auth_Service SHALL store the user's profile locally on the device and proceed to the main app screen.
6. WHEN the user selects a Local_Police number during Onboarding, THE Auth_Service SHALL store that number as the designated police contact for SOS dispatch.
7. THE Auth_Service SHALL present a list of local police station numbers filtered by the user's selected city or state during Onboarding.

---

### Requirement 4: Emergency Contact Management

**User Story:** As a user, I want to select up to 5 trusted contacts, so that they receive my SOS alerts.

#### Acceptance Criteria

1. THE Contact_Manager SHALL allow the user to add a maximum of 5 Trusted_Contacts from the device's contact list.
2. IF the user attempts to add a sixth Trusted_Contact, THEN THE Contact_Manager SHALL display an error message stating the maximum of 5 contacts has been reached.
3. THE Contact_Manager SHALL allow the user to remove any existing Trusted_Contact at any time.
4. THE Contact_Manager SHALL display the name and phone number of each saved Trusted_Contact in the contacts management screen.
5. WHEN a Trusted_Contact is added or removed, THE Contact_Manager SHALL persist the updated list immediately to local storage.

---

### Requirement 5: SOS Activation — Power Button Triple Press

**User Story:** As a user in danger, I want to trigger SOS by pressing the power button 3 times quickly, so that I can activate help without looking at my screen.

#### Acceptance Criteria

1. WHEN the user presses the device power button 3 times within 2 seconds, THE SOS_Manager SHALL activate SOS mode.
2. WHILE the device screen is off, THE SOS_Manager SHALL remain capable of detecting the triple power button press.
3. IF the power button is pressed fewer than 3 times within the 2-second window, THEN THE SOS_Manager SHALL reset the press counter and take no action.

---

### Requirement 6: SOS Activation — Shake Gesture

**User Story:** As a user in danger, I want to trigger SOS by shaking my phone rapidly for 10 seconds, so that I have a discreet physical activation method.

#### Acceptance Criteria

1. WHEN the device accelerometer detects continuous shaking above a threshold of 15 m/s² for 10 consecutive seconds, THE SOS_Manager SHALL activate SOS mode.
2. WHILE the shake gesture is in progress, THE SOS_Manager SHALL provide a silent visual countdown indicator on screen if the screen is on.
3. IF the shaking stops before 10 seconds have elapsed, THEN THE SOS_Manager SHALL reset the shake timer and take no action.

---

### Requirement 7: SOS Activation — Voice Command

**User Story:** As a user in danger, I want to trigger SOS by saying "activate the sos" three times, so that I can call for help hands-free.

#### Acceptance Criteria

1. WHILE the Microphone permission is granted and the app is running in the foreground or background, THE SOS_Manager SHALL continuously listen for the voice command "activate the sos".
2. WHEN the phrase "activate the sos" is detected 3 times within a 30-second window, THE SOS_Manager SHALL activate SOS mode.
3. IF fewer than 3 detections occur within the 30-second window, THEN THE SOS_Manager SHALL reset the detection counter and take no action.
4. THE SOS_Manager SHALL process voice command detection on-device to avoid sending audio data to external servers.

---

### Requirement 8: SOS Activation — AI Danger Zone Detection

**User Story:** As a user, I want the app to detect when I enter a high-crime area and suggest safe routes, so that I can avoid danger proactively.

#### Acceptance Criteria

1. WHILE Location permission is granted and the app is running, THE AI_Subsystem SHALL continuously compare the user's Live_Location against a database of Danger_Zones.
2. WHEN the user's Live_Location enters a Danger_Zone, THE AI_Subsystem SHALL display a warning notification and suggest at least one Safe_Route to exit the area.
3. WHEN the user's Live_Location enters a Danger_Zone, THE AI_Subsystem SHALL prompt the user to confirm whether to activate SOS.
4. IF the user confirms SOS activation from the danger zone prompt, THEN THE SOS_Manager SHALL activate SOS mode.
5. IF the user dismisses the danger zone prompt, THEN THE AI_Subsystem SHALL continue monitoring the Live_Location and re-prompt if the user remains in the Danger_Zone for more than 60 seconds.
6. THE AI_Subsystem SHALL update the Danger_Zone database at least once every 24 hours when a network connection is available.

---

### Requirement 9: SOS Alert Dispatch

**User Story:** As a user who has triggered SOS, I want my location and a danger message to be sent to my contacts and police immediately, so that help can be dispatched.

#### Acceptance Criteria

1. WHEN SOS mode is activated, THE SOS_Manager SHALL send a WhatsApp message containing the user's Live_Location link and the text "[User_Name] is in danger" to all saved Trusted_Contacts within 10 seconds.
2. WHEN SOS mode is activated, THE SOS_Manager SHALL send an SMS containing the user's Live_Location link and the text "[User_Name] is in danger" to the saved Local_Police number within 10 seconds.
3. WHILE SOS mode is active, THE Location_Service SHALL stream Live_Location updates to all Trusted_Contacts and the Local_Police number at intervals of no more than 30 seconds.
4. IF a WhatsApp message fails to send to a Trusted_Contact, THEN THE SOS_Manager SHALL fall back to sending an SMS to that contact's phone number.
5. IF the device has no network connectivity when SOS is activated, THEN THE SOS_Manager SHALL queue all alerts and dispatch them immediately when connectivity is restored.
6. WHEN SOS mode is deactivated by the user, THE SOS_Manager SHALL send a follow-up message "[User_Name] is now safe" to all Trusted_Contacts and the Local_Police number.

---

### Requirement 10: Stealth Mode (Fake Screen)

**User Story:** As a user who has been threatened to unlock their phone, I want a fake home screen to appear, so that the threat actor cannot see that SOS is active.

#### Acceptance Criteria

1. WHEN SOS mode is active and the user unlocks the device, THE SOS_Manager SHALL display the Fake_Screen instead of the real home screen.
2. THE Fake_Screen SHALL display only non-sensitive app icons, including games, Google Chrome, YouTube, and a Contacts app.
3. THE Fake_Screen SHALL NOT display icons for payment apps (e.g., PhonePe, Google Pay), gallery apps, or photo apps.
4. WHEN the Contacts app is opened from the Fake_Screen, THE SOS_Manager SHALL display only the user's saved Trusted_Contacts and no other contacts.
5. WHILE the Fake_Screen is displayed, THE SOS_Manager SHALL continue running SOS operations (location streaming and alert dispatch) in the background without any visible indication on the Fake_Screen.
6. THE Fake_Screen SHALL be visually indistinguishable from a standard Android or iOS home screen to a casual observer.
7. WHEN the user enters a predefined secret gesture or PIN on the Fake_Screen, THE SOS_Manager SHALL dismiss the Fake_Screen and return to the real home screen.

---

### Requirement 11: Background Operation and Battery

**User Story:** As a user, I want the app to remain active in the background, so that SOS triggers work even when I am not actively using the app.

#### Acceptance Criteria

1. WHILE the app is running in the background, THE SOS_Manager SHALL maintain all SOS activation listeners (power button, shake, voice command, and AI detection) in an active state.
2. THE Nariraksha SHALL request battery optimisation exemption from the operating system to prevent the background service from being killed.
3. IF the background service is terminated by the operating system, THEN THE Nariraksha SHALL restart the service automatically without requiring user interaction.

---

### Requirement 12: Data Privacy and Security

**User Story:** As a user, I want my personal data and location to be handled securely, so that my information is not exposed to unauthorised parties.

#### Acceptance Criteria

1. THE Nariraksha SHALL store all user profile data and Trusted_Contact information using encrypted local storage.
2. THE Location_Service SHALL transmit Live_Location data only to the user's saved Trusted_Contacts and the Local_Police number, and to no other third parties.
3. THE SOS_Manager SHALL process voice command detection entirely on-device without transmitting audio recordings to any external server.
4. THE Auth_Service SHALL transmit OTP verification requests over HTTPS only.
5. IF the user uninstalls the app, THEN THE Nariraksha SHALL ensure all locally stored personal data is deleted from the device.

---

### Requirement 13: Splash Screen

**User Story:** As a user, I want to see a branded splash screen when I open the app, so that I have a clear and welcoming entry point into Nariraksha.

#### Acceptance Criteria

1. WHEN Nariraksha is launched, THE Nariraksha SHALL display a splash screen showing the app logo (two hands forming a U-shape with a women's symbol inside), the name "NariRaksha", and the official main tagline "Your safety is our first priority".
2. WHEN internet connectivity is available, THE Nariraksha SHALL display the splash screen for exactly 2 seconds before proceeding to the home screen.
3. WHILE internet connectivity is unavailable or the app is loading, THE Nariraksha SHALL display a women-safety themed loading animation on the splash screen until loading is complete.
4. WHEN the splash screen duration or loading completes, THE Nariraksha SHALL navigate automatically to the home screen.

---

### Requirement 14: Home Screen Layout

**User Story:** As a user, I want a clear and prominent SOS button on the home screen, so that I can activate emergency help instantly without searching for controls.

#### Acceptance Criteria

1. THE Nariraksha SHALL display a large red SOS button as the dominant visual element on the home screen, occupying the majority of the screen area.
2. WHEN the user taps the SOS button once, THE SOS_Manager SHALL activate SOS mode immediately without requiring further confirmation.
3. WHEN the user presses and holds the SOS button for 5 seconds, THE SOS_Manager SHALL display a confirmation dialog before activating SOS mode, to prevent accidental triggers.
4. IF the user dismisses the confirmation dialog from a long-press, THEN THE SOS_Manager SHALL cancel the pending SOS activation and return to the idle home screen.
5. THE Nariraksha SHALL display a profile icon in the top-right corner of the home screen showing the user's stored name, phone number, city or state, and local police number.
6. THE Nariraksha SHALL display the app logo and the name "NariRaksha" visibly on the home screen.
7. THE Nariraksha SHALL display a bottom navigation bar on the home screen containing exactly 4 tab icons arranged horizontally: Home, Emergency Contacts, Location, and Voice Command.

---

### Requirement 15: Bottom Navigation Bar

**User Story:** As a user, I want a persistent bottom navigation bar, so that I can switch between the app's main sections without scrolling or searching.

#### Acceptance Criteria

1. THE Nariraksha SHALL display 4 navigation tab icons horizontally in the bottom navigation bar: Home, Emergency Contacts, Location, and Voice Command.
2. WHEN the user taps a navigation tab icon, THE Nariraksha SHALL navigate to the corresponding page immediately.
3. THE Nariraksha SHALL ensure each page fits entirely within the device screen without requiring vertical scrolling.
4. THE Nariraksha SHALL display the bottom navigation bar persistently across all 4 main pages.

---

### Requirement 16: Emergency Contacts Page

**User Story:** As a user, I want to view and manage my emergency contacts from a dedicated page, so that I can keep my safety network up to date.

#### Acceptance Criteria

1. THE Contact_Manager SHALL display a list of up to 5 saved Trusted_Contacts on the Emergency Contacts page, showing each contact's name and phone number.
2. THE Contact_Manager SHALL provide controls to add, change, and remove Trusted_Contacts from the Emergency Contacts page.
3. WHEN the user attempts to edit or remove a Trusted_Contact, THE Auth_Service SHALL require biometric authentication (fingerprint or face ID) or a password before allowing the change.
4. IF biometric authentication fails and no fallback password is provided, THEN THE Auth_Service SHALL deny the edit operation and display an error message.
5. WHEN the user successfully authenticates, THE Contact_Manager SHALL allow the requested add, change, or remove operation to proceed.

---

### Requirement 17: Location Page

**User Story:** As a user, I want to see my live location on a map with safe and dangerous routes highlighted, so that I can navigate safely and be warned of crime zones.

#### Acceptance Criteria

1. THE Location_Service SHALL display the user's Live_Location on an interactive map on the Location page, updated in real time.
2. THE AI_Subsystem SHALL display Safe_Routes on the map for the user's current position.
3. WHEN a route passes through or near a Danger_Zone, THE AI_Subsystem SHALL highlight that route in red on the map and display a "This is a crime zone" warning label on the route.
4. WHILE the user's Live_Location is within a Danger_Zone, THE Nariraksha SHALL trigger an audible alarm that rings for 5 seconds, repeating every 5 minutes for as long as the user remains in the Danger_Zone.
5. THE AI_Subsystem SHALL use visually distinct markers (red colour and warning icons) to differentiate Danger_Zone routes from Safe_Routes on the map.

---

### Requirement 18: Voice Command Page

**User Story:** As a user, I want to view and customise my voice command for SOS activation, so that I can use a phrase that is natural and memorable to me.

#### Acceptance Criteria

1. THE Nariraksha SHALL display the currently configured voice command phrase on the Voice Command page, with the default phrase being "activate the sos".
2. THE Nariraksha SHALL provide an input field on the Voice Command page that allows the user to edit and save a custom voice command phrase.
3. THE Nariraksha SHALL provide a toggle control on the Voice Command page to enable or disable voice command SOS activation.
4. WHEN the toggle is disabled, THE SOS_Manager SHALL stop listening for the voice command phrase.
5. WHEN the toggle is enabled, THE SOS_Manager SHALL resume listening for the configured voice command phrase.
6. THE Nariraksha SHALL ensure the Voice Command page fits entirely within the device screen without requiring vertical scrolling.

---

### Requirement 19: Biometric and PIN Authentication

**User Story:** As a user, I want the app to require biometric or PIN authentication to open and to edit sensitive settings, so that unauthorised persons cannot access or tamper with my safety configuration.

#### Acceptance Criteria

1. WHEN the user opens Nariraksha, THE Auth_Service SHALL require biometric authentication (fingerprint or face ID) or a password or PIN before displaying any app content.
2. IF biometric authentication is unavailable on the device, THEN THE Auth_Service SHALL fall back to password or PIN authentication.
3. WHEN the user attempts to edit Trusted_Contacts, THE Auth_Service SHALL require biometric authentication or password or PIN verification before allowing changes.
4. IF authentication fails 3 consecutive times, THEN THE Auth_Service SHALL lock the authentication screen for 30 seconds before allowing further attempts.

---

### Requirement 20: Visual Design and Cross-Platform Compatibility

**User Story:** As a user, I want the app to look polished, feel safe, and work on my device regardless of whether it is Android or iOS, so that I have a consistent and trustworthy experience.

#### Acceptance Criteria

1. THE Nariraksha SHALL use red as the primary colour for SOS controls and danger indicators, with complementary accent colours appropriate to a women's safety theme.
2. THE Nariraksha SHALL use legible fonts and include women-safety themed animations on the splash screen and loading states throughout the app.
3. THE Nariraksha SHALL be fully functional on both Android and iOS platforms.
4. THE Nariraksha SHALL render all screens responsively to fit the display dimensions of the device without horizontal or vertical overflow.
5. THE Nariraksha SHALL ensure each of the 4 main pages fits within the device screen without requiring vertical scrolling.

---

### Requirement 21: App Taglines and Messaging

**User Story:** As a user, I want consistent, empowering language throughout the app, so that every screen reinforces the safety and support theme of Nariraksha.

#### Acceptance Criteria

1. THE Nariraksha SHALL display the tagline "Your safety is our first priority" on the splash screen and use it as the app icon accessibility description.
2. WHEN the onboarding welcome screen is displayed, THE Nariraksha SHALL show the tagline "Because every step matters" as the screen subtitle.
3. WHILE the app is in a loading or waiting state, THE Nariraksha SHALL display the message "Setting up your safety shield..." as the loading indicator label.
4. THE Nariraksha SHALL display the subtitle "Your guardian, always with you" beneath the app name on the home screen.
5. WHEN the SOS confirmation dialog is displayed, THE SOS_Manager SHALL include the message "Help is on the way. Stay calm." within the dialog body.
6. WHEN SOS mode is deactivated and the post-SOS screen is shown, THE SOS_Manager SHALL display the message "You are safe now. We're always here." as the primary status message.
7. WHEN the Emergency Contacts page has no saved Trusted_Contacts, THE Contact_Manager SHALL display the prompt "Add trusted contacts — your safety network starts here" in place of the empty contacts list.
8. THE Nariraksha SHALL display the header "Walk fearless, we've got your back" at the top of the Location page.
9. THE Nariraksha SHALL display the header "Speak up. We're listening." at the top of the Voice Command page.
10. WHEN a Danger_Zone warning banner is shown, THE AI_Subsystem SHALL display the text "You are in a high-risk area. Stay alert." as the banner message.
11. THE Nariraksha SHALL apply all taglines and messages defined in this requirement consistently across all corresponding UI surfaces without variation in wording.
