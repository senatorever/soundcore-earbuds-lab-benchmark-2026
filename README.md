# Soundcore Liberty 4 NC (`A3947`) vs. Anker Soundcore R50i NC (`A3959H11`) — Open Lab Benchmark (2026)

Open-license (`CC BY 4.0`) retail-unit metrology dataset containing battery discharge runs, charging-case recharge ledgers, USB-C PD negotiation checks, thermal peak readings, caliper dimensions, precision weights, and Bluetooth range tests for:

- [Soundcore Liberty 4 NC](https://cairovolt.com/en/soundcore/audio/soundcore-liberty-4-nc) (`A3947`, GTIN `0194644133986`, Sheet `CV-EB-A3947-001`)
- [Anker Soundcore R50i NC](https://cairovolt.com/en/soundcore/audio/anker-soundcore-r50i-nc) (`A3959H11`, batch `W2544K`, GTIN `0194644197421`, Sheet `CV-EB-A3959H11-001`)

## Key Measured Results (Side-by-Side)

| Metric | Liberty 4 NC (`A3947`) | R50i NC (`A3959H11`) |
|---|---|---|
| Single-bud AAC (50% vol, ANC off) | 9h 42m | 9h 24m |
| Runtime AAC (50% vol, ANC on) | 7h 51m (single bud) | 6h 12m (stereo, first bud off) |
| LDAC runtime (50% vol, ANC off / on) | 8h 06m / 5h 08m | Not supported (AAC/SBC) |
| Total net playback with case (ANC off) | ~47h 20m | 40h 16m net (excl. 2h 51m recharge) |
| 10-min quick charge yield (ANC off) | ~3h 22m | 1h 47m |
| USB-C peak input power | 4.94W (5.02V / 0.98A) | 2.31W (5.03V / 0.46A; PD 5V only) |
| Case full charge (wired / Qi 5W) | 1h 55m / 2h 28m | 2h 28m / N/A |
| Peak case surface temp (IR, eps=0.95) | 31.8C wired / 35.9C Qi | 32.1C (+6.7C above ambient) |
| Weight (L / R / empty case) | 5.18g / 5.21g / 45.2g | 4.42g / 4.46g / 44.80g (53.68g total) |
| Case dimensions (mm) | 62.8 x 49.1 x 28.4 | 56.9 x 49.3 x 29.0 |
| Bluetooth range (indoor / outdoor LOS) | 10.2m / 21.5m (BT 5.3) | 8.2m / 18.4m (BT 5.4) |
| Multipoint handoff | Verified (LDAC off) | 1.4s Pause->Play / 2.1s call / 2.8s return |

## Firmware & Hardware Observations

- On `A3959H11` (Soundcore App 4.0.62, firmware 1.64), mono-bud mode reverts ANC to passive attenuation in under 2 seconds.
- `A3959H11` negotiates USB-PD fixed 5V only and rejects 9V/15V/20V/PPS, QC, and Apple 2.4A profiles.
- Built-in fold-out phone stand on `A3959H11` holds horizontal devices at 65 +/- 1 deg (bulky rugged cases unsupported).

## Dataset Files

- `CairoVolt_Lab_Bench_Data_Liberty4NC_vs_R50iNC.csv` — Flat side-by-side metrology table
- `CairoVolt_Lab_Bench_Data_Liberty4NC_vs_R50iNC.json` — Full structured records including 4-cycle case recharge ledger and instrument list

## External References & License

- [Bluetooth Core Technology Overview](https://www.bluetooth.com/learn-about-bluetooth/tech-overview/)
- [Sony LDAC Specification](https://www.sony.net/Products/LDAC/)
- [RTINGS Soundcore Liberty 4 NC Review](https://www.rtings.com/headphones/reviews/anker/soundcore-liberty-4-nc)
- [Anker Official Product Recalls](https://www.anker.com/product-recalls)
- [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

## Contact

CairoVolt Hardware Testing Lab — Cairo, Egypt | info@cairovolt.com | +20 155 824 5974


## Documentation & Open-Data Archival Mirrors (DOI)

- **Technical Documentation (Read the Docs):** https://soundcore-anc-earbuds-docs.readthedocs.io/en/latest/
- **Harvard Dataverse Replication Archive (DOI):** https://doi.org/10.7910/DVN/ZQ04RV
- **Mendeley Data Repository (Elsevier):** https://data.mendeley.com/datasets/dpcz56bv4k/1
- **Figshare Archival Dataset:** https://figshare.com/articles/dataset/Untitled_Item/35440399
