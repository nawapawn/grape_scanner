# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Inferred from the product name, workflows, and supplied design brief: grape growers and vineyard caretakers scanning leaves in the field using a phone or computer.

## Product Purpose

Inferred from existing functionality: help users screen grape-leaf photos for seven supported model classes, inspect likely symptoms and practical guidance, and keep scan notes for follow-up.

## Positioning

The product combines an image classifier with a grape-specific knowledge gallery and local scan history in one browser-based field workflow. Its screening output is not a professional disease confirmation.

## Operating Context

Users may capture a leaf with a device camera or upload a photo. Clear focus and even lighting support image analysis. Mobile operation in a vineyard is a primary inferred use case.

## Capabilities and Constraints

- Existing capabilities include camera capture, image upload, TensorFlow.js / Teachable Machine image classification, seven model classes, disease guidance, scan saving, local history, and CSV export.
- Preserve current model integration and browser-based history behavior during UI redesign.
- Camera use requires HTTPS or localhost and browser camera permission.
- Model loading requires an internet connection. Disease photos are stored in the repository.
- Audience details and deployment context remain open for future confirmation.

## Brand Commitments

The name Grape Scanner AI and grape / vineyard subject matter are established. The supplied direction commits to a modern agricultural intelligence dashboard and a purple and green palette.

## Evidence on Hand

The repository includes the running application, local grape and disease imagery, disease-class data, and the supplied desktop/mobile design reference. No externally validated model performance claim is provided; do not invent one.

## Product Principles

- Make it easy to scan a leaf in the field.
- Show classification confidence without overstating certainty.
- Keep diagnosis guidance and comparison imagery close to results.
- Preserve local scan history and user control over exports.
