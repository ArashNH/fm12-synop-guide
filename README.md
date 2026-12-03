<div align="right">

[نسخه فارسی (Persian Version)](README.fa.md)

</div>

# SYNOP Decoder (`SYNOP_Decoder`)

📄 **[Read the Live Interactive Manual on Google Docs](https://docs.google.com/document/d/1ghU9mzurHIcV3qpGyOvh_v8l3A0huoVObKOHspXxi3Y/edit?usp=drive_link)**

An interactive, Persian-language operational manual and reference guide for decoding surface synoptic weather reports (**FM 12 SYNOP**). Built around a comprehensive real-world **06:00 UTC (`SYNOP 06`)** observation from **Rasht Airport (Station 40719)** as its primary foundation, this guide decodes every standard code group in full and covers **only the specific group differences and additions** for all other synoptic hours (`00`, `03`, `09`, `12`, `15`, `18`, and `21` UTC), complete with bidirectional hyperlinked navigation and citations to national and WMO standards.

---

## 📥 Available Formats

You can read the guide directly via Google Docs (recommended for instant bookmark jumping) or download the static exports from this repository or the [Releases](../../releases) page:

| Format | File | Best For |
| :--- | :--- | :--- |
| **Google Docs (Live)** | [Open Online](https://docs.google.com/document/d/1ghU9mzurHIcV3qpGyOvh_v8l3A0huoVObKOHspXxi3Y/edit?usp=drive_link) | Interactive bookmark jumping, latest updates, and linked reference tables |
| **PDF** | `SYNOP_Decoder.pdf` | Offline field reference, printing, and preserving layout/hyperlinks |
| **Microsoft Word** | `SYNOP_Decoder.docx` | Local editing, institutional adaptation, and offline annotation |
| **EPUB** | `SYNOP_Decoder.epub` | E-readers and mobile reading |

---

## 🔍 Structure & What’s Inside

Rather than presenting isolated code tables, this manual uses **real SYNOP messages** as interactive entry points. Clicking any group in the sample report jumps directly to its decoding rules, edge cases, and validation checks:

* **Core Foundation — `SYNOP 06` (06:00 UTC Full Breakdown):**
  * **Section 1 (Global & Regional Surface Data):** Message headers (`AAXX`/`BBXX`), station identifiers (`IIiii`), visibility & cloud base (`IRIXhVV`), wind (`NddFF` & `00fff` > 99 kt), dry-bulb/dew-point temperatures, station & sea-level pressure (`QFE`/`QFF`), 3-hour pressure tendency, precipitation (`6RRRTR`), present/past weather (`wwW1W2`), and cloud genera (`8NhCLCMCH`).
  * **Section 3 (Regional Exchange — `333`):** Ground state and grass minimum temperature (`3ESnTgTg`), snow depth (`4E'SSS`), 24-hour evaporation/evapotranspiration (`5EEEiE`), 24-hour precipitation (`7R24R24R24R24`), significant cloud layers (`8NsChshs`), and fresh snowfall (`90767 931ss`).
  * **Section 4 (Mountain Stations — `444`):** Clouds with bases below station level (`C'H'H'N'Ct`).
  * **Section 5 (National Iran Exchange — `555`):** Wet-bulb temperature (`1SnTwTwTw`) and relative humidity (`29UUU`).
* **Hour-Specific Deltas (`00`, `03`, `09`, `12`, `15`, `18`, `21` UTC):** To avoid repetition, non-06Z hours document only the groups unique to those observation times:
  * **`03` UTC:** 24-hour minimum temperature (`2SnT2T2T2`) and multi-depth soil temperatures (`66666`, 5–100 cm).
  * **`09` UTC:** Multi-depth soil temperatures (`66666`) and volumetric soil moisture (`77777`, 5–100 cm).
  * **`15` UTC:** 24-hour maximum temperature (`1SnTxTxTx`) and multi-depth soil temperatures (`66666`).
  * **`18` UTC:** 24-hour sunshine duration (`55sss`) and global solar radiation (`J5F24F24F24F24`).
  * **`21` UTC:** 24-hour maximum wind (`3ddff`) and wind gusts (`4dgdgfgfg`).
* **Operational QA/QC Examples:** Side-by-side comparisons of valid vs. invalid SYNOP encodings (e.g., mandatory slash padding `1//// 29///` when Section `555` is opened, and strict depth ordering under `77777`).

---

## 📚 References & Standards

* **Iran Meteorological Organization (IRIMO):** *Manual on Codes and Surface Observation Methods (SYNOP)* — Approved Draft 1400 SH (*مجموعه دستورالعمل کدها و روش‌های دیدبانی سطح زمین (سینوپ)، پیش‌نویس ۱۴۰۰*).
* **World Meteorological Organization (WMO):** *Manual on Codes* (WMO-No. 306, Volume I.1, FM 12 SYNOP).
* **Sample Observation Data:** Historical SYNOP archive for Station `40719` (Rasht) via [Ogimet](http://www.ogimet.com/).

---

## 📄 License

This project is licensed under the **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)** license—free to use, share, and adapt for operational meteorology, training, and academic study with attribution.
