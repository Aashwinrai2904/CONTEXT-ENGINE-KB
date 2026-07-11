# Context Engine — Human–Device Interaction Capability Atlas

**Source:** Workbook 1, converted from `context_engine_device_capability_matrix.xlsx`

**Version represented by the workbook:** July 2026

## Instructions for Claude / Fable / Mythos

1. Treat this Markdown file as the authoritative text representation of Workbook 1.
2. Read every section, parameter, platform entry, limitation, source, and supplementary sheet.
3. Do not interpret `YES` as unrestricted or system-wide access.
4. Distinguish raw measurements, derived values, and probabilistic behavioural inferences.
5. For startup ideation, begin with a real problem and identify the minimum signal combination that creates a superior solution.
6. Cite the exact parameter names used for each proposed product.
7. Before conclusions, confirm the row counts shown in the completion check.

---

# Sheet 1 — Capability Matrix

**Total data rows:** 69

The original sheet was a very wide comparison table. The same information is reorganized below by category and parameter for reliable AI reading.

## Category: Touch & pointer

**Parameters in this category:** 13

### Touch X/Y coordinates

**Context-engine relevance:** Fine-grained interaction, target selection, ergonomic modelling

**Platform availability and limitations:**

- **Android smartphone & tablet:** Own app: YES (MotionEvent); system-wide: limited accessibility/device-owner/root
- **Apple iPhone & iPad:** Own app: YES (UITouch); system-wide: NO for ordinary apps
- **Laptop — Windows:** YES for own window; global hooks/raw input possible with desktop permissions
- **Laptop — macOS:** YES for own app; global event taps require Accessibility/Input Monitoring consent
- **Laptop — ChromeOS:** Web/Android app-local YES; system-wide highly restricted
- **Laptop — Linux:** YES; global input via evdev/libinput with session/device permissions
- **Desktop — Windows:** YES for own window; global hooks/raw input possible

**Primary source/reference:** https://developer.android.com/reference/android/view/MotionEvent

### Touch timestamp

**Context-engine relevance:** Cadence, hesitation, response latency

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES, per MotionEvent
- **Apple iPhone & iPad:** YES, per UITouch/event
- **Laptop — Windows:** YES, event timestamps / high-resolution timers
- **Laptop — macOS:** YES, NSEvent timestamps
- **Laptop — ChromeOS:** YES app-local
- **Laptop — Linux:** YES through input event timestamps
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.apple.com/documentation/uikit/uitouch

### Touch duration / hold time

**Context-engine relevance:** Long-press behaviour, hesitation, motor patterns

**Platform availability and limitations:**

- **Android smartphone & tablet:** DERIVED from down/up timestamps
- **Apple iPhone & iPad:** DERIVED from touch began/ended timestamps
- **Laptop — Windows:** DERIVED from pointer down/up
- **Laptop — macOS:** DERIVED from mouse/touch event timing
- **Laptop — ChromeOS:** DERIVED app-local
- **Laptop — Linux:** DERIVED from event stream
- **Desktop — Windows:** DERIVED

**Primary source/reference:** https://developer.android.com/develop/ui/views/touch-and-input/gestures

### Swipe trajectory

**Context-engine relevance:** Gesture classification, intent, dexterity

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES in own app; sequence of MotionEvent coordinates
- **Apple iPhone & iPad:** YES in own app; coalesced/predicted touches where supported
- **Laptop — Windows:** YES via pointer/mouse event stream
- **Laptop — macOS:** YES via NSEvent stream
- **Laptop — ChromeOS:** YES app-local
- **Laptop — Linux:** YES via libinput/evdev
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.apple.com/documentation/uikit/uitouch

### Swipe speed / velocity

**Context-engine relevance:** Scrolling style, urgency, behavioural biometrics

**Platform availability and limitations:**

- **Android smartphone & tablet:** DERIVED; VelocityTracker available
- **Apple iPhone & iPad:** DERIVED from touch samples
- **Laptop — Windows:** DERIVED from event samples
- **Laptop — macOS:** DERIVED
- **Laptop — ChromeOS:** DERIVED app-local
- **Laptop — Linux:** DERIVED
- **Desktop — Windows:** DERIVED

**Primary source/reference:** https://developer.android.com/reference/android/view/VelocityTracker

### Swipe acceleration / curvature

**Context-engine relevance:** Motor signature, gesture prediction

**Platform availability and limitations:**

- **Android smartphone & tablet:** DERIVED from sampled path
- **Apple iPhone & iPad:** DERIVED from sampled path
- **Laptop — Windows:** DERIVED
- **Laptop — macOS:** DERIVED
- **Laptop — ChromeOS:** DERIVED app-local
- **Laptop — Linux:** DERIVED
- **Desktop — Windows:** DERIVED

**Primary source/reference:** https://developer.android.com/reference/android/view/MotionEvent

### Touch contact area / radius

**Context-engine relevance:** Thumb/finger probability, palm rejection, ergonomics

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES where hardware reports size/touch-major/minor; device-dependent
- **Apple iPhone & iPad:** Estimated major radius available; hardware-dependent
- **Laptop — Windows:** Touch hardware-dependent; pointer APIs may expose contact rectangle
- **Laptop — macOS:** Touch hardware-dependent
- **Laptop — ChromeOS:** Android subsystem/web support varies by hardware
- **Laptop — Linux:** Hardware/driver-dependent through multitouch ABS axes
- **Desktop — Windows:** Touch hardware-dependent

**Primary source/reference:** https://developer.android.com/reference/android/view/MotionEvent

### Touch pressure

**Context-engine relevance:** Intent strength, stylus use, motor analysis

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES if hardware/driver reports it; often normalized/estimated
- **Apple iPhone & iPad:** Finger force generally not broadly exposed on current iPhones; Pencil pressure supported
- **Laptop — Windows:** Pen/touch pressure when hardware supports it
- **Laptop — macOS:** Trackpad force and stylus pressure on supported hardware
- **Laptop — ChromeOS:** Stylus/touch support depends on device and app runtime
- **Laptop — Linux:** YES if hardware exposes pressure via input subsystem
- **Desktop — Windows:** Pen/touch pressure when supported

**Primary source/reference:** https://developer.android.com/reference/android/view/MotionEvent

### Multi-touch count and pointer IDs

**Context-engine relevance:** Two-hand use, pinch/rotate, gaming patterns

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES
- **Apple iPhone & iPad:** YES
- **Laptop — Windows:** YES on touch-capable devices
- **Laptop — macOS:** YES on touch/trackpad-capable devices
- **Laptop — ChromeOS:** YES where runtime/hardware supports
- **Laptop — Linux:** YES through multitouch events
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.android.com/reference/android/view/MotionEvent

