# Privacy Policy — Cruising Log

**Publisher:** King Paramount Canal Adventures  
**Effective date:** 2 May 2026  
**Contact:** ccwakely@gmail.com

---

## Overview

Cruising Log is a canal boat journey tracker. We take your privacy seriously. This policy explains what data the app collects, how it is used, and with whom it is shared.

**The short version:** almost all your data stays on your device. We do not operate servers, do not require an account, and do not sell your data to anyone.

---

## 1. Data We Collect and How It Is Stored

### GPS Location
When you tap **Log Position**, the app reads your device's GPS coordinates (latitude, longitude, and accuracy in metres). This data is stored **locally on your device** in an encrypted SQLite database (`cruising-log.db`) inside the app's private storage. It is never transmitted to King Paramount Canal Adventures or any advertising network.

### Photographs
If you choose to attach a photo to a log entry, the image is stored **locally on your device** in the app's private documents folder. Photos are never uploaded to any server operated by King Paramount Canal Adventures.

### Notes
Any text notes you type are stored **locally on your device** in the same SQLite database. They are never transmitted.

### Boat Details
The boat name and Canal & River Trust (CRT) licence number you enter are stored **locally on your device**. They are never transmitted to King Paramount Canal Adventures.

### App Settings
Your notification preferences and active boat selection are stored using your device's local key-value store (AsyncStorage). They are never transmitted.

---

## 2. Third-Party Services

Cruising Log communicates with two external services. Neither is operated by King Paramount Canal Adventures.

### Canal & River Trust (CRT) ArcGIS API
When you log a position, the app sends your GPS coordinates (latitude and longitude) to the Canal & River Trust's publicly available ArcGIS FeatureServer in order to look up the name of the canal or waterway you are on. This lookup happens automatically in the background after a log entry is saved, and can also be triggered manually from the log detail screen.

- **Data sent:** Latitude and longitude only (no boat name, photos, or notes)
- **Who receives it:** Canal & River Trust / Esri ArcGIS
- **CRT Privacy Policy:** [https://canalrivertrust.org.uk/privacy-policy](https://canalrivertrust.org.uk/privacy-policy)

You can use the app without the CRT lookup working — if it fails, you can log positions normally and the waterway name will simply not be shown.

### OpenFreeMap (Map Tiles)
The app displays maps using tiles provided by OpenFreeMap. When you view a map screen or export a PDF, your device fetches tile images from OpenFreeMap's servers. These requests include standard network information such as your device's IP address and the tile coordinates being viewed, but do not include any data from your log entries.

- **Data sent:** Tile coordinates and standard HTTP request headers (including IP address)
- **Who receives it:** OpenFreeMap / Protomaps
- **OpenFreeMap Privacy Policy:** [https://openfreemap.org](https://openfreemap.org)

---

## 3. Advertising

The free version of Cruising Log is ad-supported. If and when an advertising SDK is integrated into the app, this policy will be updated before that version is released to describe what data the ad network collects and how it is used. The premium (ad-free) upgrade contains no advertising SDK.

---

## 4. Permissions

The app requests the following device permissions:

| Permission | Why it is needed |
|---|---|
| **Precise Location** | To record your boat's GPS position when you tap Log Position |
| **Camera** | To take a photo to attach to a log entry |
| **Photo Library** | To choose an existing photo to attach to a log entry |
| **Notifications** | To send an optional reminder if your boat has been in the same location for 14 days |

You can deny any of these permissions. The app will continue to work for the features that do not require the denied permission. Notification permission can be granted or revoked at any time in your device Settings.

---

## 5. Data Retention and Deletion

All data (log entries, photos, boat profiles, settings) is deleted automatically when you uninstall the app. You can also delete individual log entries or entire boat profiles (along with all their associated logs) from within the app at any time.

We do not hold any copies of your data.

---

## 6. Children

Cruising Log does not knowingly collect personal information from children under 13. The app does not require an account and does not transmit personal data to our servers, so it is suitable for use by all ages.

---

## 7. Changes to This Policy

If we make material changes to this policy, we will update the effective date above. Continued use of the app after a policy update constitutes acceptance of the revised policy.

---

## 8. Contact

If you have questions about this privacy policy, please contact us at:

**ccwakely@gmail.com**  
King Paramount Canal Adventures
