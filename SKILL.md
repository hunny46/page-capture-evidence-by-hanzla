---
name: page-capture-evidence
description: "Capture a reproducible snapshot of an authorized public or user-provided web page."
---

# Page Capture Evidence

Record the requested URL, resolved URL, viewport, capture time and whether the rendered state required an interaction. Save the requested area alongside a small context view when a crop could be misleading.

Flag cookie overlays, loading states, missing fonts and differences across viewports. Use the normal page view and respect account and access boundaries. Remove unrelated private information from any shareable capture.

Deliver screenshots with a capture log, and separately identify text or controls that were inaccessible. Example: record desktop and mobile product pricing cards with the billing toggle state visible.

## Public Data Extractor

Choose output fields and a stable record key first. Prefer a provided export, documented public API or embedded structured data to visual parsing when it contains the same fields. Use a small approved sample to measure missing and duplicate rows.

Capture source URL, retrieval time and parse status. Handle rate limits and stop on access restrictions. Keep ambiguous values distinct from absent values and avoid collecting unrelated personal information.

Deliver CSV or JSON with the field definitions and a quality summary. Example: store `price_amount`, `currency` and `billing_period` separately and flag listings whose billing period is not shown.

For an extended checklist, use [Web Research Evidence](web-research-evidence.md) when that step is part of the brief.
