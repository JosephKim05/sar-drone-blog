# Limits

Last updated: 2026-11-27

!!! danger "Not for real search-and-rescue use"
    These are proof-of-concept tools. Do not use them to make real search decisions.

## Tool 2 — person detector

- **HERIDAL model (fine-tuned YOLOv8s):** scored 0.92 precision, 0.86 recall and 0.93 mAP50 on HERIDAL's held-out test set (101 photos, 564 labeled people). Scores are counted per 640 px tile, and tiles overlap, so they are not the same as per-photo accuracy.
- **One dataset:** all HERIDAL photos were shot straight down from 40–65 m. Results may not carry over to other terrain, cameras or angles.
- **Early VisDrone tests were tiny:** the first experiments used **2 images**, tuned on **1**. Treat those as sanity checks, not results.
- **Daylight RGB only:** not tested on night, thermal, fog, smoke, snow, or heavy tree cover.
- **Human in the loop:** the tool flags *likely* people for a person to review. It does not confirm anyone.
- **Training data bias:** VisDrone is mostly urban scenes in China. Rural fields and forests may look different to it.

## Tool 1 — search planner

- Limits not documented yet.

## What would change this page

Testing on other datasets, night/thermal data, and field tests with SAR partners.
