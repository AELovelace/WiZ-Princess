# WiZ "ESP25" local onboarding — reverse-engineering notes

Goal: document how the WiZ app provisions a **newer ESP25 bulb** (e.g. `ESP25_SHRGB_01`,
firmware **1.33.0**) onto Wi-Fi over its local SoftAP, so we can build an **app-free bulk-join
tool**. These bulbs are the "pro"/encrypted tier the community only vaguely warned about; no
public doc of the endpoint existed before this.

Target bulb seen on the bench: MAC `98:77:d5:aa:bb:cc`, module `ESP25_SHRGB_01`, fw `1.33.0`,
SoftAP SSID `WiZConfig_bbcc`, AP gateway/bulb IP `192.168.56.1`.

## How the capture was done (repeatable)
The bulb's setup server is **plain HTTP on :80** and its onboarding endpoint is not guessable,
so we let the app tell us: a **decoy** that impersonates the bulb and logs every request.
- NAS (`mt7921e`, AP-mode capable) runs an **open AP named `WiZConfig_bbcc`** via `hostapd`
  (`nas_fake_ap.sh`), DHCP via `dnsmasq`, internet via NAT so the app's cloud steps complete.
- `fakebulb.py` answers `GET /device` with the **real captured identity** and logs everything;
  a client-:80 → :8080 redirect puts the phone's bulb traffic into our logger.
- Phone (real WiZ app, throwaway account) runs **manual pairing** → it POSTs the creds to us.

The real bulb is powered OFF during capture so the phone joins the decoy.

## THE ENDPOINT  (first documented)
```
POST http://192.168.56.1/pairing
Content-Type: application/json; charset=utf-8
User-Agent: Dart/3.11 (dart:io)          # confirms the app is Flutter/Dart
```
Body (one real capture, secrets masked):
```json
{
  "enc_ssid": "‹base64, 16 bytes›",   // AES-encrypted Wi-Fi SSID
  "enc_pwd":  "‹base64, masked›",      // AES-encrypted Wi-Fi password
  "pwd":      "‹short plaintext frag›",// 7 chars for a 14-char pw -> password is split/obfuscated
  "offsets":  [11, 0],                 // indices controlling the pwd split/reassembly
  "iv":       "n6tuoc/oEqk3D6VY9MWQfA==", // AES-CBC IV, base64 16 bytes, random per request
  "hid":      "‹home id, int›",        // the account's WiZ cloud "home" id
  "env":      "pro",                   // encrypted firmware tier
  "reg":      "eu",                    // region
  "ts":       1796174687               // unix timestamp
}
```
The bulb also probes over **UDP :38899** ("network diagnosis") and the app does a BLE discovery
pass; manual pairing uses the **SoftAP HTTP** path above.

## The crypto — SOLVED (the encryption is done by the WiZ CLOUD, not locally)
Blutter decompile (Dart 3.11.5, android arm64) of the real `libapp.so` traced the full chain:

```
APPairingBloc._onEncryptPassword                      (wiz_v2/bloc/pairing/ap/ap_pairing_bloc.dart)
  -> UtilityApiController.apEncryptPwd                (…/communication/api/controllers/utility_api_controller.dart)
  -> UtilityAPIV2Client.apEncryptPwd                  (…/communication/api/v2/clients/utility_api_v2_client.dart)
  -> RestAPI.executeAuthRequest  POST  /api/v2/utility/ap-encrypt-password   [AUTHENTICATED]
     base host: https://api.wiz.world   (reg "eu" / env "pro"; China = api.wizconnected.cn)
  -> returns {enc_ssid, enc_pwd, pwd, offsets, iv, hid, env, reg, ts}
  -> PairingAP.startPairing  POST  http://<bulb>/pairing   with that blob
```

