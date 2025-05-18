# CardScanner Roadmap and Feature Plan

This page documents potential improvements, feature proposals, and a high-level roadmap for the CardScanner project.

---

## 🌟 Current Features

* OCR capture region selector with multiple attribute support
* Uses Tesseract to extract text from scanned images
* First attribute used as output filename (auto-sanitized)
* Outputs results in a clean, portable CSV file
* Appends eBay pricing data using:

  * Median of recent sold listings
  * Last sold (filtered to avoid outliers)
* All settings are saved locally in a config file
* Full offline scanning workflow (except for price lookups)
* No Excel dependency, pure CSV
* Simple portable `.exe` for Windows via PyInstaller

---

## 🌍 Proposed Improvements

### 🔹 High Priority

* **Fuzzy Matching for Card Names**

  * Integrate RapidFuzz to autocorrect OCR output against known card lists
  * Support Pokémon, MTG, Yu-Gi-Oh checklists

### 🔹 Medium Priority

* **Retry or Manual Correction for Failed OCR**

  * Detect empty/garbled output and offer retry or user edit

* **Scan All Folders Mode**

  * Recursively scan subfolders; treat each as a batch

### 🔹 Medium-Low Priority

* **Real-Time Preview in Region Selector**

  * Display live OCR result for selected box with toggle filters

* **Additional Metadata Fields**

  * Let users define templates with fields like Set, Number, etc.

### 🔹 Low Priority

* **Export Formats: JSON or XLSX**

  * Optional export to JSON or Excel for advanced users

* **Windows Code Signing**

  * Digitally sign the `.exe` to avoid SmartScreen warnings

---

## 🌊 Roadmap

### Phase 1: Accuracy and Corrections

* [ ] Add fuzzy matching using RapidFuzz
* [ ] Add retry/manual correction for OCR failures

### Phase 2: Batch and Metadata Improvements

* [ ] Implement recursive folder scanning
* [ ] Add support for reusable templates with field names

### Phase 3: Visual + UX Improvements

* [ ] Show OCR preview in region selector
* [ ] Add toggles for preprocessing (grayscale, sharpen, threshold)
* [ ] Improve keyboard navigation and focus handling

### Phase 4: Export Options and Platform Readiness

* [ ] Add JSON and Excel output support
* [ ] Add basic `.exe` code signing (optional)

---

## 🚀 Contribution Ideas

* Create card database scrapers to provide checklists for fuzzy match
* Build new price providers (TCGPlayer, CardKingdom)
* Improve image preprocessing pipeline for better OCR accuracy
* Add unit tests for core OCR/price logic

---

## 📅 Last Updated

May 2025

---

Want to propose a feature or fix a bug? Open an issue or submit a PR on [GitHub](https://github.com/jmtrafny/card-scanner).
