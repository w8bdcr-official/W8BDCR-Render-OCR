# W8BDCR-Render-OCR

OCR API on Render (free plan). Send a base64 image, get the text back — Bengali + English.

## How it works

Flask server (`server.py`) with OpenCV preprocessing (upscale, grayscale, denoise, threshold, line removal) and Tesseract OCR (`ben+eng`, `--oem 1 --psm 7`).

## API

`POST /ocr`

```json
{ "image": "<base64-encoded image>" }
```

Returns `{"text": "..."}`.

`GET /` returns a health check.

## Deploy

Push to Render — `render.yaml` deploys it as a Docker web service (Singapore, free plan).

## Run locally

```bash
pip install -r requirements.txt
python server.py
```

Runs on port 5000.

## 📊 Stars

[![Star History](https://api.star-history.com/svg?repos=w8bdcr-official/W8BDCR-Render-OCR&type=Date)](https://www.star-history.com/?repos=w8bdcr-official%2FW8BDCR-Render-OCR&type=date)

Star history chart for this repo — it fills in as people star it.

## 🌍 StarMapper

[![StarMapper](https://starmapper.bruniaux.com/api/map-image/w8bdcr-official/W8BDCR-Render-OCR)](https://starmapper.bruniaux.com/w8bdcr-official/W8BDCR-Render-OCR)

*W8BDCR's own StarMapper map — dots appear on the world map as people from around the world star this repo. The map is empty until the repo has stars.*