So **there is no local key to recover**. The app sends the *plaintext* Wi-Fi ssid+password (with the
account's home id `hid`) to WiZ's cloud over an **authenticated** request; the cloud encrypts them with
a secret the bulbs trust from the factory and returns the blob; the app just **forwards** it to the
bulb's `/pairing`. This is why the decoy (which supplied no key material) still received a valid blob,
and why the phone needed internet. The `encrypt`/`pointycastle`/`X25519` code in the app is for the
**camera / video-sync** features, not bulb Wi-Fi pairing — a red herring.

## Bulk-join: NO ACCOUNT NEEDED (guest/anonymous grant) — provisioning CONFIRMED WORKING
The app authenticates **guest** sessions via an OAuth grant **`urn:anonymous`** (from
`wiz_v2/communication/oauth/grant_type.dart`), so blobs can be minted with just the app's own client
creds — no user account. End-to-end, self-minted, tested 2026-12-01 (bulb joined Wi-Fi, see RESULT):

1. **Guest token:** `POST https://api.wiz.world/oauth/v2/token`
   (`Content-Type: application/x-www-form-urlencoded`, header `user-agent: WiZApp/2`), body
   `grant_type=urn:anonymous&client_id=<id>&client_secret=<secret>&scope=wiz_android_v2`
   → `{access_token (bearer, 24h), refresh_token, scope, token_type, expires_in}`.
2. **Mint the cloud blob:** `POST https://api.wiz.world/api/v2/utility/ap-encrypt-password`
   `Authorization: Bearer <token>`, JSON body **`{"wifi_ssid": "...", "wifi_password": "..."}`**
   (field names are `wifi_ssid`/`wifi_password`, NOT ssid/pwd; `hid` is NOT required for the guest).
   → returns **`{wifi_ssid (enc), wifi_password (enc), iv, offsets, ts}`** (offsets are random per call).
3. **Build the `/pairing` body** by remapping the cloud blob to the bulb's field names and adding the
   plaintext `pwd` fragment:
   - `enc_ssid` ← cloud `wifi_ssid`;  `enc_pwd` ← cloud `wifi_password`;  copy `iv`, `offsets`, `ts`.
   - **`pwd` = the SECOND HALF of the plaintext Wi-Fi password** (`password[len//2:]`), verified against a
     captured example. Offset-independent.
   - add `"hid"` (int; bulb seems to ignore it — see RESULT), `"env":"pro"`, `"reg":"eu"`.
4. **Flash every bulb:** join each `WiZConfig_xxxx` SoftAP, `POST http://192.168.56.1/pairing` with that
   body. One cloud blob works for ALL bulbs on the same Wi-Fi (not bulb-specific). The bulb returns HTTP
   200 and reboots onto the Wi-Fi.

**Confirmed OAuth creds** (field names recovered by Blutter from `_SecretConstants` in
`wiz_v2/util/constants.dart`; stored git-ignored in `oauth_client_creds.local.md`):
- `clientId` = `EXAMPLE_CLIENT_ID…`   · `clientSecretProd` = `EXAMPLE_CLIENT_SECRET…`   · `scope` = `wiz_android_v2`
- non-prod: `clientIdNonProd` = `EXAMPLE_NONPROD_ID…`, `clientSecretNonProd` = `EXAMPLE_NONPROD_SECRET…` (dev/stg).

Tooling: `wiz_provision.py` (login/encrypt/pair), config in `wiz_config.local.json` (git-ignored).

## RESULT 2026-12-01: provisioning WORKS, but control is CLOUD-LOCKED
Using only the guest token + our own `/pairing` body, bulb `98:77:d5:aa:bb:cc` **joined the home Wi-Fi**
(router lease `192.168.1.50`, name `wiz_aabbcc`). No app, no account — the full pipeline is ours.
BUT the bulb is then **dormant / half-paired**:
- It answers **ICMP ping** (~50%) but returns **nothing** to WiZ **UDP :38899** (getPilot/getSystemConfig/
  setPilot) or HTTP `/device` on the LAN — i.e. no local control.
- Its **`WiZConfig_bbcc` setup AP stays broadcasting** → pairing never *completed*.
Most likely causes: (a) we registered with a **borrowed `hid`** (`20000001`) that isn't valid for our
guest token, so cloud **registration never finishes** and the control service never activates; and/or
(b) control requires **cloud-signed UDP** (`udpSecurityLevel` / `udp_signing_key` / `sigTs`, endpoint
`/rotate-udp-signing-key`, `wiz_udp_native/.../udp_hmac_util.dart` HMAC). So these bulbs are **deeply
cloud-coupled** and a plain no-cloud local bridge can't drive them as-is.

## Deeper dive 2026-12-02: guest home, the UDP signing key, and the REGISTRATION WALL
Pushed the no-account path all the way. New, working pieces:
- **Guest token** (`grant_type=urn:anonymous`, prod creds) → bearer, 24h. CONFIRMED live.
- **Create our own home:** `POST https://api.wiz.world/api/v2/home` (Bearer), JSON body
  **`{"name": "...", "timezone": "America/New_York"}`** (`country_code` is rejected) →
  `{"success":true,"data":{"id":<hid>,"owner_id":<guest user>,"region":"eu", ...}}`. Gives a real `hid`.
- **The per-home UDP signing key:** `GET https://api.wiz.world/api/v2/home/<hid>/export-home-structure`
  → `{"data":{"url":"<presigned S3>"}}`; fetch that URL → home JSON incl.
  **`"udp_signing_key": "<32 hex = 16 bytes>"`**. This is the key the bulb validates local commands with.
- **The local-command signing algorithm** (`wiz_udp_native/.../udp_hmac_util.dart` `setSignatureAndGenerateHmac`,
  called from `messages.dart` for setPilot/setEffect/setSystemConfig/pulse):
  `sig = base64( HMAC( hexDecode(udp_signing_key), utf8( jsonEncode(message) ) ) )`, hash via
  `package:crypto` (sha256 most likely — untested), plus a `sigTs` timestamp in params and `env:"pro"`.
- **Other useful endpoints found:** `POST /api/v2/home/<hid>/pilot` (cloud light control),
  `POST /api/v2/home/<hid>/rotate-udp-signing-key`, accessory API (`createAccessory`,
  `/api/v2/room/<id>/accessory-pairing-start` — for *accessories* like switches, not bulbs).

### THE WALL (why control doesn't work yet)
The AP-pairing bloc makes **only** the `apEncryptPwd` cloud call — a light **registers itself** with the
cloud after joining Wi-Fi; there is no app-side "add light to home" call. In practice our bulb:
- joins Wi-Fi fine (router lease, ARP), flashes purple ("registering"), then goes solid white / drops its
  setup AP — but **never appears in our home** (`export-home-structure` stays empty) and is **not locally
  reachable** (no ping, no UDP :38899 reply even to unsigned reads, no HTTP). Repeated attempts: same result.
- Conclusion: the bulb's self-registration into our guest home **does not complete**, so its control
  service never activates. The registration handshake is **in the bulb's firmware** (not the decompiled
  app), and the cloud won't associate the device to our guest home from the generically-minted blob. So
  from the app decompile alone we cannot finish it. These "pro" bulbs are **cloud-registration-gated**:
  they need WiZ's real signed-in onboarding (or cloud connectivity the target net may lack) to become
  usable — a poor fit for no-cloud local control on an isolated network.