### Tap / double tap / long press

**Context-engine relevance:** Interaction vocabulary and habitual control style

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES; raw events or gesture detectors
- **Apple iPhone & iPad:** YES; gesture recognizers
- **Laptop — Windows:** YES
- **Laptop — macOS:** YES
- **Laptop — ChromeOS:** YES app-local
- **Laptop — Linux:** YES
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.android.com/develop/ui/views/touch-and-input/gestures

### Pinch / rotate / drag gestures

**Context-engine relevance:** Content manipulation and navigation intent

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES in own app
- **Apple iPhone & iPad:** YES in own app
- **Laptop — Windows:** YES on capable hardware
- **Laptop — macOS:** YES, including trackpad gestures in app
- **Laptop — ChromeOS:** YES app-local where supported
- **Laptop — Linux:** YES where compositor/toolkit exposes them
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.apple.com/documentation/uikit/uigesturerecognizer

### Finger/tool type

**Context-engine relevance:** Input-mode adaptation

**Platform availability and limitations:**

- **Android smartphone & tablet:** Can distinguish finger, stylus, mouse, eraser; not reliably thumb vs index
- **Apple iPhone & iPad:** Can distinguish direct touch, Pencil, indirect pointer; not thumb identity
- **Laptop — Windows:** Mouse, touch, pen identifiable
- **Laptop — macOS:** Mouse, trackpad, touch, Pencil-like stylus depending hardware
- **Laptop — ChromeOS:** Mouse/touch/stylus depends runtime
- **Laptop — Linux:** Device/tool types available via input stack
- **Desktop — Windows:** Mouse, touch, pen identifiable

**Primary source/reference:** https://developer.android.com/reference/android/view/MotionEvent#getToolType(int)

### Palm contact

**Context-engine relevance:** Grip and accidental-touch inference

**Platform availability and limitations:**

- **Android smartphone & tablet:** May be classified/cancelled by OS/hardware; limited app visibility
- **Apple iPhone & iPad:** Mostly handled internally; apps may receive cancelled/estimated touches
- **Laptop — Windows:** Hardware/driver-dependent
- **Laptop — macOS:** Trackpad palm rejection mostly internal
- **Laptop — ChromeOS:** Mostly internal
- **Laptop — Linux:** Driver/libinput may classify palm/tool events
- **Desktop — Windows:** Hardware/driver-dependent

**Primary source/reference:** https://wayland.freedesktop.org/libinput/doc/latest/palm-detection.html

**End of category: Touch & pointer — 13 parameters**

---

## Category: Keyboard & mouse

**Parameters in this category:** 5

### Keyboard key-down / key-up timing

**Context-engine relevance:** Typing cadence and behavioural biometrics

**Platform availability and limitations:**

- **Android smartphone & tablet:** Own app or custom keyboard: YES; global keylogging prohibited/restricted
- **Apple iPhone & iPad:** Own app/custom keyboard: limited; secure fields excluded; global access prohibited
- **Laptop — Windows:** YES with keyboard hooks/raw input subject to security and consent
- **Laptop — macOS:** YES with event taps after Input Monitoring/Accessibility permission
- **Laptop — ChromeOS:** App-local YES; system-wide restricted
- **Laptop — Linux:** YES through desktop input stack with permissions
- **Desktop — Windows:** YES

**Primary source/reference:** https://learn.microsoft.com/en-us/windows/win32/inputdev/raw-input

### Typing cadence

**Context-engine relevance:** Identity, fatigue, urgency, cognitive load hypotheses

**Platform availability and limitations:**

- **Android smartphone & tablet:** DERIVED in own app/custom keyboard
- **Apple iPhone & iPad:** DERIVED in own app/custom keyboard
- **Laptop — Windows:** DERIVED system-wide with authorized monitoring tools
- **Laptop — macOS:** DERIVED with user-authorized monitoring
- **Laptop — ChromeOS:** DERIVED app-local
- **Laptop — Linux:** DERIVED with permissions
- **Desktop — Windows:** DERIVED

**Primary source/reference:** https://developer.android.com/reference/android/inputmethodservice/InputMethodService

### Corrections / backspaces / edit pattern

**Context-engine relevance:** Difficulty, hesitation, language-model personalization

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES in own text fields; custom IME can observe its own input context subject to restrictions
- **Apple iPhone & iPad:** YES in own app; third-party keyboard has restricted/full-access modes but secure fields excluded
- **Laptop — Windows:** YES through own app or authorized automation/hooks
- **Laptop — macOS:** YES through own app or authorized accessibility/event monitoring
- **Laptop — ChromeOS:** App-local; browser extension scope possible
- **Laptop — Linux:** YES with app/toolkit or privileged monitoring
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.apple.com/documentation/uikit/keyboards_and_input

### Mouse cursor trajectory

**Context-engine relevance:** Attention, navigation strategy, motor signature

**Platform availability and limitations:**

- **Android smartphone & tablet:** External mouse in own app; global limited
- **Apple iPhone & iPad:** Pointer in own app; global unavailable to ordinary iOS apps
- **Laptop — Windows:** YES, global with hooks/raw input
- **Laptop — macOS:** YES with event taps/Accessibility consent
- **Laptop — ChromeOS:** YES app-local; extensions limited
- **Laptop — Linux:** YES through X11/Wayland-specific mechanisms and input permissions
- **Desktop — Windows:** YES

**Primary source/reference:** https://learn.microsoft.com/en-us/windows/win32/inputdev/about-raw-input

### Mouse clicks / wheel / dwell

**Context-engine relevance:** Selection intent and reading/scrolling behaviour

**Platform availability and limitations:**

- **Android smartphone & tablet:** Own app: YES
- **Apple iPhone & iPad:** Own app pointer events: YES
- **Laptop — Windows:** YES
- **Laptop — macOS:** YES with permissions
- **Laptop — ChromeOS:** App-local YES
- **Laptop — Linux:** YES
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events

**End of category: Keyboard & mouse — 5 parameters**

---

## Category: Voice & audio

**Parameters in this category:** 4

### Microphone audio

**Context-engine relevance:** Speech, environment and interaction-mode context

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES with runtime permission and foreground/background restrictions
- **Apple iPhone & iPad:** YES with explicit permission and background-mode restrictions
- **Laptop — Windows:** YES with microphone permission
- **Laptop — macOS:** YES with microphone permission
- **Laptop — ChromeOS:** YES for web/Android/Linux apps with permission
- **Laptop — Linux:** YES with device permissions
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.android.com/media/platform/mediarecorder

