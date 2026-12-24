# Changelog

## Unreleased

- **Firmware: meter readings recover after a data gap.** The sanity filter rejected any reading more than 10 kWh (5 m³ gas) above the last one, so after a long gap, or a meter swap, every reading was rejected until the tap restarted. A new level is now accepted once it arrives 3 times in a row; a single bad frame still can't get through. Same for the export meter.
- **Firmware: gas kWh total no longer re-initialises.** After a restart, if the first gas reading was slightly old (just below the saved one) or more than 50 m³ above it, the running total was recalculated from scratch as m³ × today's factor. The total could jump, which put false gas use in HA's Energy dashboard. It now only starts once, counts on after a gap, and keeps going if the reading ever goes backwards. After a gap of more than 5 m³, gas power skips the reading that ends it, since that rise covers the whole gap.
- **Firmware: "no value" readings skipped.** Attributes the meter sends as ZCL "invalid" (every bit set, e.g. `FFFFFFFFFFFF`; signed ints at their minimum) are ignored rather than published as ~2.8 × 10¹¹ kWh. A frame left with no attributes because of this isn't reported as a new `-empty` message kind.
- **Firmware: start-up status frame not counted as damaged.** A `0x8000` Status frame at IHD start-up is length + 5 bytes (not + 7) with a valid checksum, so it was counted as a damaged frame. It's now accepted (never for meter data), and `M8000` is in the known list.
- **Firmware: new-message-kind cap.** After 50 different new kinds, every further frame of a new kind was reported again (the cap stopped them being remembered, not reported). It now stops reporting at the cap.
- **Firmware: frames up to 512 bytes.** The UART debug buffer defaulted to 150 bytes, which could split a long frame in two (counted as two damaged frames).
- **tools/decode_log.py:** same length + 5 and "invalid value" handling as the firmware.

## 2026-12-16

- **Firmware: Electricity export meter** (attribute 0x0001) for solar users, by [DougMac (#9)](https://github.com/gaza1994/Geo-Trio-ii-tap/pull/9). **Off by default**: set `export_meter: "true"`.
- **Firmware: endpoint settings.** `elec_ep`, `gas_ep`, `elec_tariff_ep` and `gas_tariff_ep` under `substitutions:` replace the hard-coded endpoint numbers. The defaults are the old values, so nothing changes unless you set them. Meters that report gas on endpoint 2 ([kaymyst, #8](https://github.com/gaza1994/Geo-Trio-ii-tap/pull/8)) just set `gas_ep: "2"`.
- **Firmware: known message.** `E2-C0700-G0B` (a Default Response on the gas tariff endpoint, just an acknowledgement) no longer shows up as a new message kind after every restart.
- **Docs:** endpoint layouts on other meters ([#7](https://github.com/gaza1994/Geo-Trio-ii-tap/issues/7), [#8](https://github.com/gaza1994/Geo-Trio-ii-tap/pull/8)), extra ground points on the 2022 board ([#4](https://github.com/gaza1994/Geo-Trio-ii-tap/issues/4)), and a "From the community" section ([#6](https://github.com/gaza1994/Geo-Trio-ii-tap/issues/6), [DougMac's fork](https://github.com/DougMac/Geo-Trio-ii-tap)).

## 2026-11-09

- **Firmware: decoder fix.** The Smart Energy marker (`01 09`) is now searched for from byte 9, where it always is. Previously the checksum and status bytes could match by coincidence and mis-file a normal reading as a new message kind. Same fix in `tools/decode_log.py`.
- **Firmware: Gas power** (kW) sensor, estimated from how far the gas reading moves between the meter's half-hourly reports. Drops to 0 after 40 minutes with no gas. Use it with `Gas unit rate` for gas cost per hour.
- **Firmware: live electricity power every reading** (~10 s) again, rather than a 30-second average, so it keeps pace with the IHD.
- **Docs: quick-start section** at the top of the README.
- **Docs: solar export confirmed** by [issue #1](https://github.com/gaza1994/Geo-Trio-ii-tap/issues/1): attribute 0x0001, and live power goes negative while exporting.

## 2026-11-07

- First publication.