## 2026-12-02 LIVE PAIRING PROGRESS (python/wiz_reversing/full_pair.py)
Captured the REAL app /pairing body via the fake-bulb trap (fakebulb.py + nas_fake_ap.sh, app on fake AP):
  {"enc_ssid","enc_pwd","pwd":"<2nd half plaintext>","offsets":[7,22],"iv","hid","env":"pro","reg":"eu","ts"}
  i.e. OLD field names (enc_ssid/enc_pwd/pwd/hid), NOT the PairingEncryptionDto names. The app encrypts only
  the FIRST HALF of the password via apEncryptPwd (decompile: substring(0,len/2)) and sends the SECOND HALF
  as plaintext `pwd`. full_pair.py now matches this + sends UDP registration first -> **/pairing returns 200**
  (was 400 with wrong body). BIG progress.
STILL UNSOLVED: bulb accepts /pairing (200) but never actually joins wifi (reverts to AP), on BOTH a fresh
  unowned bulb (mac ...5086) AND the owned one, AND when replaying the exact captured blob (stale ts). So it's
  NOT cloud-ownership and NOT just our enc output. Remaining suspects: (a) `offsets` semantics / our
  apEncryptPwd input differs from the app (compare_encrypt.py will show offsets for first-half/full/2nd-half
  once the cloud is back), (b) a post-/pairing step/confirmation the bulb needs before it commits to the join.
  Unsigned local setPilot is REJECTED (-32602) -> pro bulb requires the home udp_signing_key, so we MUST get
  it into our own home. Note 2026-12-02: api.wiz.world /oauth/v2/token started returning 500 (their side /
  possible anon-auth throttle after ~7 guest homes) - cloud steps blocked until it recovers.