### Speech transcription

**Context-engine relevance:** Intent, semantic context and commands

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES through on-device/cloud speech APIs or custom model; consent required
- **Apple iPhone & iPad:** YES through Speech framework/on-device support where available
- **Laptop — Windows:** YES through Windows/cloud/local speech tools
- **Laptop — macOS:** YES through Apple/custom speech frameworks
- **Laptop — ChromeOS:** YES through web/Android/Linux tools
- **Laptop — Linux:** YES through open-source/local models
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.apple.com/documentation/speech

### Voice activity / speaking duration

**Context-engine relevance:** Conversation state, hands-busy detection

**Platform availability and limitations:**

- **Android smartphone & tablet:** DERIVED from microphone stream
- **Apple iPhone & iPad:** DERIVED
- **Laptop — Windows:** DERIVED
- **Laptop — macOS:** DERIVED
- **Laptop — ChromeOS:** DERIVED
- **Laptop — Linux:** DERIVED
- **Desktop — Windows:** DERIVED

**Primary source/reference:** https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API

### Audio level / acoustic features

**Context-engine relevance:** Noise context, meeting/vehicle/environment inference

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES while recording; raw sensor privacy restrictions apply
- **Apple iPhone & iPad:** YES while authorized recording
- **Laptop — Windows:** YES
- **Laptop — macOS:** YES
- **Laptop — ChromeOS:** YES with permission
- **Laptop — Linux:** YES
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.android.com/reference/android/media/AudioRecord

**End of category: Voice & audio — 4 parameters**

---

## Category: Motion & environment

**Parameters in this category:** 8

### Accelerometer

**Context-engine relevance:** Walking, handling, vibration, activity inference

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES with sensor API; background limits vary
- **Apple iPhone & iPad:** YES through Core Motion; authorization/platform restrictions vary
- **Laptop — Windows:** Only on equipped devices; Windows sensor APIs
- **Laptop — macOS:** Available on equipped Macs; public access varies by model/API
- **Laptop — ChromeOS:** Available on equipped Chromebooks through web/Android/Linux support
- **Laptop — Linux:** Available if hardware exposes IIO/HID sensor
- **Desktop — Windows:** Usually absent; available if hardware attached

**Primary source/reference:** https://developer.android.com/develop/sensors-and-location/sensors/sensors_overview

### Gyroscope

**Context-engine relevance:** Rotation, grip changes and device motion

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES on equipped devices
- **Apple iPhone & iPad:** YES through Core Motion
- **Laptop — Windows:** Only on equipped laptops/tablets
- **Laptop — macOS:** Hardware/API-dependent
- **Laptop — ChromeOS:** Hardware/runtime-dependent
- **Laptop — Linux:** Hardware-driver-dependent
- **Desktop — Windows:** Usually absent unless attached

**Primary source/reference:** https://developer.apple.com/documentation/coremotion

### Magnetometer / compass

**Context-engine relevance:** Heading and environmental context

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES on equipped devices
- **Apple iPhone & iPad:** YES through Core Location/Core Motion
- **Laptop — Windows:** Hardware-dependent
- **Laptop — macOS:** Hardware-dependent
- **Laptop — ChromeOS:** Hardware-dependent
- **Laptop — Linux:** Hardware-dependent
- **Desktop — Windows:** Usually external only

**Primary source/reference:** https://developer.android.com/develop/sensors-and-location/sensors/sensors_position

### Device orientation

**Context-engine relevance:** Posture and interaction-mode adaptation

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES from rotation vector/display orientation
- **Apple iPhone & iPad:** YES through motion/orientation APIs
- **Laptop — Windows:** YES if sensors exist; display orientation always available
- **Laptop — macOS:** Display orientation available; physical orientation hardware-dependent
- **Laptop — ChromeOS:** Display orientation available; physical sensors device-dependent
- **Laptop — Linux:** YES if sensors exist
- **Desktop — Windows:** Display orientation available

**Primary source/reference:** https://developer.mozilla.org/en-US/docs/Web/API/Device_orientation_events

### Step count / activity recognition

**Context-engine relevance:** Mobility and routine context

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES with sensors/Health Connect/activity-recognition permission
- **Apple iPhone & iPad:** YES through Core Motion/HealthKit where authorized
- **Laptop — Windows:** Rare; possible with equipped device or paired wearable
- **Laptop — macOS:** Usually via paired iPhone/Watch, not Mac alone
- **Laptop — ChromeOS:** Android apps may access supported sensors; web limited
- **Laptop — Linux:** Possible through sensor/wearable integrations
- **Desktop — Windows:** Usually via external wearable

**Primary source/reference:** https://developer.android.com/develop/sensors-and-location/location/transitions

### Proximity sensor

**Context-engine relevance:** Phone-to-ear and pocket context

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES on equipped phones
- **Apple iPhone & iPad:** Used by system; third-party access is limited compared with Android
- **Laptop — Windows:** Rare
- **Laptop — macOS:** Hardware-dependent and generally limited
- **Laptop — ChromeOS:** Hardware-dependent
- **Laptop — Linux:** Possible if exposed by driver
- **Desktop — Windows:** Usually absent

**Primary source/reference:** https://developer.android.com/develop/sensors-and-location/sensors/sensors_environment

### Ambient light

**Context-engine relevance:** Indoor/outdoor and display-environment inference

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES on equipped devices
- **Apple iPhone & iPad:** System uses it; direct third-party access is limited on iOS
- **Laptop — Windows:** YES on equipped devices through sensor APIs
- **Laptop — macOS:** System-controlled; public access limited/model-dependent
- **Laptop — ChromeOS:** Available on supported devices/runtimes
- **Laptop — Linux:** Available through IIO/HID if exposed
- **Desktop — Windows:** External sensor usually required

**Primary source/reference:** https://learn.microsoft.com/en-us/uwp/api/windows.devices.sensors.lightsensor

### Barometer / altitude

**Context-engine relevance:** Floor changes and elevation context

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES on equipped devices
- **Apple iPhone & iPad:** YES through Core Motion altimeter on supported devices
- **Laptop — Windows:** Rare
- **Laptop — macOS:** Rare/model-dependent
- **Laptop — ChromeOS:** Rare
- **Laptop — Linux:** If hardware available
- **Desktop — Windows:** Usually external

**Primary source/reference:** https://developer.apple.com/documentation/coremotion/cmaltimeter

**End of category: Motion & environment — 8 parameters**

