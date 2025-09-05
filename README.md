# BDA Image Testing Repository

This repository contains test documents for validating Bedrock Data Automation (BDA) file size limits and processing capabilities across different file formats.

## Test Documents

- `original_image_invoice.jpeg` (200KB) - Successfully processed
- `converted_11mb_invoice.pdf` - Successfully processed  
- `converted_25mb_invoice.pdf` - Successfully processed
- `upscaled_6mb_image_invoice.jpeg` - Failed due to image size limit
## Key Findings

- Image files (JPEG/PNG) have a 5MB processing limit
- PDF documents can be processed up to 500MB
- Converting images to PDF format bypasses image size restrictions
- Document pipeline supports significantly larger files than image pipeline
## Usage

These test files demonstrate BDA's processing behavior with different file sizes and formats. The results show that converting large images to PDF format enables processing of files that would otherwise exceed image size limits.

## Documentation

For current BDA limits and requirements, see the [AWS documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/bda-limits.html).
