# Privacy Policy

🌐 [Version française](/fr/privacy-policy)

**Last updated : December 2026**

## 1. Introduction
This privacy policy describes how HydroZen collects, uses and protects your personal data.
It applies to the HydroZen app on **Android** (Google Play) and **iOS / iPadOS** (App Store).

HydroZen has **no user accounts** and **no servers of its own**. Everything you enter in the app
stays on your device. The only data that leaves your device is described below, and goes directly
to the third-party services listed in section 5.

## 2. Data collected

### Data stored only on your device
The following data is created and stored **locally on your device only**. It is never sent to us
or to any third party :
- Water intake logs and daily goals
- Profile information you enter (weight, age, activity level, preferences, units)
- Reminders and their schedule (delivered as local notifications on your device)
- Hydration Lab experiments and insights
- Home screen widget data (shared only between the app and its widget on your device)

This data is removed when you uninstall the app. If you use your device's own backup
(Android backup or iCloud device backup), it may be included in that backup, which is managed
by Google or Apple under your account and their privacy policies.

### Advertising (Google AdMob)
The free version of HydroZen shows ads. Premium users don't see ads.
When ads are shown, AdMob may collect :
- Advertising ID (Android Advertising ID, or Apple IDFA only if you allow tracking — see below)
- IP address
- Device information (model, OS version)
- Ad interactions and diagnostic data

Ads are personalized only if you consent to it in the consent message (where GDPR applies).

**iOS — App Tracking Transparency :** on iPhone and iPad, HydroZen asks for your permission
before your device's advertising identifier (IDFA) can be used for tracking. We only ask if you
have not already refused personalized ads in the consent message. If you choose
**Ask App Not to Track**, the IDFA is not available to HydroZen or Google, and you will only see
non-personalized ads. You can change this at any time in **Settings → Privacy & Security → Tracking**.

### Analytics (Firebase Analytics / Google Analytics for Firebase)
To understand which acquisition channels bring users to HydroZen and how the app is
used, we collect analytics events when you consent :
- App install source and campaign attribution (UTM parameters from Google Play links, Android)
- Automatic events : first open, session start, screen views, user engagement, in-app purchases
- Custom events : app share initiated, in-app review flow requested/completed
- Device model, OS version, app version, locale, and a technical Firebase install identifier

No health data, precise location, or personal identifiers are ever included in these events.
Collection is gated on your consent choice in the consent message (where GDPR applies).

### Crash diagnostics (Firebase Crashlytics)
To keep the app stable, we collect anonymous crash reports containing :
- Stack trace and cause of the crash
- Device model, operating system version (Android or iOS), and app version
- A technical Firebase install identifier (used to group crashes; not linked to any personal account)

No health, location, or advertising data is included in crash reports.

### Weather (Norwegian Meteorological Institute — api.met.no)
Weather-based goal adjustment is **off by default**. When you enable it, your device's
location is **rounded to about 1 km** (two decimal places of latitude and longitude) before
it is sent to api.met.no to retrieve the local temperature. Your precise location never leaves
your device, and the coordinates are not stored by us.

### In-app purchases (HydroZen Premium)
Premium is a one-time purchase processed entirely by **Google Play** (Android) or the
**App Store** (iOS). We never receive your name, email, or payment details. The app only
receives confirmation that Premium is unlocked on your account.

### Health & Fitness data (Health Connect on Android, Apple Health on iOS)
If you choose to connect HydroZen to your device's health platform, the app requests access to :

| Data                                  | Access       | Why                                                   |
|---------------------------------------|--------------|-------------------------------------------------------|
| Hydration (water)                     | Read / write | Sync your water intake with other apps                |
| Weight                                | Read / write | Personalize your daily hydration goal                 |
| Exercise sessions / workouts          | Read         | Adjust your goal based on workout intensity           |
| Steps                                 | Read         | Adjust your goal based on daily activity              |
| Sleep                                 | Read         | Adjust your goal based on last night's sleep          |
| Total calories burned (Android only)  | Read         | Improve the exercise-based goal adjustment            |

This data is :
- Read and/or written locally on your device via Health Connect or Apple Health
- **Never transmitted to our servers** (we have none)
- **Never shared with third parties**, including advertising and analytics providers
- **Never used for advertising, marketing, or data mining**
- **Never sold**
- Only used to provide the hydration features of the app

You choose which data types to share, and can change this at any time in the Health Connect
app (Android) or in **Settings → Health → Data Access & Devices → HydroZen** (iOS).

## 3. Purpose of data processing

