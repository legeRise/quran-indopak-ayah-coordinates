<h1 align="center">QURAN INDOPAK AYAH COORDINATES</h1>

---

## Note

An earlier rendering-based approach using programmatically generated IndoPak Quran pages is available here:

👉 https://github.com/legeRise/quran-hd-with-ayah-coordinates

That repository focused on generating highly consistent rendered Quran pages and ayah coordinate mappings using structured IndoPak layout assets.

This newer repository was created after noticing that many readers and hifz students preferred the visual familiarity of authentic scanned Mushaf pages over rendered pages.

---

## About

This repository provides manually verified ayah coordinate and bounding box annotations for the complete 16-line IndoPak / Taj Company Mushaf.

The project was created while building Quran applications that required accurate ayah interaction, highlighting, and synchronization while preserving the familiar appearance of the printed IndoPak Mushaf commonly used across Pakistan, India, and surrounding regions.

Instead of dynamically rendering Quran text, this dataset uses authentic scanned Mushaf page assets together with manually annotated ayah coordinate mappings.

The result is an interaction-ready dataset intended to help developers, researchers, and educators working with IndoPak Quran layouts.

---

## Features

* Manually verified ayah coordinate annotations
* Support for multi-line ayahs
* Support for multi-segment ayah continuation
* Based on the 16-line IndoPak / Taj Company Mushaf layout
* Interaction-ready JSON coordinate data
* Suitable for web and mobile Quran applications

---

## Dataset Statistics

* Complete Quran coverage
* 548 scanned Quran page assets
* 6,236 ayah annotations
* Manually reviewed and verified
* Support for multi-line ayahs
* Support for multi-segment ayah continuation
* Interaction-ready coordinate metadata

---

## Dataset Structure

The dataset contains:

* Quran page images
* Per-page ayah coordinate JSON files
* Structured page numbering
* Sequential organization by para (juz)

Example structure:

```text
para_01/
  page_001.webp
  page_001.json
  page_002.webp
  page_002.json
```

---

## Coordinate Data

Each JSON file contains ayah coordinate mappings for its corresponding page image.

These coordinates can be used for:

* Ayah highlighting
* Touch/click interaction
* Audio synchronization
* Tafsir overlays
* Memorization tools
* Quran navigation systems

Some ayahs span multiple lines or page regions, so a single ayah may contain multiple coordinate segments.

---

## Why This Exists

While building Quran applications using the 16-line IndoPak Mushaf, a common challenge was finding page assets that felt authentic to readers while still supporting modern interactive features.

One option was to use scanned Mushaf pages. These preserved the familiar appearance that many readers and hifz students preferred, but adding ayah-level interaction required manually annotating every page.

Another option was to generate or render pages programmatically. This made ayah interaction much easier to implement and distribute, which led to the earlier project:

👉 https://github.com/legeRise/quran-hd-with-ayah-coordinates

However, even with interactive rendered pages, some readers still preferred the appearance of the original printed Mushaf for day-to-day reading. In practice, this often meant switching between different views or even different applications depending on whether the goal was reading, listening, studying, or interacting with individual ayahs.

This project attempts to bridge that gap by combining authentic IndoPak Mushaf page assets with manually verified ayah coordinate annotations, making it possible to build interactive experiences without giving up the familiar appearance of the printed Mushaf.



---

## Source & Attribution

This repository does not claim ownership of the Quran text or original Mushaf page designs.

The page assets are based on the IndoPak / Taj Company Mushaf layout and related publicly available scan sources.

The primary contribution of this repository includes:

* Manual ayah annotation
* Coordinate generation
* Verification and correction
* Dataset structuring
* Interaction-ready spatial metadata

---

## Usage

This dataset may be useful for:

* Quran applications
* Hifz tools
* Educational platforms
* Quran recitation synchronization
* Research projects
* OCR and computer vision experiments
* Interactive Mushaf systems

---
## Search Terms

Quran Dataset, IndoPak Quran Dataset, Quran Annotation Dataset, Ayah Coordinates, Ayah Bounding Boxes, Verse Bounding Boxes, Quran Page Coordinates, Quran Verse Localization, Quran Image Dataset, Scanned Quran Pages, Taj Company Mushaf, IndoPak Mushaf, Quran Computer Vision, Quran OCR Dataset, Quran Segmentation, Ayah Highlighting, Interactive Quran Dataset, Quran Navigation Dataset, Quran Spatial Metadata, Quran Page Annotation

---
## Note

This dataset was created as part of a long-term personal project focused on interactive Quran applications using the 16-line IndoPak Mushaf.

The current annotations have been manually reviewed and verified.

Future contributions may include:

* Higher quality page assets
* Annotation refinements
* Additional validation tools
* Dataset improvements and corrections

If you would like to contribute, issues and pull requests are welcome.


---

## License

This repository is released under the MIT License.

Please maintain respectful handling of Quran content and provide attribution where appropriate.

---


## Sample Assets

Below are some sample pages and annotation previews from the dataset.

The screenshots below demonstrate ayah highlighting and interaction using this dataset inside our mobile application.

### Sample Screenshots

#### Surah Al-Fatiha (Page 2)

![Surah Al-Fatiha - Page 2](./samples/page_002.webp)

#### Surah Al-Baqarah (Page 4)

![Surah Al-Baqarah - Page 4](./samples/page_004.webp)

#### Surah Al-Muzzammil & Al-Muddathir (Page 522)

![Surah Al-Muzzammil & Al-Muddathir - Page 522](./samples/page_522.webp)

### Example Implementation

This dataset is currently used in our mobile application for features such as:

* Ayah highlighting
* Ayah interaction
* Quran navigation
* Audio synchronization

EzTajweed:

![Surah Al-Fatiha - Page 2](./samples/image_3.jpeg)


**Link:** https://play.google.com/store/apps/details?id=com.eztajweed.app





