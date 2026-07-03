# vision-bridge-golang

Document and image processing microservice for the vehicle platform. Ingests photos and scans of vehicle-related documents (titles, registrations, VIN plates, odometers, insurance cards) and turns them into structured, validated data.

Sibling service to [`car-bridge-golang`](https://github.com/Matrosovdream/car-bridge-golang) — where carbridge aggregates and normalizes external API data, vision-bridge does the same for unstructured visual input.

## What it does

- Accepts document/image uploads and queues them for async processing
- Pre-processes images (deskew, crop, contrast normalization)
- Classifies document type (title, registration, VIN plate, odometer, license, insurance)
- Extracts structured fields via OCR (VIN, owner name, odometer reading, dates, etc.)
- Validates extracted data (VIN checksum, cross-check against known vehicle records)
- Emits results via webhook/event once processing completes, with confidence scores for low-certainty extractions

## Stack

- Go
- `asynq` — job queue (Redis-backed)
- `gosseract` — OCR (Tesseract bindings)
- `imaging` — image pre-processing
- PostgreSQL — structured results
- S3-compatible object storage (DigitalOcean Spaces) — raw/processed files

## Status

🚧 Early development — architecture and API subject to change.

## Getting started

```bash
cp .env.example .env
docker-compose up
```

## License

Private / internal use.