---

## Category: Visual context

**Parameters in this category:** 1

### Camera frames

**Context-engine relevance:** Pose, gaze, scene and object inference with explicit consent

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES with camera permission
- **Apple iPhone & iPad:** YES with camera permission
- **Laptop — Windows:** YES with camera permission
- **Laptop — macOS:** YES with camera permission
- **Laptop — ChromeOS:** YES with web/Android/Linux permission
- **Laptop — Linux:** YES
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.android.com/media/camera/camera2

**End of category: Visual context — 1 parameters**

---

## Category: Location & connectivity

**Parameters in this category:** 5

### GPS / precise location

**Context-engine relevance:** Place, route, commute and routine context

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES with location permission; background access separately controlled
- **Apple iPhone & iPad:** YES with When In Use/Always authorization; precision controls
- **Laptop — Windows:** YES if GNSS/location source exists or network-derived
- **Laptop — macOS:** YES through location services with permission
- **Laptop — ChromeOS:** YES through browser/Android location permission
- **Laptop — Linux:** YES through GeoClue/GNSS/network with permission
- **Desktop — Windows:** Usually network-derived or external GNSS

**Primary source/reference:** https://developer.android.com/develop/sensors-and-location/location/permissions

### Geofencing

**Context-engine relevance:** Arrival/departure and place-triggered actions

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES
- **Apple iPhone & iPad:** YES through region monitoring with limits
- **Laptop — Windows:** Possible via location services/custom logic
- **Laptop — macOS:** Possible via Core Location/custom logic
- **Laptop — ChromeOS:** Android/web capabilities vary
- **Laptop — Linux:** Possible through location stack/custom daemon
- **Desktop — Windows:** Possible

**Primary source/reference:** https://developer.apple.com/documentation/corelocation/monitoring_the_user_s_proximity_to_geographic_regions

### Wi-Fi network identity

**Context-engine relevance:** Place recognition and environment fingerprinting

**Platform availability and limitations:**

- **Android smartphone & tablet:** Restricted; permissions/location and OS version rules apply
- **Apple iPhone & iPad:** Strongly restricted; current-network info requires entitlements/conditions
- **Laptop — Windows:** YES for connected network; scanning subject to permissions
- **Laptop — macOS:** Connected network info possible with permissions; scanning restricted
- **Laptop — ChromeOS:** Limited in web; Android/Linux environments vary
- **Laptop — Linux:** YES with NetworkManager/root/session policy
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.android.com/develop/connectivity/wifi/wifi-permissions

### Nearby Bluetooth devices

**Context-engine relevance:** Presence, car/headset/wearable and social proximity

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES with Nearby Devices/Bluetooth permissions
- **Apple iPhone & iPad:** YES through Core Bluetooth; background and privacy rules apply
- **Laptop — Windows:** YES with Bluetooth permission/capabilities
- **Laptop — macOS:** YES through Core Bluetooth
- **Laptop — ChromeOS:** Android/Linux support; web Bluetooth limited to user-selected devices
- **Laptop — Linux:** YES through BlueZ with permissions
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.apple.com/documentation/corebluetooth

### Connected headphones / car / accessories

**Context-engine relevance:** Driving, exercise, media and hands-free context

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES through audio/Bluetooth APIs subject to permission
- **Apple iPhone & iPad:** Route/accessory state available to own app; detailed global accessory data limited
- **Laptop — Windows:** YES
- **Laptop — macOS:** YES
- **Laptop — ChromeOS:** YES within runtime constraints
- **Laptop — Linux:** YES
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.android.com/reference/android/media/AudioManager

**End of category: Location & connectivity — 5 parameters**

---

## Category: Device state

**Parameters in this category:** 8

### Battery percentage

**Context-engine relevance:** Energy-aware behaviour and routine modelling

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES
- **Apple iPhone & iPad:** YES
- **Laptop — Windows:** YES
- **Laptop — macOS:** YES
- **Laptop — ChromeOS:** YES
- **Laptop — Linux:** YES
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.android.com/training/monitoring-device-state/battery-monitoring

### Charging state / power source

**Context-engine relevance:** Bedside/desk/car context and scheduling

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES
- **Apple iPhone & iPad:** YES
- **Laptop — Windows:** YES
- **Laptop — macOS:** YES
- **Laptop — ChromeOS:** YES
- **Laptop — Linux:** YES
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.apple.com/documentation/uikit/uidevice/batterystate

### Battery temperature / detailed health

**Context-engine relevance:** Thermal/load context and hardware health

**Platform availability and limitations:**

- **Android smartphone & tablet:** Battery temperature often available; health detail varies/OEM or privileged
- **Apple iPhone & iPad:** Not generally exposed to ordinary iOS apps
- **Laptop — Windows:** Battery telemetry available via system APIs/tools; detail hardware-dependent
- **Laptop — macOS:** Battery condition/cycle info available through system tools; app access varies
- **Laptop — ChromeOS:** Limited through system/Android/Linux environment
- **Laptop — Linux:** Often available via power_supply/sysfs
- **Desktop — Windows:** UPS/battery only if present

**Primary source/reference:** https://www.kernel.org/doc/html/latest/power/power_supply_class.html

### Screen on/off / lock state

**Context-engine relevance:** Attention, sleep and availability context

**Platform availability and limitations:**

- **Android smartphone & tablet:** Broadly inferable with lifecycle/system broadcasts; some events restricted
- **Apple iPhone & iPad:** Own app lifecycle YES; global lock history not exposed to ordinary apps
- **Laptop — Windows:** YES through session/power APIs
- **Laptop — macOS:** YES with workspace/session APIs and permissions
- **Laptop — ChromeOS:** Limited for apps; system/enterprise can know
- **Laptop — Linux:** YES through desktop/session services
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.android.com/guide/components/activities/activity-lifecycle

### Screen brightness

**Context-engine relevance:** Environment and user preference

**Platform availability and limitations:**

- **Android smartphone & tablet:** Current value accessible with restrictions; app can control its own window
- **Apple iPhone & iPad:** App can control/read its screen brightness context; system history unavailable
- **Laptop — Windows:** YES
- **Laptop — macOS:** YES
- **Laptop — ChromeOS:** Device/runtime-dependent
- **Laptop — Linux:** YES through backlight interfaces/desktop APIs
- **Desktop — Windows:** YES for connected displays where supported

**Primary source/reference:** https://developer.apple.com/documentation/uikit/uiscreen/brightness

### Screen orientation / resolution / refresh rate