## ✅ BREAKTHROUGH 2026-12-02 (rooted emulator + Blutter): the TWO steps we skipped
Reading the decompiled app proved our "unbreakable device-cert wall" conclusion WRONG. The bulb's
AWS-IoT cert is real but NOT our problem (the real bulb has a valid one). Our self-minted pairing
never registered because we omitted the final two steps of the app's AP-pairing flow.

App is Flutter (dart:io -> ignores system proxy + its own BoringSSL), so live MITM would need reFlutter;
instead we read `asm/wiz_v2/bloc/pairing/ap/ap_pairing_bloc.dart` and `wiz_pairing_ap/src/pairing_ap.dart`.

COMPLETE AP (SoftAP) pairing sequence:
  1. GET  http://192.168.56.1/device   -> bulb mac + model            (PairingAP.requestDeviceInfo)
  2. POST https://api.wiz.world/api/v2/utility/ap-encrypt-password (auth) -> blob   (EncryptPassword)
  3. POST http://192.168.56.1/pairing  -> bulb joins router          (SendEncryptedCredential)
  4. (NetworkChanged: phone back on home wifi; bulb now on router)
  5. POST https://api.wiz.world/api/v2/light  (auth bearer) {macAddress, homeId, roomId, name}
       = DeviceRepository.createDevice / DeviceAPIV2Client.createDevice   <-- WE NEVER DID THIS
       registers the device (by MAC) into the home; response = DeviceDto (assigned id, ip, ...)
  6. POST http://<bulb-ip>/complete   {force: <bool>}
       = PairingAP.confirmLightCreation  (dart:_http postUrl)            <-- NOR THIS
       finalizes on the bulb -> omitting it is why ours stuck on SOLID WHITE ("didn't finish setup")

To bring a pro ESP25 bulb into our OWN guest home with NO app:
  existing flow (guest token, home, ROOM, apEncryptPwd blob, /pairing, UDP registration)
  + step 5 createDevice: POST /api/v2/light  (our bearer)  {macAddress, homeId, roomId, name}
  + step 6: POST http://<bulb>/complete  {force:true}
  then export-home-structure -> OUR udp_signing_key -> the bridge signs local setPilot.

DeviceDto fields (device_dto.dart): mac_address, home_id, room_id, model_id, name, ip, network_hash,
  group_id, icon_id, type, state, fw_version... (minimal create body = macAddress/homeId/roomId/name).
Cloud control endpoints too: POST /api/v2/light/{id}/pilot (setPilot, header `WiZ-mac-address`),
  /api/v2/light/{id}/effect. Device base url = {api}/api/v2/light.
NEXT: add steps 5+6 to python/wiz_reversing/ tooling; test a real factory-reset bulb via the NAS.

### Bulb LED states (observed on ESP25_SHRGB_01, fw 1.38.0)
- pulsing BLUE   = ready / SoftAP up, waiting for creds
- pulsing PURPLE = pairing mode (its default after a short wait)
- blinking ORANGE = ERROR state (e.g. got creds but could not join wifi, or a rejected /pairing) -- NOT progress by itself
- solid WHITE    = setup not finished (joined but never got the local POST /complete)
- solid (normal) = fully set up / connected
GET /device returns {"mac","name","fw","status"}: status 0 = fresh/idle, status 2 = seen after a /pairing attempt
(appears to reject further /pairing with 400 until re-reset). PairingEncryptionDto.ap: wifi_ssid sent WHOLE,
wifi_password sent as FIRST HALF (substring(0, len/2)); offsets lets the bulb reconstruct it.

