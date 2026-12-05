# DECRYPTED successful-registration LAN capture (2026-12-03)

Captured on-air by `wiz_sniffer` (ESP32 ch.1 promiscuous, MAC-filtered to the bbcc bulb), then WPA2-decrypted
with tshark using the KNOWN `test` network passphrase. First time we've seen the post-join registration.

- **pcap:** `wiz_capture_20261202_163917.pcap`  (keep it; re-decrypt anytime with the key below)
- **decrypt:** `tshark -r <pcap> -o wlan.enable_decryption:TRUE` with WIRESHARK_CONFIG_DIR/80211_keys =
  `"wpa-pwd","example_wifi_password:test"`  (SSID `test`, PSK `example_wifi_password`)
- Worked because the `test` router is ALSO on channel 1, so our ch.1 monitor caught the home-side frames,
  and we captured the WPA 4-way handshake (7 EAPOL frames) needed to derive the session keys.
- IPs this round: bulb = `192.168.1.50`, phone/app = `192.168.1.60`. Bulb MAC `9877d5aabbcc`.

## The previously-invisible successful flow (home network, post-join)
1. Bulb associates to `test` (WPA2) and completes DHCP -> `192.168.1.50`.
2. **Bulb -> phone, UDP :38899, SIGNED `registration`** (the bulb proving itself with the home key):
   ```json
   {"method":"registration","env":"pro","result":{"mac":"9877d5aabbcc","success":true,"sigTs":1796258777},"hmac":"euiy5fIHgYVdgxIt9GOW8QI9lwmq7fSuElP/2rjVbiw="}
   {"method":"registration","env":"pro","result":{"mac":"9877d5aabbcc","success":true,"sigTs":1796258787},"hmac":"pGrXULCGFOi/ZjHGSK3uViHrO5CWYOU+VMOSvc1tstU="}
   ```
3. **Phone -> bulb, UDP :38899 `syncPilot`** `{"method":"syncPilot","result":{"mac":"001122334455"}}` (001122334455 = app/phone id).
4. **Phone -> bulb, HTTP `POST /complete`** to the bulb's HOME ip `192.168.1.50:80` -> bulb `200`.
   (NOTE: /complete is a LAN call to the joined IP, NOT to the SoftAP 192.168.56.1.)
5. Bulb -> cloud TLS to **`eu.mqtt.wiz.world`** (AWS-IoT MQTT, sealed).

## Why it matters for local control
- The UDP :38899 JSON is PLAINTEXT, only HMAC-SIGNED. We now have real `(message, sigTs, hmac)` samples.
- Reverse the signing: candidate per FINDINGS is `hmac = base64(HMAC-SHA256(hexDecode(udp_signing_key), utf8(jsonEncode(message))))`.
  We can CONFIRM the exact signed-byte range + hash the instant we have this home's `udp_signing_key`
  (home `hid=20000002`, via `GET /api/v2/home/<hid>/export-home-structure` with that home's token).
- With the key confirmed, the bridge can FORGE signed setPilot/setState the bulb accepts = no-cloud local control.

## HMAC verification targets (plug in the key, must reproduce these)
- msg `{"method":"registration","env":"pro","result":{"mac":"9877d5aabbcc","success":true,"sigTs":1796258777}}`
  -> hmac `euiy5fIHgYVdgxIt9GOW8QI9lwmq7fSuElP/2rjVbiw=`
- msg `{"method":"registration","env":"pro","result":{"mac":"9877d5aabbcc","success":true,"sigTs":1796258787}}`
  -> hmac `pGrXULCGFOi/ZjHGSK3uViHrO5CWYOU+VMOSvc1tstU=`
  (exact signed bytes TBD: whole frame vs result-only vs with/without the hmac field removed — test permutations.)