**Context-engine relevance:** Layout mode, media/gaming context

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES
- **Apple iPhone & iPad:** YES
- **Laptop — Windows:** YES
- **Laptop — macOS:** YES
- **Laptop — ChromeOS:** YES
- **Laptop — Linux:** YES
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.android.com/reference/android/view/Display

### Thermal state

**Context-engine relevance:** Performance and context-aware workload control

**Platform availability and limitations:**

- **Android smartphone & tablet:** Thermal APIs available; detail varies
- **Apple iPhone & iPad:** YES through ProcessInfo thermal state
- **Laptop — Windows:** Available through system performance/thermal interfaces; device-dependent
- **Laptop — macOS:** YES through ProcessInfo/system telemetry
- **Laptop — ChromeOS:** Limited/system-level
- **Laptop — Linux:** Often available through hwmon/thermal sysfs
- **Desktop — Windows:** Available if sensors/firmware expose it

**Primary source/reference:** https://developer.apple.com/documentation/foundation/processinfo/thermalstate

### CPU / memory / network utilization

**Context-engine relevance:** Workload, distraction and device-state modelling

**Platform availability and limitations:**

- **Android smartphone & tablet:** Own app metrics YES; system-wide detail increasingly restricted without special access
- **Apple iPhone & iPad:** Own app metrics YES; system-wide restricted
- **Laptop — Windows:** YES, extensive system counters
- **Laptop — macOS:** YES with system APIs/permissions
- **Laptop — ChromeOS:** Limited for sandboxed apps; Linux/enterprise broader
- **Laptop — Linux:** YES, extensive /proc and system APIs subject to permissions
- **Desktop — Windows:** YES

**Primary source/reference:** https://learn.microsoft.com/en-us/windows/win32/perfctrs/performance-counters-portal

**End of category: Device state — 8 parameters**

---

## Category: App & OS activity

**Parameters in this category:** 11

### Foreground app identity

**Context-engine relevance:** Task state, routines and next-action prediction

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES via UsageStats with user-granted usage access; accessibility/device-owner can provide more
- **Apple iPhone & iPad:** NO for ordinary third-party apps; Screen Time APIs provide controlled/opaque selections, not unrestricted app surveillance
- **Laptop — Windows:** YES through foreground-window/process APIs
- **Laptop — macOS:** YES with Accessibility permission
- **Laptop — ChromeOS:** Limited for ordinary apps; enterprise/system components broader
- **Laptop — Linux:** YES in many desktop environments with compositor/window-manager permissions
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.android.com/reference/android/app/usage/UsageStatsManager

### App launch and session duration

**Context-engine relevance:** Habit modelling and workflow recognition

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES through UsageStats (user-granted access); own app exact
- **Apple iPhone & iPad:** Own app exact; cross-app data tightly controlled through Screen Time frameworks
- **Laptop — Windows:** YES through process/window/event monitoring
- **Laptop — macOS:** YES with authorized automation/Accessibility; system logs may add detail
- **Laptop — ChromeOS:** Own app exact; broader access limited/enterprise
- **Laptop — Linux:** YES through process/window/session monitoring
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.apple.com/documentation/deviceactivity

### App transition sequence

**Context-engine relevance:** Intent chains and workflow automation

**Platform availability and limitations:**

- **Android smartphone & tablet:** DERIVED from usage/accessibility events with permission
- **Apple iPhone & iPad:** Generally unavailable cross-app to ordinary apps
- **Laptop — Windows:** YES with event/process monitoring
- **Laptop — macOS:** YES with Accessibility consent
- **Laptop — ChromeOS:** Limited
- **Laptop — Linux:** YES with desktop/session monitoring
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.android.com/reference/android/accessibilityservice/AccessibilityService

### Notification metadata/content

**Context-engine relevance:** Urgency, communication context and interruption modelling

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES through NotificationListenerService with explicit user authorization; sensitive content may vary
- **Apple iPhone & iPad:** Own app notifications YES; other apps' notification content unavailable to ordinary apps
- **Laptop — Windows:** Own app notifications; system notification observation is more restricted than Android, automation may see UI with consent
- **Laptop — macOS:** Own app notifications; other notifications may be accessible only through authorized UI automation, not a general public feed
- **Laptop — ChromeOS:** Own app/web notifications; Android runtime may support notification access
- **Laptop — Linux:** Desktop notification services vary; session bus/daemon access may expose metadata
- **Desktop — Windows:** Own app; broader observation depends on UI automation/system access

**Primary source/reference:** https://developer.android.com/reference/android/service/notification/NotificationListenerService

### Notification opened / dismissed / actioned

**Context-engine relevance:** Importance and response-behaviour modelling

**Platform availability and limitations:**

- **Android smartphone & tablet:** Listener can receive posting/removal; own app tracks actions precisely
- **Apple iPhone & iPad:** Own app can track responses; other apps unavailable
- **Laptop — Windows:** Own app precise; global limited
- **Laptop — macOS:** Own app precise; global limited
- **Laptop — ChromeOS:** Own app precise
- **Laptop — Linux:** Desktop-daemon dependent
- **Desktop — Windows:** Own app precise; global limited

**Primary source/reference:** https://developer.android.com/develop/ui/views/notifications

### Accessibility UI tree / screen semantics

**Context-engine relevance:** Screen understanding and workflow assistance

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES through user-enabled AccessibilityService; policy-sensitive and not for covert collection
- **Apple iPhone & iPad:** iOS apps do not receive a global accessibility tree of other apps; system assistive tech is privileged
- **Laptop — Windows:** YES through Microsoft UI Automation with permissions/integrity limits
- **Laptop — macOS:** YES through Accessibility API after user approval
- **Laptop — ChromeOS:** Chrome extensions/web accessibility within scope; Android/Linux layers vary
- **Laptop — Linux:** YES through AT-SPI on supported desktops with session access
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.android.com/reference/android/view/accessibility/AccessibilityNodeInfo

### Window title / active window

**Context-engine relevance:** Task identification and productivity context

**Platform availability and limitations:**

- **Android smartphone & tablet:** Not generally applicable beyond app/activity usage
- **Apple iPhone & iPad:** Not available cross-app
- **Laptop — Windows:** YES
- **Laptop — macOS:** YES with Accessibility permission
- **Laptop — ChromeOS:** Limited; browser extensions can see permitted tabs, enterprise/system broader
- **Laptop — Linux:** YES on X11; Wayland access is compositor-specific/restricted
- **Desktop — Windows:** YES

**Primary source/reference:** https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getforegroundwindow

### Running processes

**Context-engine relevance:** Workload and application-state context

