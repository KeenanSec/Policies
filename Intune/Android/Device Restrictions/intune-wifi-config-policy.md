# Intune Wi-Fi Configuration Policy — Android Enterprise

**Profile Type:** Wi-Fi — Basic  
**Platform:** Android Enterprise (Personally-Owned Work Profile)  
**MDM:** Microsoft Intune

---

## Overview

This document covers the configuration settings for pushing a corporate Wi-Fi profile to Android devices enrolled in Microsoft Intune. Deploying Wi-Fi through MDM ensures devices connect to the corporate network automatically and users never have direct access to the network password.

---

## Configuration Settings

### General

| Setting | Recommended Value | Notes |
|---|---|---|
| Wi-Fi Type | Basic | Use Enterprise (802.1X) only if you have a RADIUS server for certificate-based auth |
| Network Name | Descriptive label (e.g., `Corp-WiFi`) | Display name in Intune only, not the SSID |
| SSID | Exact SSID of your network | Case-sensitive — must match the AP broadcast name exactly |
| Connect Automatically | Enable | Devices connect without user intervention |
| Hidden Network | Disable | Only enable if the AP is actually broadcasting as hidden |

---

### Security

| Setting | Recommended Value | Notes |
|---|---|---|
| Security Type | WPA2-Pre-shared Key | Acceptable for small environments. For enterprise deployments consider WPA-Enterprise with certificates (802.1X) |
| Pre-shared Key | Your Wi-Fi password | Intune encrypts this at rest. Users never see the credential — it pushes silently to the device |

> **Note on WPA-PSK vs WPA-Enterprise:** WPA-PSK means all managed devices share the same key. If a device is lost or a user offboards, the key must be rotated across all devices. WPA-Enterprise with certificate-based auth eliminates this problem by issuing per-device credentials but requires a RADIUS/NPS server.

---

### Proxy

| Setting | Recommended Value | Notes |
|---|---|---|
| Proxy Settings | None | Configure only if your network routes traffic through a web proxy (e.g., Zscaler, Cisco WSA). Leave as None if no proxy exists |

---

### MAC Address

| Setting | Recommended Value | Notes |
|---|---|---|
| MAC Address Randomization | Use Device MAC | **Change from default.** Randomized MACs break MAC-based network controls including MAC filtering, DHCP reservations, and NAC solutions. Use device MAC for managed corporate devices |

> **Why this matters:** MAC randomization is a privacy feature designed for personal devices connecting to public networks. On a managed corporate device it causes connectivity issues and prevents network-layer device tracking and access control.

---

## Full Settings Reference

| Setting | Default | Recommended | Action |
|---|---|---|---|
| Wi-Fi Type | Basic | Basic | Keep |
| Network Name | (empty) | Descriptive label | Set |
| SSID | (empty) | Exact AP SSID | Set — required |
| Connect Automatically | Enable | Enable | Keep |
| Hidden Network | Disable | Disable | Keep |
| Security Type | WPA-Pre-shared Key | WPA2-Pre-shared Key | Keep / Upgrade if available |
| Pre-shared Key | (empty) | Network password | Set — required |
| Proxy Settings | None | None | Keep |
| MAC Address Randomization | Use Randomized MAC | Use Device MAC | Change |

---

## Why Push Wi-Fi via MDM

Deploying Wi-Fi profiles through Intune instead of having users manually connect provides several security and operational advantages:

- Users never see or handle the network password, reducing the risk of credential sharing
- Profiles deploy silently on enrollment with no user action required
- IT can update or revoke the profile centrally without touching individual devices
- Consistent configuration across all managed devices
- Works in combination with Conditional Access to ensure only compliant, enrolled devices can reach corporate resources

---

## Related Policies

- [Android Enterprise Device Restrictions Policy](./intune-device-restrictions-policy.md)
- [Android Enterprise Compliance Policy](./intune-compliance-policy.md)

---

## References

- [Microsoft Docs — Wi-Fi settings for Android Enterprise](https://learn.microsoft.com/en-us/mem/intune/configuration/wi-fi-settings-android-enterprise)
- [Microsoft Endpoint Manager Admin Center](https://endpoint.microsoft.com)
