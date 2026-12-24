# Gronka Quick Convert

Node.js + FFmpeg web app. Gronka API downloads the source; FFmpeg converts a selected segment to optimized GIF.

## Deploy
Create a Render Blueprint from this repository using render.yaml. Add GRONKA_API_KEY in the Render service Environment settings. Never commit the API key or put it in browser code.

Limits: 15-second clip, 400 MB source, 20 MB output, five conversions per IP per 10 minutes. Temporary files are removed after conversion.