## ⚠️ EARLIER (over-hasty) conclusion — SUPERSEDED by the breakthrough above: AWS IoT Core + device certificates
test2 honeypot (phone on a NAS-controlled AP, full pcap): the WiZ cloud device channel is **AWS IoT
Core over MQTT :8883** (pcap SNI/cert validation hits `*.amazontrust.com`, `*.cloudfront.net`; app uses
DNS-over-HTTPS so dnsmasq saw nothing useful). Registration = the bulb opening an **MQTT/8883** session to
AWS IoT and authenticating with its **own X.509 device certificate fused in firmware**. The app's role is
only to tell the cloud (as the logged-in user) to authorize that device MAC for a home; the *device* then
proves itself with its cert. We can reproduce the app's REST side (guest token, home, blob, the local
`registration`+`/pairing`) but **can never produce the bulb's unique device certificate**, and the app's
cloud TLS is **pinned** (unrooted phone won't trust a user CA either), so the exact authorization call is
not observable without rooting the phone / a Frida pinning bypass. **This is the hard wall: these "pro"
ESP25 bulbs are AWS-IoT-device-cert gated and cannot be brought into no-cloud local control from outside the
firmware.** (Also: the bulb auto-updated 1.33.0 -> 1.38.0 when the app registered it to a home with
`auto_apply_update_enabled`.) `pwd` is confirmed = password second-half, deterministic (2 captured blobs,
different offsets, same pwd) — never the issue; everything up to the cloud registration is reproducible.

## Status
- [x] `/pairing` endpoint + payload captured and documented.
- [x] Full crypto chain decompiled (Blutter); encryption is cloud-side.
- [x] **Guest (`urn:anonymous`) token — no account** — WORKING.
- [x] `ap-encrypt-password` request/response + `pwd=second_half` remapping — WORKING.
- [x] **Self-minted blob provisions a bulb onto Wi-Fi** (no app/account) — CONFIRMED (twice).
- [x] Create guest home (`POST /api/v2/home`) + retrieve the **udp_signing_key** — WORKING.
- [x] Local-command **signing algorithm** reverse-engineered.
- [ ] **BLOCKED (exhausted): bulb never completes cloud-registration into any home we control.**
      Tried and all failed to register the device: (1) replay the app's own genuine captured blob;
      (2) our self-minted blob (full password — the substring is `password.substring(0,2*(len//2))`, i.e.
      full for even-length, so our blob is byte-correct); (3) created our own valid guest home
      (`POST /api/v2/home`) + re-paired with our `hid`; (4) **home-bound** blob (`hid` in the
      `ap-encrypt-password` request) done **fast + live** inside the `ts` freshness window. Every time the
      bulb provisions onto Wi-Fi (lease/ARP) but `export-home-structure` stays empty and the bulb is
      locally dark (no ping/UDP/HTTP). LED decode (per owner): blue=booting, purple=pairing, solid
      white=failed. **Conclusion: the device-registration handshake is firmware-side and requires WiZ's
      real fully-authenticated onboarding; it is NOT reproducible from the decompiled app.** These "pro"
      ESP25 bulbs are therefore unusable with no-cloud local control. Everything UP TO registration (provisioning
      onto Wi-Fi, no app/account) is fully ours and documented above.

## Tooling notes (so this is reproducible without root)
- Pulled the real APK splits from the phone with `adb` (the Aptoide "wiz-v2.apk" was a **fake**
  Unity/ad app — ignore it). Flutter libs are in `split_config.arm64_v8a.apk`.
- Blutter built on Kali WSL with **no sudo**: `cmake`+`ninja` from pip wheels; ICU 78 + zlib
  `.deb`s downloaded via `apt-get download` and `dpkg -x` into `~/opt/sysroot`, wired in with
  `ICU_ROOT`/`CMAKE_PREFIX_PATH`/`CMAKE_LIBRARY_PATH`.

## 2026-12-02 PROJECT 1 BUILT: on-air sniffer to capture a REAL app->bulb pair
The "exhausted / hard wall" conclusion above is inferred from the decompile + ONE fake-bulb trap that only
caught the app's REQUEST. We have never seen a real bulb's side of a successful pair. New rig to get it:

- **Sketch:** `../../wiz_sniffer/wiz_sniffer.ino` (standalone; own folder, standalone). ESP32 in
  promiscuous mode LOCKED to channel 1 (WiZ setup APs are always ch.1, OPEN, so data frames are cleartext).
  Streams every 802.11 frame to serial as a rebuildable pcap, AND live-decodes TCP:80 / UDP:38899 payloads
  on-device so you can read `POST /pairing {...}` in the serial monitor. Builds clean: classic ESP32 53%
  flash, S3 51%.
- **Host:** `wiz_sniff_capture.py <port>` -> writes `wiz_capture_<ts>.pcap` (DLT 105) + echoes the live decode.
  Needs pyserial.
- **What it gets that Project 2 (reFlutter) can't:** the BULB's own HTTP responses and any 2nd local call
  after /pairing. Cloud MITM only sees the phone<->cloud side.
- **Run:** flash ESP32 -> `py python\wiz_reversing\wiz_sniff_capture.py COM<x>` -> reset bulb (blue/purple)
  -> pair with real app -> watch for /pairing -> Ctrl-C -> diff the real body vs pairing_body.local.json.
- **STATUS: ready to flash and capture.** Needs the ESP32 + a resettable bulb + the phone with the WiZ app.

## ✅✅ BREAKTHROUGH 2026-12-03: decrypted a REAL successful registration (on-air + WPA decrypt)
Flashed wiz_sniffer to an ESP32, captured a genuine app->e2a4 pair, and because the `test` router is also on
ch.1 we caught the POST-JOIN home traffic + the WPA 4-way handshake. Decrypted it with the KNOWN test PSK
(`example_wifi_password`/`test`) via tshark. This exposes the registration the app decompile never fully showed:
- **Bulb -> phone UDP :38899 SIGNED `registration`** with an `hmac` (32B = SHA-256) + `sigTs`. Two real
  samples captured. The bulb proves itself with the home's udp_signing_key.
- **Phone -> bulb UDP :38899 `syncPilot`**.
- **Phone -> bulb HTTP `POST /complete` to the bulb's HOME ip (:80)** -> 200. (/complete is a LAN call to the
  joined IP, NOT the SoftAP 192.168.56.1 - worth checking our full_pair.py targets the right IP/timing.)
