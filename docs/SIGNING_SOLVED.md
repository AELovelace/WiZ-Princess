# WiZ "pro" (ESP25) local control — SOLVED (2026-12-03)

The pro/ESP25 bulbs (e.g. `ESP25_SHRGB_01`, fw 1.38.0) accept local UDP :38899 commands only when they
carry a valid `hmac` signed with their **home's `udp_signing_key`**. We reverse-engineered the full signing
recipe from on-air captures and **confirmed it against real signatures**. The bridge can now drive these
bulbs with **no cloud**.

## The signing recipe (CONFIRMED)

```
hmac = base64( HMAC_SHA256( hexdecode(udp_signing_key), compact_json(payload_object) ) )
```

- `udp_signing_key` — 32 hex chars (16 bytes), **per home**. `hexdecode` it to raw bytes for the HMAC key.
- `payload_object` — the message's **`params`** (requests, e.g. setPilot) or **`result`** (responses).
  `sigTs` (unix seconds, freshness) lives **inside** that object. `method` / `env` / `hmac` are **NOT** signed.
- `compact_json` — `json.dumps(obj, separators=(",",":"))`, keys in the object's existing order.
- hash SHA-256, output base64.

Verified: the recipe reproduces **3 real captured `registration` HMACs** from home `20000002`
(`wiz_sign.py` self-test = PASS). Reference impl + `set_pilot()` sender: **`wiz_sign.py`**.

### Example wire message (setPilot)
```json
{"method":"setPilot","env":"pro","params":{"state":true,"r":255,"g":0,"b":120,"dimming":100,"sigTs":1796262244},
 "hmac":"<base64 HMAC-SHA256 over the compact params object>"}
```

## How we got here (method, for the write-up)

1. **On-air capture** — `wiz_sniffer/wiz_sniffer.ino` (ESP32, promiscuous, channel-1-locked, MAC-filtered to
   the bulb) streams a rebuildable pcap over serial; `wiz_sniff_capture.py` reassembles it. Caught the real
   app↔bulb pairing the fake-bulb trap never could.
2. **WPA decrypt** — the bulb joined the `test` WPA2 network (channel 1, so our monitor saw it) and we
   captured the 4-way handshake. With the KNOWN `test` passphrase, tshark decrypted the whole session,
   exposing the LAN registration the app decompile never fully showed:
   - bulb→phone UDP :38899 **signed `registration`** (`result` + `hmac` + `sigTs`),
   - phone→bulb `syncPilot`, and HTTP **`POST /complete`** to the bulb's HOME ip (not the SoftAP),
   - cloud TLS to `eu.mqtt.wiz.world` (sealed).
3. **The key** — the WiZ app caches each home's key in cleartext sqlite: `Home.udpSigningKey` in
   `/data/data/com.wizconnected.wiz2/databases/app_database.db`. Pulled it from the rooted emulator
   (`adb root` + copy/pull) once the app was logged in and synced.
4. **Crack** — brute-tested key-encoding × hash × payload-serialization against the captured samples →
   unique match `key=hexdecode, hash=sha256, signed=result(compact)`.

## Gotchas learned
- **-32600 "Invalid Request"**: the bulb rejects commands signed with a DIFFERENT home's key — i.e. it's
  still bonded to its old home. To re-home a pro bulb you must **remove it from the old home** (releases the
  cloud bond) AND factory-reset, then pair fresh. A reset alone doesn't release cloud ownership.
- **-32602**: unsigned / bad-params local command.
- The key is **per home**; moving the bulb to a new home changes the key (and invalidates old signatures).

## Files
- `wiz_sign.py` — the recipe + `set_pilot()` sender (self-tests vs real samples).
- `udp_signing_key.local.json` — the pulled key + recipe (git-ignored).
- `decrypted_lan_20261203.md` — the decrypted registration flow + raw samples.
- `pairing_real_test_20261203.json` — the real `/pairing` body (known plaintext).
- `wiz_sniffer/` — the ESP32 capture rig + README.
- `pull_key_and_verify.py` / `verify_udp_hmac.py` — key-pull (password-grant) and recipe cracker.

## For the MQTT bridge
Hold the bulb's home `udp_signing_key`, then for each command build `{method,env:"pro",params:{...,sigTs:now},
hmac:sign(params)}` and UDP it to `<bulb-ip>:38899`. Use `wiz_sign.set_pilot(ip, params)`. No cloud, no app.
Confirm the setPilot **params** shape against one real toggle capture before shipping (recipe is identical;
only the object differs between registration `result` and setPilot `params`).