**Platform availability and limitations:**

- **Android smartphone & tablet:** Heavily restricted for ordinary apps; own process and limited visibility
- **Apple iPhone & iPad:** Own process only; cross-app process list unavailable
- **Laptop — Windows:** YES with normal/admin boundaries
- **Laptop — macOS:** YES with system APIs and permissions
- **Laptop — ChromeOS:** Limited in sandbox; Linux container has its own processes
- **Laptop — Linux:** YES through /proc subject to permissions
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.android.com/privacy-and-security/risks/risks-apps-accessing-sensitive-data

### Clipboard content / changes

**Context-engine relevance:** Cross-app workflow hints; very privacy-sensitive

**Platform availability and limitations:**

- **Android smartphone & tablet:** Own app can read under foreground/privacy restrictions; background access restricted
- **Apple iPhone & iPad:** Foreground user-initiated paste with privacy prompts/controls; continuous monitoring restricted
- **Laptop — Windows:** YES; clipboard listeners available
- **Laptop — macOS:** YES with pasteboard APIs, subject to privacy notices/consent expectations
- **Laptop — ChromeOS:** Web app only with permission/user gesture; Android/Linux layers vary
- **Laptop — Linux:** YES through desktop clipboard services
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.mozilla.org/en-US/docs/Web/API/Clipboard_API

### Browser URL / tab activity

**Context-engine relevance:** Research, shopping and task-context inference

**Platform availability and limitations:**

- **Android smartphone & tablet:** Own browser/WebView; accessibility/VPN methods are constrained and policy-sensitive
- **Apple iPhone & iPad:** Own browser/WebView; Safari extensions only within granted scope
- **Laptop — Windows:** Browser extension or enterprise monitoring can access granted tab/navigation data
- **Laptop — macOS:** Safari/Chrome extensions within granted scope
- **Laptop — ChromeOS:** Chrome extensions can access granted tabs/history; enterprise policies broader
- **Laptop — Linux:** Browser extensions/profile databases with user permission
- **Desktop — Windows:** Browser extensions or enterprise tools

**Primary source/reference:** https://developer.chrome.com/docs/extensions/reference/api/tabs

### Media playback state

**Context-engine relevance:** Entertainment, focus and activity context

**Platform availability and limitations:**

- **Android smartphone & tablet:** Own app YES; active media session information available in controlled ways
- **Apple iPhone & iPad:** Own app and Now Playing integration; global details limited
- **Laptop — Windows:** YES through media session/system APIs
- **Laptop — macOS:** YES through media APIs/automation with permissions
- **Laptop — ChromeOS:** Web/Android media sessions; system view limited
- **Laptop — Linux:** YES through MPRIS/media services
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.android.com/media/implement/surfaces/mobile

**End of category: App & OS activity — 11 parameters**

---

## Category: Files & content

**Parameters in this category:** 1

### Files opened / modified

**Context-engine relevance:** Project/workflow and document context

**Platform availability and limitations:**

- **Android smartphone & tablet:** Own app storage; broad filesystem access restricted/scoped
- **Apple iPhone & iPad:** Own app sandbox and user-selected documents only
- **Laptop — Windows:** YES subject to filesystem permissions/auditing
- **Laptop — macOS:** YES subject to sandbox/TCC and filesystem permissions
- **Laptop — ChromeOS:** User-selected files; Android/Linux environments vary
- **Laptop — Linux:** YES subject to Unix permissions/audit configuration
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.android.com/training/data-storage

**End of category: Files & content — 1 parameters**

---

## Category: Personal data

**Parameters in this category:** 4

### Calendar events

**Context-engine relevance:** Schedule, intent and anticipatory assistance

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES with calendar permission; user consent
- **Apple iPhone & iPad:** YES with EventKit authorization
- **Laptop — Windows:** YES through local/cloud calendar APIs with account permission
- **Laptop — macOS:** YES through EventKit/account APIs with permission
- **Laptop — ChromeOS:** Web/Android/Linux integrations with consent
- **Laptop — Linux:** YES through calendar providers/files/cloud APIs
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.apple.com/documentation/eventkit

### Contacts

**Context-engine relevance:** Relationship and communication context

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES with contacts permission
- **Apple iPhone & iPad:** YES with Contacts authorization
- **Laptop — Windows:** YES with user/account permission
- **Laptop — macOS:** YES with authorization
- **Laptop — ChromeOS:** YES through web/Android/Linux apps with permission
- **Laptop — Linux:** YES through user stores/cloud providers
- **Desktop — Windows:** YES

**Primary source/reference:** https://developer.android.com/identity/providers/contacts-provider

### Health / fitness data

**Context-engine relevance:** Wellbeing, activity and routine context

**Platform availability and limitations:**

- **Android smartphone & tablet:** YES through Health Connect/OEM APIs with granular permission
- **Apple iPhone & iPad:** YES through HealthKit with granular authorization
- **Laptop — Windows:** Usually via paired device/cloud provider APIs
- **Laptop — macOS:** Usually via paired Apple devices/services, not unrestricted local access
- **Laptop — ChromeOS:** Android apps may use Health Connect; web limited
- **Laptop — Linux:** Wearable/cloud integrations
- **Desktop — Windows:** Wearable/cloud integrations

**Primary source/reference:** https://developer.apple.com/documentation/healthkit

### Call / SMS metadata

**Context-engine relevance:** Communication and urgency context; highly sensitive

**Platform availability and limitations:**

- **Android smartphone & tablet:** Android permits limited/default-role or tightly controlled access; Play policy restricts call/SMS permissions
- **Apple iPhone & iPad:** Ordinary apps cannot access general call/SMS databases
- **Laptop — Windows:** Only on linked/telephony-capable systems with restricted APIs
- **Laptop — macOS:** Not generally available
- **Laptop — ChromeOS:** Android environment may support limited access; ChromeOS itself restricted
- **Laptop — Linux:** Possible via modem/telephony integrations and user permissions
- **Desktop — Windows:** Possible via linked devices/services, restricted

**Primary source/reference:** https://support.google.com/googleplay/android-developer/answer/10208820

**End of category: Personal data — 4 parameters**

---

## Category: Behavioural inference

**Parameters in this category:** 9

### One-handed vs two-handed use

**Context-engine relevance:** UI adaptation, accessibility, context prediction

**Platform availability and limitations:**

