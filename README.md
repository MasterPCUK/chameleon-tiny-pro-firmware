# Chameleon Tiny Pro firmware

Firmware for the **Chameleon Tiny Pro** NFC emulator (ATxmega128A4U, hardware RevG), with added
MIFARE Classic detection-logging modes that enable offline reader key recovery from the companion
Android app.

This is a fork of the open-source [RfidResearchGroup / emsec ChameleonMini][upstream] firmware
(proxgrind / RevG branch) by Kasper & Oswald and the RFID Research Group. It is **not** an official
ProxGrind or RRG release. Licensed under **GPL-3.0** (see `LICENSE.txt`); all upstream copyrights
remain with their authors.

## What this fork adds

- **7-byte and 4K detection logging.** Exposes `MF_DETECTION_1K_7B` and `MF_DETECTION_4K_7B` and
  enables detection (nonce/response logging) for the 4K detection configs, so a reader's Crypto1
  authentication can be captured for 1K/4K and 4- or 7-byte-UID cards.
- **7-byte block 0 honours `SAKMODE`** (SAK at byte 7, ATQA at bytes 8-9), and `SAKMODE` is allowed
  on 7-byte Classic and the detection configs.
- New configuration IDs are **appended**, so existing EEPROM/slot IDs stay stable across an update.

These modes feed the companion app's fully-offline MIFARE Classic key recovery (mfkey32). See the
app: **[Tiny Pro Studio](https://github.com/MasterPCUK/tiny-pro-studio-android)**.

## Prebuilt binary

`Firmware/Chameleon-Mini/Chameleon-RevG.hex` is a prebuilt image of this source for RevG hardware.
Flash it with the Atmel DFU bootloader (`Firmware/Atmel DFU Bootloader/`) or your usual Chameleon
upgrade tool. Flashing firmware is at your own risk.

## Building

Requires `avr-gcc` / `avr-libc` and `make`:

```sh
cd Firmware/Chameleon-Mini
make            # produces Chameleon-RevG.hex / .bin / .elf / .eep
```

The enabled features and target are set in `Firmware/Chameleon-Mini/Makefile` (`SETTINGS`).

## Responsible use

Detection logging and key recovery are for readers and cards **you own or are explicitly authorised
to test**. You are responsible for complying with the law where you use this.

[upstream]: https://github.com/RfidResearchGroup/ChameleonMini
