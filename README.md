# Grouper + Trouper (original repository)

The first, combined repository for SHaRC's [SSCS Chipathon 2026](https://github.com/sscs-ose/sscs-chipathon-2026) work in GF180MCU: a LoRa system-on-chip ("Grouper") and a LoRa MIMO signal-processing engine ("Trouper").

**Active work has moved** to one repository per chip:

- [chipathon-2026-grouper](https://github.com/Sheffield-Chip-Design-Team/chipathon-2026-grouper): the Grouper system-on-chip
- [chipathon-2026-trouper](https://github.com/Sheffield-Chip-Design-Team/chipathon-2026-trouper): the Trouper LoRa MIMO signal-processing chip

## What is in this repository

Everything is under [`lora-mimo/`](lora-mimo):

- `planning/`: design notes, including the system architecture, register map, pinout and test plan
- `rtl-test/`: early blocks and their trial runs through the layout flow
- `fpga-emul/`: FPGA emulation of the signal-processing path
- `ip/`: third-party IP, which keeps its own licences

## Licence

Apache 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE). Third-party material under `lora-mimo/ip/` stays under its own licence.

---

Part of **[SHaRC](https://sheffield-chip-design-team.github.io/SHaRC/)**, the University of Sheffield's student-led chip design group.