| Data                     | Purpose                         | Legal basis                                              |
|--------------------------|---------------------------------|----------------------------------------------------------|
| On-device data           | Core app functionality          | Not transmitted — stays on your device                   |
| AdMob data               | Display ads                     | Consent (GDPR Art. 6.1.a)                                |
| Analytics events         | Measure acquisition and usage   | Consent (GDPR Art. 6.1.a)                                |
| Crash diagnostics        | Detect and fix app crashes      | Legitimate interest (GDPR Art. 6.1.f)                    |
| Weather location (~1 km) | Adjust daily hydration goal     | Consent, given by enabling the feature (GDPR Art. 6.1.a) |
| Health data              | Core app functionality          | Explicit consent (GDPR Art. 9.2.a)                       |
| Purchase confirmation    | Unlock Premium                  | Performance of a contract (GDPR Art. 6.1.b)              |

## 4. Health data — specific commitments
In compliance with Google Play's Health Connect policy and Apple's App Store Review
Guidelines (5.1.3) and HealthKit terms, we confirm that :
- Health data is only used to provide or improve the app's health features
- Health data is never used for advertising, analytics, marketing, or data brokers
- Health data is never sold or shared with third parties
- HydroZen never uploads health data to iCloud or any other cloud service
- Health data access is limited to what is strictly necessary (data minimization)
- Health data read by the app is removed from HydroZen when you uninstall it; data in
  Health Connect or Apple Health stays under your control in those apps

## 5. Third parties

### Google AdMob and User Messaging Platform (Google)
Used to display ads in the free version and to collect your consent choices (GDPR / US state privacy laws).
- Privacy policy : https://policies.google.com/privacy
- How Google uses data from apps : https://policies.google.com/technologies/partner-sites
- Opt-out : https://adssettings.google.com

### Firebase Analytics / Google Analytics for Firebase (Google)
Used to measure acquisition (which channels bring installs) and aggregate usage.
Where GDPR applies, collection is denied by default and only activated once you grant consent
through the consent message. Data collected is limited to install source, session/screen events,
and a technical install identifier; no health, location, or personal data is included.

Where GDPR applies, you can change or withdraw your consent at any time from
**Profile → Manage Consent**.

- Privacy policy : https://firebase.google.com/support/privacy

### Firebase Crashlytics (Google)
Used to detect and diagnose app crashes so we can fix them.
Collected data is limited to stack traces, device/OS/app version, and a technical install
identifier; no health, location, or advertising data is included.
- Privacy policy : https://firebase.google.com/support/privacy
- Opt-out : **Profile → Crash reporting**

### Norwegian Meteorological Institute (api.met.no)
Used to retrieve local weather data when you enable weather-based hydration adjustment.
Your approximate coordinates (rounded to about 1 km) are sent to api.met.no for each
temperature lookup.
- Privacy policy : https://www.met.no/en/About-us/privacy

### Google Play and the App Store
Process Premium purchases and app distribution under their own privacy policies.
- Google : https://policies.google.com/privacy
- Apple : https://www.apple.com/legal/privacy/

### Health Connect (Android) and Apple Health (iOS)
On-device platforms used to read/write health data, with your permission.
- Health Connect : https://support.google.com/googleplay/answer/12954039
- Apple Health : https://www.apple.com/legal/privacy/data/en/health-app/

## 6. Data retention
- **On-device data** (logs, profile, reminders, health data read by the app) : kept on your
  device until you delete it in the app or uninstall the app
- **AdMob data** : managed by Google per their own retention policy
- **Analytics data** : retained by Google Analytics for at most 14 months
- **Crash reports** : retained for 90 days maximum
- **Weather location** : not stored by us; met.no's own retention applies to their logs

## 7. Your rights (GDPR)
You have the right to :
- **Access** your personal data
- **Correct** inaccurate data
- **Delete** your data
- **Withdraw consent** at any time from **Profile → Manage Consent** (where GDPR applies)
- **Object** to crash reporting at any time from **Profile → Crash reporting**
- **Lodge a complaint** with your local data protection authority (e.g. CNIL in France)

Because HydroZen has no accounts and no servers, most of your data exists only on your device :
you can view, edit, or delete it directly in the app, or delete everything by uninstalling it.
Health data can be managed or deleted directly in Health Connect (Android) or Apple Health (iOS).
For data held by Google (ads, analytics, crash reports), contact us and we will help with your request.

## 8. Data security
We do not store your data on any server. Your logs, profile, and health data remain on your
device, protected by your device's security and by the Health Connect (Android) or
HealthKit (iOS) permission systems. Data sent to third parties (section 5) is encrypted in
transit (HTTPS).

## 9. Children
This app is not intended for children under 13.
We do not knowingly collect data from children.

## 10. Changes to this policy
We may update this policy periodically.
The "Last updated" date at the top will reflect any changes.
Continued use of the app after changes constitutes acceptance.

## 11. Contact
For any privacy-related questions :
contact@hydrozen.app
