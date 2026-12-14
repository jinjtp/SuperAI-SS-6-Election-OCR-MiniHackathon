# SuperAI-SS-6-Election-OCR-MiniHackathon
This repository contains an automated End-to-End Optical Character Recognition (OCR) and Data Extraction pipeline developed for the Super AI Engineer Season 6 Election OCR Mini-Hackathon. The project extracts structured voting data—specifically political party names and their corresponding vote counts—from scanned Thai election result documents (e.g. constituency and party-list forms).
## Features & Pipeline Architecture
- **Image Preprocessing:**
  - **Grayscale & Upscaling:** Converts scans to grayscale and upscales images by 2x using cubic interpolation (`INTER_CUBIC`) to improve character legibility.
  - **Unsharp Masking**: Applies Gaussian blur edge-sharpening to increase text-to-background contrast.
  - **Morphological Closing**: Uses a rectangular kernel (`MORPH_CLOSE`) to connect broken character strokes and reduce noise.
- **OCR & Table Region Detection:**
  - **GPU-Accelerated EasyOCR:** Configured for both Thai (`th`) and English (`en`) language recognition.
  - **Dynamic Header Anchor:** Detects key table headers (e.g., `พรรคการเมือง`, `สังกัด`, `ได้คะแนน`) to define the vertical start (`table_start_y`) of valid data rows and filter out document headers.
- **Party Name Matching & Fuzzy Logic:**
  - Cross-references detected text against a reference list of unique political parties.
  - Utilizes exact substring matching first, followed by fuzzy string matching via `thefuzz` (partial ratio threshold $\ge 85$) to handle minor OCR misreadings.
- **Vote Count Extraction & Digit Normalization:**
  - Matches vote numbers aligned horizontally within the same row bounds as the matched party name.
  - Converts Thai numerals (๐-๙) to Arabic digits (0-9).
  - Automatically corrects common OCR character typos (e.g., converting O/o $\rightarrow$ 0, l/I $\rightarrow$ 1, S $\rightarrow$ 5, B $\rightarrow$ 8).
- **Post-Processing & Submission Export:**
  - Parses document IDs (`constituency_X_Y` or `party_list_X_Y`) from filenames.
  - Merges extracted records with a submission template, automatically imputing missing party votes with `0`.
  
## Tech Stack & Dependencies
- Language: `Python 3`
- Computer Vision: `OpenCV`, `NumPy`
- OCR Engine: EasyOCR
- String Matching: `thefuzz`
- Data Manipulation: `Pandas`
- Progress Tracking: `tqdm`

## What I learned
- **Computer Vision Preprocessing:** Discovered how applying `OpenCV` techniques namely 2x upscaling, unsharp masking, and morphological closing—significantly improves text contrast and OCR accuracy on noisy or degraded document scans.
- **Spatial Data Parsing:** Wrote custom spatial logic to extract meaning from unstructured text, specifically linking political party names to their corresponding vote counts by analyzing the relative positioning and alignment of their bounding box coordinates.
- **Fuzzy String Matching & Normalization:** Mastered handling OCR misreadings by implementing `thefuzz` for partial string matching against a known vocabulary list, alongside creating custom maps to convert Thai numerals and common OCR typos into standard digits.
- **End-to-End Pipeline Engineering:** Successfully built a robust batch-processing pipeline capable of ingesting hundreds of images, cross-referencing extracted text, and exporting a clean, merged submission file.
