# Da11y 500 Images Dataset

This repository contains 500 recent images from the Da11y (Digital Accessibility) alt-text generation dataset.

## Contents

- **baseImages/** - 500 base images (isolated UI elements)
- **contextImages/** - 500 context images (full page screenshots)
- **downloaded_500_images.csv** - Metadata CSV file with image URLs and alt-text

## CSV Format

The CSV file is tab-separated with the following columns:
1. `imageId` - Unique identifier for the image
2. `contextUrl` - GitHub raw URL to the context image
3. `baseUrl` - GitHub raw URL to the base image
4. `altText` - Generated alt-text description
5. `type` - Image type (always "image")

## Usage

Images can be accessed directly via GitHub raw URLs:
```
https://raw.githubusercontent.com/Parth-browserstack/da11y-images-data/main/contextImages/{imageId}_context.jpg
https://raw.githubusercontent.com/Parth-browserstack/da11y-images-data/main/baseImages/{imageId}_base.jpg
```

## Dataset Info

- Total images: 1000 (500 base + 500 context)
- Format: JPG
- Date: January 2026
- Source: Production Da11y system
