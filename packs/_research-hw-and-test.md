# Working note: hardware buy list and micro-channel test facts

Working note for the coordinator, to fold into pack 06 and SUMMARY. All sources accessed 2026-12-05 unless stated otherwise. "(inference)" marks my reasoning, not a sourced fact.

## Part 1: Buy list facts

Reference MCU facts:
- **ESP32-S3:** 240 MHz dual-core LX7, 512 KB SRAM, octal PSRAM supported ([Espressif](https://www.espressif.com/en/products/socs/esp32-s3), 2026-12-05).
- **nRF52840:** 64 MHz Cortex-M4F, 1 MB flash, 256 KB RAM, on-chip CryptoCell ([Nordic](https://www.nordicsemi.com/Products/nRF52840), 2026-12-05).
- **RP2040:** 133 MHz, 264 KB SRAM ([Raspberry Pi](https://www.raspberrypi.com/products/rp2040/specifications/), 2026-12-05).
- **SX1262:** up to +22 dBm, 118 mA at +22 dBm ([SX1261/2 datasheet, SparkFun mirror](https://cdn.sparkfun.com/assets/6/b/5/1/4/SX1262_datasheet.pdf), 2026-12-05).

All boards below appear on Meshtastic's device list ([meshtastic.org/docs/hardware/devices](https://meshtastic.org/docs/hardware/devices/), 2026-12-05). That page does not show a support tier for any of them.

| Board | MCU / clock | SRAM / PSRAM / flash | Radio, max TX | US price seen (2026-12-05) | USB serial | Antenna / battery |
|---|---|---|---|---|---|---|
| Heltec WiFi LoRa 32 V3 | ESP32-S3FN8, 240 MHz | 512 KB / **no PSRAM** / 8 MB | SX1262, 21±1 dBm | $17.90–19.90 [heltec.org](https://heltec.org/project/wifi-lora-32-v3/) | CP2102 bridge, USB-C | IPEX1.0; SH1.25-2 battery |
| Heltec WiFi LoRa 32 V4 | ESP32-S3R8 per vendor page; Meshtastic docs say base V4 is **ESP32-S3R2**, and V4-R8 (8 MB PSRAM / 16 MB flash) is a separate firmware target that needs ≥2.7.25 | 512 KB / 2 or 8 MB / 16 MB | SX1262 + PA, 28 dBm (high-power version) | $19.90–26.90 [heltec.org](https://heltec.org/project/wifi-lora-32-v4/); [Meshtastic V4 page](https://meshtastic.org/docs/hardware/devices/heltec-automation/lora32/?heltec=v4) | USB-C | IPEX1.0; 1.25-2 battery and solar |
| LilyGO T-Beam Supreme (M) (the ESP32-S3 T-Beam) | ESP32-S3FN8 | 512 KB / 8 MB / 8 MB | SX1262 | $53.97 (L76K GPS) at [Rokland](https://store.rokland.com/products/lilygo-t-beam-supreme-esp32-s3-lora-development-board-sx1262-915mhz-gps-l76k-or-u-blox); lilygo.cc returned 429 | USB-C | **SMA female**; 18650 holder (inference: not re-verified) |
| RAK WisBlock Meshtastic Starter Kit (RAK19007 + RAK4631) | nRF52840, 64 MHz | 256 KB / none / 1 MB | SX1262, 22 dBm, TCXO ([RAK docs](https://docs.rakwireless.com/product-categories/wisblock/rak4631/datasheet/)) | $29.99 (900 MHz, no OLED); $30.99 with OLED ([RAK store](https://store.rakwireless.com/products/wisblock-meshtastic-starter-kit)) | native USB CDC (inference) | IPEX + 2 dBi rubber antenna in kit; JST battery (inference) |
| Seeed SenseCAP T1000-E | nRF52840 | 256 KB / – / 1 MB (from MCU) | **LR1110**, not SX1262 | $39.90 [Seeed](https://www.seeedstudio.com/SenseCAP-Card-Tracker-T1000-E-for-Meshtastic-p-5913.html) | 4-pin magnetic pogo cable; supports serial logging and the API | internal antenna only; 700 mAh |
| Seeed XIAO ESP32S3 + Wio-SX1262 kit | ESP32-S3R8, 240 MHz | 512 KB / 8 MB (inference from the "R8" part number) / 8 MB (inference) | SX1262 (Wio module), TX power not stated | $10.90 [Seeed](https://www.seeedstudio.com/Wio-SX1262-with-XIAO-ESP32S3-p-5982.html) | native USB-C | U.FL/IPEX, LoRa antenna included; battery pads, 100 mA charge |
| Seeed XIAO nRF52840 + Wio-SX1262 kit | nRF52840, 64 MHz | 256 KB / – / 1 MB | SX1262 (same Wio module) | $13.49 [Seeed](https://www.seeedstudio.com/XIAO-nRF52840-Wio-SX1262-Kit-for-Meshtastic-p-6400.html) | native USB-C | LoRa antenna included; 4.2 V battery input |
| B&Q Station G2 | ESP32-S3 | – / 8 MB / 16 MB | SX1262 + PA, "up to 35 dBm (P1dB)" | **Discontinued.** G3 is $139 ([bqvoy store](https://store.bqvoy.com/product/meshtastic-mesh-device-station-edition/)) | USB-C PD | SMA; 9–19 V DC |
| LilyGO T-Echo | nRF52840 | vendor lists "FLASH 2MB, RAM 2MB" (see Weak evidence) | SX1262 | $44.61 (915 MHz) [lilygo.cc](https://lilygo.cc/products/t-echo-lilygo) (Shopify JSON) | USB-C | IPEX (inference); 850 mAh, e-paper, L76K GPS |
| RAK11310 | RP2040, 133 MHz | 264 KB / – / external | SX1262 | $9.95 module only, needs a RAK19007 base ([RAK store](https://store.rakwireless.com/products/rak11310-wisblock-lpwan-module)) | native USB | as RAK4631 |
| Heltec Mesh Node T114 | nRF52840 | 256 KB / – / 1 MB | SX1262, 21±1 dBm | $17.90–33.70 [heltec.org](https://heltec.org/project/mesh-node-t114/) | USB-C | IPEX1.0; 2×1.25 battery |

US power limit context: FCC 47 CFR 15.247(b)(3) allows 1 W conducted with up to 6 dBi antenna gain ([eCFR](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-A/part-15/subpart-C/subject-group-ECFR2f2e5828339709e/section-15.247), 2026-12-05; I did not re-read the section text this session). The Meshtastic `tx_power` field goes from 0 to 36 dBm, and 0 means "highest level legal for the region" ([config.proto](https://github.com/meshtastic/protobufs/blob/master/meshtastic/config.proto), 2026-12-05).

### Recommendation: three boards for the 3-node test bed

Recommended set (about $35 total): **2× Seeed XIAO ESP32S3 + Wio-SX1262 kit ($10.90 each)** plus **1× Seeed XIAO nRF52840 + Wio-SX1262 kit ($13.49)**, all from Seeed (links in the table).

1. **Same radio on all three nodes.** All three use the same Wio-SX1262 module and the same antenna. The A–B–C measurements then differ only by path and MCU, not by front end. This rules out the Heltec V4 and Station G2: their PAs/FEMs at 28–35 dBm would confound the SNR/RSSI comparison (inference).
2. **Covers both PQC targets.** The ESP32-S3R8 has 8 MB PSRAM, which gives headroom for ML-KEM-1024, ML-DSA-87, P-384 and large signature buffers. The nRF52840 (256 KB RAM, 1 MB flash) is the constrained target that any CNSA 2.0 port must fit on. Two ESP32-S3 nodes also let the two endpoints run the heavier crypto while the nRF52840 relays. Store & Forward and MQTT JSON logging work only on ESP32 (see Part 2).
3. **Cost and replacement.** A blown board costs about $11.

Higher-quality alternative (about $138): **2× LilyGO T-Beam Supreme ($53.97, Rokland)** plus **1× RAK WisBlock starter kit ($29.99)**. Advantages: SMA connectors on the T-Beams make attenuator benches easy, GPS supports field range tests, and the RAK4631 is the most common nRF52840 Meshtastic platform with a TCXO. Trade-off: two different radio layouts (inference: small calibration offset). The T1000-E is excluded because it uses an LR1110 radio and has an internal antenna only.

Accessories:
- U.FL/IPEX-to-SMA pigtails, one per node.
- 915 MHz SMA antennas (all same model).
- SMA inline attenuators for the bench: 30 dB 2 W DC–6 GHz, e.g. L-com LCAT1000-30 at $57.99 ([l-com](https://www.l-com.com/coaxial-2w-30db-rf-fixed-attenuator-sma-male-to-sma-female-passivated-stainless-steel-body-up-to-6-ghz)) or Mini-Circuits VAT-30W2+ (£28.04 at [DigiKey UK](https://www.digikey.co.uk/en/products/detail/mini-circuits/VAT-30W2-/20526783), 18-week lead time). Mini-Circuits VAT-20W2+ and VAT-6W2+ ([DigiKey](https://www.digikey.com/en/products/detail/mini-circuits/VAT-6W2/20526689)) can be stacked to reach any path loss.
- 50 Ω SMA terminators.
- Optionally a shielded box. Without one, a conducted bench still leaks through the PCB (inference).
- At 22 dBm, the stack needs about 120–150 dB of total loss to reach the SF11 limits. That range is consistent with the 110–180 dB attenuator cascade used in [arXiv 2605.17063](https://arxiv.org/abs/2605.17063) (2026-12-05).

## Part 2: Test facts for the micro channel on stock firmware

**Per-packet metadata available to a client** ([mesh.proto](https://github.com/meshtastic/protobufs/blob/master/meshtastic/mesh.proto), 2026-12-05):
- `MeshPacket` fields:
  - `channel`
  - `rx_time` (optional fixed32)
  - `rx_snr` (float, "*Never* sent over the radio links")
  - `hop_limit`
  - `want_ack`
  - `priority`
  - `rx_rssi` (optional int32)
  - `via_mqtt`
  - `hop_start` ("difference between hop_start and hop_limit gives how many hops it traveled"; trustworthy only on firmware 2.5.0 and later)
  - `pki_encrypted`
  - `next_hop` and `relay_node` (last byte of the node number only)
  - `transport_mechanism`
- `Priority` values: UNSET 0, MIN 1, BACKGROUND 10, DEFAULT 64, RELIABLE 70, RESPONSE 80, HIGH 100, ALERT 110, ACK 120, MAX 127. The proto says priority is "internal - not sent over the air". It orders the local TX queue and **cannot carry bits**.
- **User-settable payload**, in `Data`:
  - `portnum`
  - `payload` (bytes; max 233 per `DATA_PAYLOAD_LEN`, per [mesh.options](https://github.com/meshtastic/protobufs/blob/master/meshtastic/mesh.options))
  - `want_response`
  - `request_id`
  - `reply_id`
  - `emoji` (fixed32)
  - `bitfield`: bit 0 ok_to_mqtt, bit 1 want_response, bit 2 is_automation. These bits are reserved and should not be used for experiment bits.
- `PRIVATE_APP = 256`, and the maximum portnum is 511 ([portnums.proto](https://github.com/meshtastic/protobufs/blob/master/meshtastic/portnums.proto)).

**On-air header** ([mesh-algo](https://meshtastic.org/docs/overview/mesh-algo/), 2026-12-05): 16 unencrypted bytes:
- dest (4 bytes)
- sender (4 bytes)
- packet ID (4 bytes)
- flags: hop limit in bits 0–2, WantAck, ViaMQTT, hop start in bits 5–7
- channel hash
- next-hop
- relay node

"Only the SubPacket is encrypted."

**LoRa CRC drops corrupted packets before the client sees them.** The firmware calls `lora.setCRC(RADIOLIB_SX126X_LORA_CRC_ON)`. On a readData error it logs `"Ignore received packet due to error=%d (maybe id=... rxSNR=%g rxRSSI=%i nextHop relay)"` and increments `rxBad`. Only good packets go upward ([SX126xInterface.cpp](https://github.com/meshtastic/firmware/blob/master/src/mesh/SX126xInterface.cpp), [RadioLibInterface.cpp](https://github.com/meshtastic/firmware/blob/master/src/mesh/RadioLibInterface.cpp), 2026-12-05). Consequences:
- On stock firmware a packet's bits arrive either all intact or not at all. "Bit survival" reduces to packet survival (inference).
- In-packet redundancy cannot be observed. Redundancy has to be measured across packets: repetition, interleaving the control bits over N consecutive packets, or duplicate copies on different portnums or channels.
- The serial debug log still records the SNR/RSSI of failed packets, which gives the loss side of the SNR curve.
- `LocalStats` telemetry has counters `num_packets_rx_bad`, `num_rx_dupe`, `num_tx_relay`, `num_tx_relay_canceled` and `num_tx_dropped` ([telemetry.proto](https://github.com/meshtastic/protobufs/blob/master/meshtastic/telemetry.proto)).

**Sending and logging:**
- Python `sendData(data, destinationId=BROADCAST, portNum=PRIVATE_APP (default), wantAck, wantResponse, channelIndex, hopLimit, pkiEncrypted, priority=RELIABLE, replyId)`. Receive by subscribing to `meshtastic.receive`. CLI flags: `--listen`, `--seriallog`, `--debug`, `--traceroute`, `--set`, `--ch-set` ([mesh_interface.py](https://github.com/meshtastic/python/blob/master/meshtastic/mesh_interface.py), [\_\_main\_\_.py](https://github.com/meshtastic/python/blob/master/meshtastic/__main__.py); [python docs](https://meshtastic.org/docs/development/python/library/), 2026-12-05).
- Retransmissions bias loss figures. A reliable broadcast is sent at most 3 times and a reliable DM at most 5 times ([mesh-algo](https://meshtastic.org/docs/overview/mesh-algo/)), so set `wantAck=False` for raw PDR (inference).
- **Traceroute:** reports SNR for each link in both directions (return path since 2.5), in 0.25 dB steps "as measured by the reporting node on its incoming link". Up to 8 hops per direction. The sender is limited to one traceroute per 30 s ([traceroute docs](https://meshtastic.org/docs/configuration/module/traceroute/); `RouteDiscovery.snr_towards/snr_back` in mesh.proto).
- **Per-hop SNR on ordinary packets:** a normal packet's `rx_snr`/`rx_rssi` describe only the last hop (inference from "set during reception"). Only traceroute gives per-hop SNR.
- **Range Test:** sends sequential packets at a configurable interval (30 s recommended for LongFast) and turns itself off after 8 h. It can save `rangetest.csv` to flash on **ESP32 only** (`clear_on_reboot` since 2.7.11) ([range test docs](https://meshtastic.org/docs/configuration/module/range-test/)).
- **Store & Forward:** server role needs ESP32 + PSRAM. It is not a logging tool ([S&F docs](https://meshtastic.org/docs/configuration/module/store-and-forward-module/)).
- **MQTT JSON:** includes `rssi`, `snr`, `hops_away`, `hop_start` and `channel` ([MeshPacketSerializer.cpp](https://github.com/meshtastic/firmware/blob/master/src/serialization/MeshPacketSerializer.cpp)). "JSON is not supported on the nRF52 platform" ([MQTT docs](https://meshtastic.org/docs/software/integrations/mqtt/)).

**Controls on stock firmware** ([config.proto](https://github.com/meshtastic/protobufs/blob/master/meshtastic/config.proto)):
- `modem_preset`, or `use_preset=false` with custom `bandwidth`, `spread_factor` and `coding_rate`.
- `hop_limit`: 0–7, default 3.
- `tx_power`: dBm.
- `tx_enabled`.
- Role `CLIENT_MUTE`: "does not forward packets from other devices".
- `rebroadcast_mode` NONE: allowed only for sensor/tracker roles.
- `ignore_incoming`: a list of node numbers whose packets are dropped. This can **force a strict A–B–C line on a bench**, because A ignores C and C ignores A (inference about the use; the field is sourced).
- `ignore_mqtt`.
- `override_frequency`.
- Managed flooding: the rebroadcast contention window depends on SNR, and a node cancels its rebroadcast if it hears another relay first ([mesh-algo](https://meshtastic.org/docs/overview/mesh-algo/)).

**Presets** ([radio settings](https://meshtastic.org/docs/overview/radio-settings/)):
- LongFast: SF11, 250 kHz, CR 4/5, 1.07 kbps, 153 dB link budget.
- LongModerate: SF11, 125 kHz, 4/8, 156 dB.
- MediumFast: SF9, 250 kHz, 148 dB.
- ShortFast: SF7, 250 kHz, 143 dB.
- Budgets assume 22 dBm and a 0 dBi antenna.
- LongSlow and VeryLongSlow are deprecated.

**SX1262 limits** (datasheet above):
- Typical demodulator SNR floor: SF5 −2.5, SF6 −5, SF7 −7.5, SF8 −10, SF9 −12.5, SF10 −15, SF11 −17.5, SF12 −20 dB.
- Sensitivity at 125 kHz: SF7 −124 dBm, SF12 −137 dBm.
- Sensitivity at 250 kHz: SF7 −121 dBm, SF12 −134 dBm.
- Sensitivity at 500 kHz: SF7 −117 dBm, SF12 −129 dBm. All with RX boosted gain.

**Published measurements:**
- [arXiv 2605.17063](https://arxiv.org/abs/2605.17063) (Hernandez Ortiz et al., May 2026, 915 MHz, Colombia):
  - Guided-link attenuator cascade, all 8 presets × 3 powers (42 datasets).
  - Performance falls into tiers by SF. SF7–8 fails at 110–120 dB, SF9–10 holds to 135–150 dB, and Long Slow reaches 180 dB.
  - Demodulation down to −18 dB SNR at SF12, with an abrupt cliff within 2–4 dB of the limit.
  - Reports a firmware-level LongModerate anomaly.
  - It is single-link, not multi-hop.
- I found no peer-reviewed Meshtastic PDR-vs-hops measurement. MeshRoute ([clemenssimon.github.io/MeshRoute](https://clemenssimon.github.io/MeshRoute/)) is a self-published simulation. Durand & Booysen 2025 ([PMC11902654](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11902654/)) is an ns-3 study of a generic LoRa mesh, not Meshtastic.

**PHY-level extra bits (context only):**
- **CloakLoRa** (Hou & Zheng, ICNP 2020 / ToN 2023): hides covert bits in chirp **amplitude**, which LoRa demodulation ignores. Needs an SDR receiver; about 250 m range ([PDF](https://www4.comp.polyu.edu.hk/~csyqzheng/papers/CloakLoRa-ICNP20.pdf)).
- **[arXiv 2609.23319](https://arxiv.org/pdf/2609.23319):** hides 120 bits in the preamble. According to search-result summaries, it cites CloakLoRa at about 30 bits per packet.
- **[arXiv 2604.06033](https://arxiv.org/abs/2604.06033)** (Huang & Lahoud, 2026): chirp-layered superposition, adding a BPSK layer on a high-SF chirp over a low-SF LoRa signal while keeping legacy receivers working.
- None of these can be done on SX1262 hardware with stock firmware. All need SDR or custom TX (inference).

## Weak evidence

- **Heltec V4 memory:** the vendor page says ESP32-S3R8 / 8 MB PSRAM / 16 MB flash. The Meshtastic page says base V4 is ESP32-S3R2 and V4-R8 is a separate variant. Confirm which SKU the $19.90–26.90 range is before buying.
- **T-Echo:** "RAM 2MB" on lilygo.cc is implausible for the nRF52840 (256 KB). It probably refers to external QSPI flash.
- **XIAO ESP32S3 kit:** PSRAM/flash sizes are inferred from the ESP32-S3R8 part number. The Wio-SX1262 TX power and TCXO were not confirmed because the datasheet fetch failed.
- **Pages that would not load:** lilygo.cc T-Beam Supreme and the RAK HTML pages returned HTTP 429. Prices came from Shopify product JSON or Rokland.
- **Not verified:** the 18650 holder, the RAK19007 battery connector, and the T-Echo antenna connector.
- **Station G2:** discontinued. The G2 specs come from the comparison table on the G3 store page.
- **FCC 15.247 limits:** not re-read this session.
- **Prices:** all prices are single-day observations (2026-12-05) and exclude shipping and tax. The DigiKey attenuator price is in GBP.
- **Protobuf copy:** the protobuf/firmware master fetched on 2026-12-05 has fields (`transport_mechanism`, `Data.bitfield` bit 2, `clear_on_reboot`) that may be newer than whatever firmware gets flashed. Pin a firmware release and re-check its protos.