- **Android smartphone & tablet:** INFERRED from touch zones, multi-touch, motion and typing pattern
- **Apple iPhone & iPad:** INFERRED only within own app plus permitted sensors
- **Laptop — Windows:** INFERRED from pointer/keyboard/touch and device sensors
- **Laptop — macOS:** INFERRED
- **Laptop — ChromeOS:** INFERRED app-local
- **Laptop — Linux:** INFERRED
- **Desktop — Windows:** INFERRED

**Primary source/reference:** https://developer.android.com/reference/android/view/MotionEvent

### Thumb vs index finger

**Context-engine relevance:** Ergonomics and personalized controls

**Platform availability and limitations:**

- **Android smartphone & tablet:** Not directly identified; probabilistic from contact area, angle, reach and grip
- **Apple iPhone & iPad:** Not directly identified; probabilistic inside own app
- **Laptop — Windows:** Not directly identified
- **Laptop — macOS:** Not directly identified
- **Laptop — ChromeOS:** Not directly identified
- **Laptop — Linux:** Not directly identified
- **Desktop — Windows:** Not directly identified

**Primary source/reference:** https://developer.apple.com/documentation/uikit/uitouch

### Dominant hand

**Context-engine relevance:** Adaptive controls and accessibility

**Platform availability and limitations:**

- **Android smartphone & tablet:** INFERRED from reach zones, grip motion and repeated patterns
- **Apple iPhone & iPad:** INFERRED within own app
- **Laptop — Windows:** INFERRED from mouse/touch/keyboard placement
- **Laptop — macOS:** INFERRED
- **Laptop — ChromeOS:** INFERRED
- **Laptop — Linux:** INFERRED
- **Desktop — Windows:** INFERRED

**Primary source/reference:** https://developer.android.com/reference/android/view/MotionEvent

### Walking while typing

**Context-engine relevance:** Safety and input-mode switching

**Platform availability and limitations:**

- **Android smartphone & tablet:** INFERRED from accelerometer + touch/typing
- **Apple iPhone & iPad:** INFERRED from Core Motion + own-app interaction
- **Laptop — Windows:** Possible only on sensor-equipped device
- **Laptop — macOS:** Possible if motion data available; otherwise external wearable
- **Laptop — ChromeOS:** Possible on equipped Chromebook
- **Laptop — Linux:** Possible if motion sensor/wearable data available
- **Desktop — Windows:** Usually external sensor required

**Primary source/reference:** https://developer.apple.com/documentation/coremotion

### Driving / vehicle context

**Context-engine relevance:** Voice-first mode, mobility assistance

**Platform availability and limitations:**

- **Android smartphone & tablet:** INFERRED from activity recognition, speed, Bluetooth/car integration and location
- **Apple iPhone & iPad:** INFERRED via motion/location/CarPlay-related app context with permissions
- **Laptop — Windows:** Possible from GPS/Bluetooth/vehicle integrations
- **Laptop — macOS:** Possible from paired phone/location/accessory integrations
- **Laptop — ChromeOS:** Possible through Android apps/location
- **Laptop — Linux:** Possible through GPS/Bluetooth/vehicle APIs
- **Desktop — Windows:** Possible through external GPS/vehicle integration

**Primary source/reference:** https://developer.android.com/develop/sensors-and-location/location/transitions

### Reading vs scrolling vs composing

**Context-engine relevance:** Attention and next-action modelling

**Platform availability and limitations:**

- **Android smartphone & tablet:** INFERRED from app-local touch/text events; system-wide only with special access
- **Apple iPhone & iPad:** INFERRED inside own app
- **Laptop — Windows:** INFERRED system-wide with authorized window/input observation
- **Laptop — macOS:** INFERRED with authorized Accessibility/input observation
- **Laptop — ChromeOS:** INFERRED in browser/app scope
- **Laptop — Linux:** INFERRED with desktop monitoring
- **Desktop — Windows:** INFERRED

**Primary source/reference:** https://developer.android.com/reference/android/view/accessibility/AccessibilityEvent

### Fatigue / reduced motor precision

**Context-engine relevance:** Interface adaptation; requires careful validation

**Platform availability and limitations:**

- **Android smartphone & tablet:** RESEARCH INFERENCE from touch errors, cadence and motion; not a medical fact
- **Apple iPhone & iPad:** RESEARCH INFERENCE inside own app
- **Laptop — Windows:** RESEARCH INFERENCE
- **Laptop — macOS:** RESEARCH INFERENCE
- **Laptop — ChromeOS:** RESEARCH INFERENCE
- **Laptop — Linux:** RESEARCH INFERENCE
- **Desktop — Windows:** RESEARCH INFERENCE

**Primary source/reference:** https://developer.android.com/reference/android/view/MotionEvent

### Behavioural biometric identity

**Context-engine relevance:** Continuous authentication and personalization

**Platform availability and limitations:**

- **Android smartphone & tablet:** Demonstrated from swipe/typing/touch patterns; production use requires consent and robust security
- **Apple iPhone & iPad:** Demonstrated inside app; system-wide data unavailable
- **Laptop — Windows:** Demonstrated from keyboard/mouse patterns
- **Laptop — macOS:** Demonstrated
- **Laptop — ChromeOS:** Demonstrated app/browser scope
- **Laptop — Linux:** Demonstrated
- **Desktop — Windows:** Demonstrated

**Primary source/reference:** https://pages.nist.gov/800-63-4/sp800-63b.html

### Next-app / next-action prediction

**Context-engine relevance:** Core context-engine prediction

**Platform availability and limitations:**

- **Android smartphone & tablet:** DERIVED from permitted usage, context and interaction history
- **Apple iPhone & iPad:** DERIVED mainly from own-app and user-authorized integrations; OS has broader internal capability
- **Laptop — Windows:** DERIVED from foreground-window, files, calendar and input data
- **Laptop — macOS:** DERIVED with permissions
- **Laptop — ChromeOS:** DERIVED within browser/Android/enterprise scope
- **Laptop — Linux:** DERIVED with broad user-authorized desktop telemetry
- **Desktop — Windows:** DERIVED

**Primary source/reference:** https://developer.android.com/reference/android/app/usage/UsageStatsManager

**End of category: Behavioural inference — 9 parameters**

---

## End of Sheet 1 — Capability Matrix

**Verified data-row count:** 69

---

# Sheet — Legend & Method

**Non-empty rows:** 11