- **Bulb -> cloud TLS `eu.mqtt.wiz.world`** (AWS-IoT MQTT, sealed).
Artifacts: `decrypted_lan_20261203.md` (full flow + the 2 hmac targets), `pairing_real_test_20261203.json`
(the real /pairing body w/ known plaintext), `verify_udp_hmac.py` (brute-tests the signing recipe vs the real
samples - run it the moment we have home 20000002's udp_signing_key).
PATH TO LOCAL CONTROL: get the home's udp_signing_key (export-home-structure) -> verify_udp_hmac.py
confirms the exact recipe -> the bridge signs setPilot the bulb accepts. The "hard wall" was never a wall; the
registration is a LOCAL signed UDP :38899 handshake + /complete, now fully visible.

## 2026-12-03 KEY CACHE LOCATION found (rooted emulator adb pull)
The WiZ app (`com.wizconnected.wiz2`) caches the home's signing key IN CLEARTEXT in its local sqlite:
- DB: `/data/data/com.wizconnected.wiz2/databases/app_database.db`
- **table `Home`, column `udpSigningKey`** (+ `udpSecurityLevel`); bulb is `Device.macAddress`, home link `Device.homeId`.
Pull it (emulator has root, `adb root` works):
  `adb shell "su 0 cp .../app_database.db /sdcard/" ; adb pull /sdcard/app_database.db`
=> So once the app is LOGGED IN to the home holding the bulb, a plain DB pull yields the key - no cloud call,
no reFlutter needed JUST for the key. (reFlutter still wanted for the bearer token + apEncryptPwd offsets.)
STATUS: ✅ DONE 2026-12-02 eve — logged the app in (fresh FB account) and the DB pull YIELDED A REAL KEY. See next section.
Schema confirms the signing model is per-Home (udpSigningKey), matching the decrypted UDP:38899 registration HMAC.

## ✅✅✅ 2026-12-02 (eve): KEY EXTRACTED LIVE + `offsets` decoded + "200-no-join" REFRAMED
Three things landed together. The upshot: **the crypto was never the problem**, we now hold a real signing
key, and the remaining bug is a post-join detection/sequence gap — not bad Wi-Fi creds.

### 1. The signing key is now IN HAND (not just located)
- Installed the **VANILLA** WiZ app on the rooted emulator and logged in. **Login is Google/Facebook only,
  and it REQUIRES the app's ORIGINAL signature** — a reFlutter'd / re-signed APK gets its social login
  rejected ("spins and breaks"). That killed the whole reFlutter-MITM plan: a re-signed app can't even log
  in, and the key never needs to touch the network anyway. (reFlutter = dead end, documented so nobody
  repeats it.)
- The home is assigned a `udpSigningKey` at **creation**, present with **zero devices** → confirms it's a
  per-Home secret, not device-derived.
- `adb root` → pull `databases/app_database.db` → `SELECT id,udpSigningKey,udpSecurityLevel,region FROM Home;`:
  home **20000004** "My home", region eu, udpSecurityLevel 1 →
  **udpSigningKey = `dddddddddddddddddddddddddddddddd`** (32 hex = 16 bytes / 128-bit). Saved in
  `signing_key.local.json`. (This is a FRESH home's key; the real HMAC samples below are from home 20000002,
  so verify_udp_hmac.py needs EITHER that home's key OR a bulb paired into 20000004 + its own sniffed
  registration — the fully-repeatable route.)

### 2. apEncryptPwd `offsets` = per-call RANDOM matched token (live cloud compare)
Called apEncryptPwd for ssid `test` with three password inputs:
`example_wi`→[8,17] · `example_wifi_password`→[21,8] · `fi_password`→[12,14]. None reproduce any captured value, and
`[21,8]` has first>second with 21>16 (past one AES block). ⇒ `offsets` are **not** a function of the input;
they encode that call's RANDOM padding positions. **You must send `offsets`+`iv`+`enc_*` from the SAME
apEncryptPwd call as a matched set — never hardcode or recompute them.** full_pair.py already does this, so
offsets are NOT our bug.

### 3. /pairing crypto scheme CONFIRMED against known-plaintext ground truth
From `pairing_real_test_20261203.json` (real app→bulb, ssid `test` / pw `example_wifi_password`):
`enc_ssid` = whole SSID encrypted (16B); `enc_pwd` = password FIRST half `example_wi` encrypted (16B);
`pwd` = plaintext SECOND half `fi_password` = `password[len//2:]`; `offsets` = that call's random token [22,36];
`iv` 16B; + `hid`/`env:pro`/`reg:eu`/`ts`. **Our body-builder matches the real app byte-for-field.**

### 4. "200-no-join" REFRAMED — it's post-/pairing, not the Wi-Fi join
The same ground-truth capture shows the bulb **DID join**: the app polled `GET /device` on the SoftAP, the
bulb's `status` climbed **1→5** and it reported its joined-router IP (`192.168.1.50`). The app still flagged
the pair "bugged" → **failure is AFTER the join** (registration/complete), not the join. So full_pair.py's
"bulb never appears" is most likely a **detection/sequence gap**:
- Detect the join the way the app does — keep polling **`GET /device` on the SoftAP (192.168.56.1)** watching
  `status`→5 and reading the new `ip` — instead of UDP-broadcasting `getSystemConfig` (current Phase C, which
  times out).
- Then the signed UDP :38899 `registration` (hmac+sigTs), `syncPilot`, and `POST /complete` to the bulb's
  **JOINED** ip:80 (NOT the SoftAP). (Decompile fork is pinning the exact sequence.)

### 5. HMAC signing recipe (last mile for local control)
Two real `(message, sigTs, hmac)` samples live in `decrypted_lan_20261203.md` (home 20000002).
`verify_udp_hmac.py` brute-tests `hmac = b64(HMAC-SHA256(hexDecode(key), signed_bytes))` over byte-range
permutations. Blocked only on a MATCHED key → get home 20000002's key (log that account into the emulator +
DB pull) OR pair a bulb into home 20000004 and sniff its own registration, then run verify → exact recipe →
the bridge forges signed setPilot the bulb accepts = no-cloud local control.

