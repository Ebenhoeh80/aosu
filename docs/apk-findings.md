# APK findings (static analysis) – com.glazero.android 5.11.20

[English](apk-findings.md) · [Deutsch](apk-findings.de.md)

Method: unpacked with REA 6.10.1, decompiled with JADX 1.5.7 (JDK 21): 43,336 source files, 264 methods with decompilation errors. Static only, no execution, no key extraction.

## Confirmed

- **Platform:** Tuya SDK under the namespace `com.thingclips` (approx. 13,770 source files reference it). Native libraries: `libThingCameraSDK`, `libThingP2PSDK`, `libthing_security`, `libThingSmartLink`. The Tuya smart plugin system (`thing_uni_plugins`, Tangram modules) is included.
- **Own cloud domain instead of public Tuya domains:** `AppChannel` (`com.glazero.biz.channel`) supplies `api.aosulife.com` (API), `home.aosulife.com` (H5), `aosulife.com` (channel host). Channel ID `aosu`, PID `glazero`, app abbreviation `AS`. Public Tuya hosts (`tuyaeu.com` etc.) do not occur in the code as plain text.
- **Regional resource hosts:** `down-us.aosulife.com`, `down-eu.aosulife.com`, `down-cn.aosulife.com.cn` (path `/app/res/<hash>`).
- **Further services:** Firebase (`glazero-app-default-rtdb`), Getui push, Agora RTC/RTM, Sentry/Crashlytics, app link `ulink.aosulife.com`.
- **Device architecture:** In addition to Wi-Fi cameras there is the base station **aosuBase** (also "aosuCortex"). Recordings are stored there, cameras pair with it. Pairing via AP hotspot `AosuLife-XXXX`.

## Conclusions (still hypotheses)

- Aosu probably runs in a **private Tuya cloud instance from Glazero**. The public Tuya path (Smart Life, Tuya IoT project, go2rtc Smart API) then very likely does **not** work. This is confirmed by the live test with a real camera.
- A client would have to access the Glazero API (`api.aosulife.com`) with the app credentials. Their keys are in `libglazero-security` or `libthing_security`. Extraction is **not authorized** and will not be attempted without an explicit decision by the user.

## Device observation (passive, 2026-11-21)

Test device: Samsung SM-S901B, Android 16, app 5.11.20 (identical to the XAPK), logged in, 5 devices, home LAN 192.168.10.0/24.
- Established TCP connections of the app (UID 10319) go exclusively to the **IPv6 internet**: `:443` (HTTPS) and **`:8883` (MQTT over TLS)**. At least one destination is in the range `2a05:d014::/..`, which in my assessment is AWS eu-central-1 (not verified).
- When idle (home screen, no live view), there is no connection to the LAN. The phone's ARP table shows only the gateway.
- Conclusion (hypothesis): control and events run via cloud MQTT. Whether live view goes directly to the camera via P2P or through the cloud is only revealed by an observation during a live view session.

### Live view measurement (solar camera, "Live" tab)

- Cameras are behind the base station **H1L** and have no own LAN IP. In the test, the app **did not** contact the camera/H1L on the LAN: no TCP/UDP connection to 192.168.* during the stream, even though the phone was on the same Wi-Fi.
- During live view, HTTPS (443), MQTT-TLS (8883) and a long-lived UDP socket to `2600:1901::` (in my assessment Google Cloud address space, not verified) remained active. In addition there was a TCP destination `57.131.x.x:1443`. Live view therefore very likely runs via cloud/relay infrastructure and not locally.
- The app keeps local UDP sockets open on **6666 and 6667**. These correspond to the known Tuya LAN discovery ports (broadcast). Whether the H1L responds to them is open and can be checked by passive listening on the LAN.
- App UI: the "Ereignisse" tab offers **Cloud / Local**. "Local" plays back recordings from the base station. The live view has lighting, voice change, two-way talk and two warning actions (not triggered).
- Test note: A first tap accidentally hit a Black Friday tile and briefly opened the shop page in the browser. Nothing was confirmed there, and the app was restored with the back button.

### Push notifications (passive, 2026-11-22, with real content)

After two earlier measurement windows without any captured notification (~85 min., see ADR 0002), a real motion notification arrived on 22.11. Read directly via `adb shell dumpsys notification --noredact`:

- **Confirmed:** the notification on channel `event.v2` contains the **camera name in plain text** in the `android.text` field (format: "Ereignis vor <Kameraname> entdeckt"), no title (`android.title` is literally `null`). Thus the previously open question "can path A (push notifications) distinguish cameras?" is **answered positively**.
- **Practical peculiarities of the raw format** (now corrected in `tools/notification_bridge.py`, tests in `tests/test_notification_bridge.py`): on this device, the entire `NotificationRecord` header including `key=...` is on **one line**, followed by an embedded `: Notification(...)` description — a naive `key=([^\r\n]+)` accidentally captures this whole remainder. In addition, `String (...)`-wrapped text appears with a closing parenthesis that remains in the parsed text without special handling.
- **Still unknown:** whether the silent channels (`silence.v2`, `lowpower.v2`, `dismantle.v2`, `call.v2`) also carry the same camera name in the text, since so far only `event.v2` has been observed for real.

## Not checked / open

- Login flow, endpoint list and signature procedure (classes with `com.glazero.*`, Retrofit interfaces).
- Whether cameras/aosuBase offer local ports or RTSP/ONVIF (only checkable with a device on the LAN).
- Actual network traffic (needs a device, passive observation).