| How to Read the Capability Matrix |  |  |  |
|---|---|---|---|
| Label | Meaning | Typical requirement | Important limitation |
| YES | A documented or broadly demonstrated way exists. | Permission, API, compatible hardware or user consent. | Does not always mean system-wide access. |
| Own app | The developer can observe the signal only while the user interacts with that developer’s app. | Normal application APIs. | Cannot observe other applications. |
| System-wide | The signal can be observed across applications. | Desktop permission, Accessibility, enterprise management, root/system privilege, or OS ownership. | Often prohibited for covert surveillance. |
| DERIVED | Calculated from raw events rather than directly reported. | Local analytics or machine-learning model. | Accuracy depends on sampling and validation. |
| INFERRED | A probabilistic behavioural conclusion. | Multiple signals and a validated model. | Must not be presented as a certain fact. |
| Hardware-dependent | The API may exist, but the sensor or capability is not present on every device. | Compatible device and driver. | Results vary by manufacturer/model. |
| Restricted / limited | The OS exposes only a narrow, consent-based or role-based path. | Entitlement, default-app role, enterprise policy or explicit user authorization. | App-store policy may be stricter than technical capability. |
| Research and Safety Boundary |  |  |  |
| This workbook maps legitimate, documented, user-authorized, enterprise, open-source, and research-access paths. It does not provide instructions for exploiting devices, bypassing platform security, intercepting credentials, or covertly monitoring users. For a deployable context engine, every signal should be assigned a lawful basis, clear consent flow, retention limit, security classification, and user-visible control. |  |  |  |

## End of Sheet — Legend & Method

**Verified non-empty row count:** 11

---

# Sheet — Sources

**Non-empty rows:** 27

| Platform / topic | Official or primary reference | What it supports |
|---|---|---|
| Android touch | https://developer.android.com/reference/android/view/MotionEvent | Pointer coordinates, size, pressure, tool type, multi-touch and timestamps. |
| Android velocity | https://developer.android.com/reference/android/view/VelocityTracker | Velocity derived from touch events. |
| Android usage | https://developer.android.com/reference/android/app/usage/UsageStatsManager | User-authorized application usage history/statistics. |
| Android notifications | https://developer.android.com/reference/android/service/notification/NotificationListenerService | User-authorized notification listener. |
| Android accessibility | https://developer.android.com/reference/android/accessibilityservice/AccessibilityService | Accessibility events and user-enabled service capabilities. |
| Android UI semantics | https://developer.android.com/reference/android/view/accessibility/AccessibilityNodeInfo | Accessibility tree representation. |
| Android sensors | https://developer.android.com/develop/sensors-and-location/sensors/sensors_overview | Motion, position and environmental sensor APIs. |
| Apple touch | https://developer.apple.com/documentation/uikit/uitouch | Touch location, timestamp, radius and touch properties in an app. |
| Apple motion | https://developer.apple.com/documentation/coremotion | Motion and activity information. |
| Apple app activity controls | https://developer.apple.com/documentation/deviceactivity | Controlled Screen Time–related activity reporting/monitoring. |
| Apple Family Controls | https://developer.apple.com/documentation/familycontrols | Privacy-preserving app/category selection and authorization. |
| Apple speech | https://developer.apple.com/documentation/speech | Speech recognition framework. |
| Apple health | https://developer.apple.com/documentation/healthkit | Granular, user-authorized health data. |
| Windows raw input | https://learn.microsoft.com/en-us/windows/win32/inputdev/raw-input | Low-level keyboard, mouse and HID input. |
| Windows foreground window | https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getforegroundwindow | Retrieval of active foreground window. |
| Windows UI Automation | https://learn.microsoft.com/en-us/dotnet/framework/ui-automation/ui-automation-overview | Programmatic access to UI elements for accessibility/automation. |
| Windows sensors | https://learn.microsoft.com/en-us/uwp/api/windows.devices.sensors | Sensor APIs for equipped Windows devices. |
| Chrome extensions tabs | https://developer.chrome.com/docs/extensions/reference/api/tabs | Tab information within granted extension permissions. |
| Web pointer events | https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events | Unified mouse, pen and touch events in web scope. |
| Web clipboard | https://developer.mozilla.org/en-US/docs/Web/API/Clipboard_API | Permission/user-gesture constrained clipboard access. |
| Linux input | https://www.kernel.org/doc/html/latest/input/input.html | Linux input subsystem. |
| Linux evdev | https://www.kernel.org/doc/html/latest/input/event-codes.html | Input event types/codes and device event representation. |
| Linux sensors | https://www.kernel.org/doc/html/latest/driver-api/iio/index.html | Industrial I/O sensor framework. |
| Linux battery/power | https://www.kernel.org/doc/html/latest/power/power_supply_class.html | Battery and power-supply attributes. |
| Linux accessibility | https://gnome.pages.gitlab.gnome.org/at-spi2-core/ | AT-SPI accessibility infrastructure. |
| Behavioural authentication guidance | https://pages.nist.gov/800-63-4/sp800-63b.html | Authentication risk and biometric considerations. |

## End of Sheet — Sources

**Verified non-empty row count:** 27

---

# Sheet — Combination Ideas

**Non-empty rows:** 10

| Signals combined | Possible context-engine inference/function | Confidence / caution |
|---|---|---|
| Foreground app + notification + immediate unlock + reply latency | Estimate communication importance and preferred response channel. | Requires transparent consent; do not infer relationship sensitivity without validation. |
| Navigation + vehicle speed + car Bluetooth + voice input | Switch to a driving-safe, voice-first interface. | High-confidence when multiple signals agree. |
| Touch-error rate + accelerometer + ambient light + GPS speed | Detect walking outdoors and enlarge controls or defer complex input. | Treat as probabilistic. |
| Typing cadence + correction rate + time of day | Adapt keyboard assistance or suggest voice input. | Do not label medical or emotional condition. |
| Charging + familiar location + low movement + screen inactivity | Infer bedside/overnight routine and reduce interruptions. | User should control quiet-time automation. |
| Rapid app switching + short dwell + repeated scrolling | Detect fragmented attention and offer a focused summary. | Avoid moral judgments or addictive-design exploitation. |
| Calendar + location + headset + conferencing app | Prepare meeting context, notes and relevant files. | Strong practical MVP candidate. |
| Touch zones + device orientation + motion | Infer one-handed grip and reposition controls. | Best implemented locally within own app. |
| App sequence + files opened + browser tabs + calendar | Infer project/task context across a desktop workflow. | Most feasible on Windows/macOS/Linux with user-authorized agent. |

## End of Sheet — Combination Ideas

**Verified non-empty row count:** 10

---

# Workbook Completion Check

- Capability Matrix data rows: **69**
- Legend & Method non-empty rows: **11**
- Sources non-empty rows: **27**
- Combination Ideas non-empty rows: **10**

**Instruction to the analysing model:** Before presenting conclusions, explicitly state that all sections were processed and repeat these counts.
