# 👑 WiZ-Princess

**A research paper and its proof: how WiZ "pro" (ESP25) color bulbs pair, how they're controlled
locally, and a server-authentication flaw in their cloud link — reported responsibly.**

> This repository is **documentation only**. It is the write-up and the evidence, not a toolkit.
> The proof-of-concept scripts and capture firmware are intentionally **not included** — this is a
> paper and its proof, nothing runnable.

---

## What's here

| File | What it is |
|---|---|
| [`docs/Hi my name is Doll.docx`](docs/Hi%20my%20name%20is%20Doll.docx) | **The paper.** The whole story end to end, in plain language, with the full technical breakdown. |
| [`docs/FINDINGS.md`](docs/FINDINGS.md) | Running reverse-engineering notes: the `/pairing` endpoint, the cloud-side encryption, the guest/anonymous provisioning path, and the dead ends. |
| [`docs/SIGNING_SOLVED.md`](docs/SIGNING_SOLVED.md) | The local-control signing recipe (HMAC over the home's `udp_signing_key`), cracked and confirmed against real captured signatures. |
| [`docs/decrypted_lan_20261203.md`](docs/decrypted_lan_20261203.md) | A decrypted on-air capture of a real successful pairing — the post-join registration the app decompile never showed. |
| [`docs/capture_notes_20261203_rehome.md`](docs/capture_notes_20261203_rehome.md) | Capture notes from re-homing a bulb, including the signed `firstBeat` broadcast. |
| [`docs/pairing_real_test_20261203.json`](docs/pairing_real_test_20261203.json) | The real `/pairing` body captured against a known-plaintext test network (ground truth for the crypto). |

Everything that identifies a real device, home, key or network is a **placeholder** on purpose. The
secrets, captures, keys and runnable code live only on the author's own machines and are not published.

---

## The three findings, in one breath

1. **Pairing is reproducible with no app and no account.** A guest (`urn:anonymous`) token mints a home
   and has the cloud encrypt the Wi‑Fi credentials; the bulb is joined over its own SoftAP. The long-standing
   "200 but never joins" bug was a *detection* mistake — you stay on the setup AP and poll `GET /device` for
   `status == 5`, then finish with `POST /complete`.
2. **Local control is fully offline, but signed.** Pro bulbs require an HMAC over the home's
   `udp_signing_key` on every local `setPilot`. That recipe is reverse-engineered and confirmed. Once paired,
   control never touches the cloud.
3. **The cloud link does not authenticate its server (reported).** The bulb connects to
   `eu.mqtt.wiz.world` over TLS but accepts a self-signed certificate from any host answering that name,
   then discloses its MQTT credentials and accepts **unsigned** commands over that channel. See the paper's
   *DNS hijack / fake cloud* section.

---

## Responsible disclosure

Findings 1 and 2 are about controlling **your own bulbs on your own network** — local provisioning and
control of hardware you own.

Finding 3 is a flaw in the vendor's product and is being handled through **coordinated disclosure to
Signify** (WiZ's parent) under internal reference **WIZ-MQTT-2026-001**, before any public release. The
details in this repo are redacted, and **no exploit code is provided**. Please don't use any of this to
interfere with devices or networks that aren't yours.
