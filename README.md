# Crop Nutrient Deficiency Detector

A full-stack web application that analyzes crop-leaf images using an AI vision model to flag likely nutrient deficiencies, and gives farmers and students quick, readable guidance.

**Tech stack:** TypeScript, React, Node.js, Express, Vite, AI Vision API

---

![NutriScan frontend — diagnose crop deficiencies from a leaf photo](docs/crop-home.png)

![Diagnosis result — calcium deficiency report with confidence score](docs/image-b09bef1a.png)

## Overview

Nutrient deficiencies in crops (nitrogen, phosphorus, potassium and others) often show up as visible changes in leaves, such as yellowing, browning edges or spotting. This app lets a user upload a photo of a crop leaf, sends it to an AI vision model through a Node.js/Express backend, and returns the likely deficiency along with a short explanation.

The project was tested on 50+ leaf images.

## Features

- **Leaf image analysis:** upload a crop-leaf image and get the likely nutrient deficiency.
- **AI vision integration:** the backend calls a third-party vision model API with a structured prompt and parses the response.
- **REST API:** Express endpoints for image submission, request validation, response handling and error handling.
- **Scan history:** view previous scans and their results.
- **Knowledge base:** reference information on common nutrient deficiencies and their visual symptoms.

## Architecture

```
React + Vite (frontend)
        |
        |  HTTP / JSON
        v
Node.js + Express (REST API)
        |
        |  prompt + image
        v
AI Vision Model API
```

1. The user uploads a leaf image in the React frontend.
2. The frontend sends the image to the Express API.
3. The API validates the request, builds a prompt and calls the vision model.
4. The response is parsed into a structured result and returned as JSON.
5. The result is shown to the user and saved to the scan history.

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm
- An API key for the AI vision model provider you use

### Installation

```bash
git clone https://github.com/sachinbabu-git/crop-nutrient-deficiency-detector.git
cd crop-nutrient-deficiency-detector
npm install
```

### Environment variables

Create a `.env` file in the project root:

```env
AI_API_KEY=your_api_key_here
PORT=3000
```

Never commit your `.env` file or API key to GitHub.

### Run the app

```bash
npm run dev
```

Then open `http://localhost:3000` in your browser (or the `PORT` you set in `.env`, if you changed it).

## Usage

1. Open the app in your browser.
2. Upload a clear, well-lit photo of a single crop leaf.
3. Wait for the analysis to finish.
4. Read the detected deficiency and the suggested explanation.
5. Check the **History** page for past scans and the **Knowledge Base** for more on each deficiency.

## API

### `GET /api/health`

Returns `{ "status": "ok", "time": "<ISO timestamp>" }`.

### `POST /api/analyze`

Request body (JSON):

```json
{
  "image": "<base64-encoded image data>",
  "mimeType": "image/jpeg",
  "cropHint": "Tomato"
}
```

- `image` (required): base64-encoded image string.
- `mimeType` (required): one of `image/jpeg`, `image/png`, `image/webp`, `image/heic`, `image/heif`.
- `cropHint` (optional): short text hint (max 100 characters) added to the analysis prompt.

Successful response fields include `detectedDeficiency`, `confidence` (0.0–1.0), `cropType`, `severity` (`Healthy` / `Mild` / `Moderate` / `Severe`), `symptoms`, `explanation`, `causes`, and `recommendations`.

Error responses return `{ "error": "<message>" }` with a matching HTTP status:

| Status | When |
| --- | --- |
| 400 | Missing image or MIME type, non-base64 image data, or an over-long crop hint |
| 415 | Unsupported image type (anything outside the list above) |

Invalid requests are rejected before any AI model call is made, so bad input never spends API quota.

## Limitations

- Results come from an AI model and are indicative, not a laboratory diagnosis. Confirm with soil or tissue testing or an agricultural expert before acting.
- Accuracy depends on image quality, lighting and the crop type.
- Several deficiencies and plant diseases can look similar.

## Future Improvements

- Support for more crops and deficiency types
- Confidence scores for each result
- Fertilizer and treatment recommendations
- Multi-language support (Tamil, Hindi, English)
- Mobile-friendly camera capture

## Author

**B Sachin**
B.Tech Computer Science and Engineering, Dr. M.G.R. Educational and Research Institute, Chennai
GitHub: [sachinbabu-git](https://github.com/sachinbabu-git) | LinkedIn: [sachinnbabu](https://linkedin.com/in/sachinnbabu)