## ✅✅✅ SOLVED 2026-12-03: local signing recipe cracked + confirmed
RECIPE: hmac = base64(HMAC_SHA256(hexdecode(udp_signing_key), compact_json(payload_object)))
  - payload_object = message's `params` (requests) or `result` (responses); sigTs lives inside it.
  - method/env/hmac NOT signed. key = 32-hex -> 16 bytes. hash sha256. output base64.
CONFIRMED: reproduces 3 real captured registration HMACs from home 20000002 (wiz_sign.py self-test PASS).
KEY SOURCE: WiZ app caches it per-home in cleartext sqlite Home.udpSigningKey (app_database.db); pulled from
  the rooted emulator after login/sync. 3 homes synced; 20000002 "My home" is the one our samples came from.
BONDING GOTCHA: -32600 "Invalid Request" = bulb still bonded to its OLD home (rejects a new home's key). Must
  remove the light from the old home (releases cloud bond) + factory reset before re-homing. -32602 = unsigned.
DELIVERABLES: wiz_sign.py (recipe + set_pilot sender, self-tests), SIGNING_SOLVED.md (full write-up),
  udp_signing_key.local.json (git-ignored key+recipe). -> the bridge can drive pro bulbs with NO cloud.
REMAINING: confirm setPilot `params` shape vs one real toggle capture (recipe identical; only the object differs).
