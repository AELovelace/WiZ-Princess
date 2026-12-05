# Capture notes — bulb re-homed via NAS (2026-12-03)

pcap: `wiz_capture_20261202_182649.pcap` (~7 min, bulb-filtered, WPA-decrypted with the `test` PSK).
This capture documents a SUCCESSFUL re-home of the bbcc bulb into a NEW home, driven from the NAS.

## What the wire shows
- Bulb `9877d5aabbcc` joined `test` (EAPOL handshake + DHCP, hostname `wiz_aabbcc`) → **`192.168.1.50`**.
- **NAS `192.168.1.20` ran `POST /complete`** to the bulb (`192.168.1.50:80`, `User-Agent: Dart/3.11 (dart:io)`,
  body ~15 bytes = `{"force":true}`) → bulb **`200`**. So the NAS (our tooling) completed the pairing.
- **NEW message type captured — signed `firstBeat` broadcast** (bulb → `192.168.1.255`, UDP **:38900**):
  ```json
  {"method":"firstBeat","env":"pro","params":{"mac":"9877d5aabbcc","homeId":20000006,"fwVersion":"1.38.0",
   "matterVersion":"v1.0","productId":8866,"sigTs":1796265150},
   "hmac":"B24PB4G7+OLM1TSNKpbLV6MQijXFjBgyZiYE0CmP3vI="}
  ```
  → **the bulb is now in home `20000006`** and announces itself with a signed `firstBeat` on boot/join.
- Bulb cloud: TLS to `eu.mqtt.wiz.world` (AWS `3.92.224.71`), plus mDNS/NTP/DNS — normal.

## Ports (clarified)
- **:38899** = command/response channel (setPilot, registration replies) — signed.
- **:38900** = push/broadcast channel — the bulb's `firstBeat` / `syncPilot` pushes, broadcast to `.255` — signed.
  Same signing recipe (params object, compact JSON, HMAC-SHA256 with the home key).

## Status / what this unlocks
- **The bulb is now in a home we (the NAS/guest token) created: `20000006`.** This is the "pro bulb in a home we
  control" we were after — NOT the emulator's account (emulator DB has 19000000/20000002/20000004, not 20000006).
- To verify this `firstBeat` and to CONTROL the bulb, we need **home 20000006's `udp_signing_key`**:
  - from the NAS session that minted it: `GET /api/v2/home/20000006/export-home-structure` (its guest token), OR
  - have the emulator app log into that guest session so it syncs to `Home.udpSigningKey`.
- The signing recipe is ALREADY proven (home 20000002, 3 samples). `firstBeat` uses the same recipe on `params`,
  so once we have 20000006's key, `wiz_sign.sign_object(key, firstBeat_params)` must reproduce the hmac above —
  that's the confirmation, then `wiz_sign.set_pilot("192.168.1.50", {...})` drives the light. No cloud.

## New home ids seen across this session (for tracking)
- 20000002 "My home" — original (phone's Google home; our 3 crack samples came from here).
- 20000003 / 20000004 / 20000005 — guest homes created during attempts.
- **20000006 — the home the bulb is NOW bonded to (NAS-minted). KEY NEEDED to finish.**
