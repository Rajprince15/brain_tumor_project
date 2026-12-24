# Brain Tumor Detection

An MRI-image research web application using EfficientNet-B3 classification, YOLO detection and Grad-CAM explanations, with a React/TypeScript interface and Flask inference API.

## Repository status

This repository contains the updated React/TypeScript frontend, Flask inference API (`src/components/app.py`), and `requirements.txt`, including the classification-confidence and rejection checks. An earlier label mismatch in `should_reject_prediction` (`notumor` vs `notumour`) has been corrected and unit-tested against the four class labels.

Compatible model weights are distributed separately through the [v1.0-models GitHub Release](https://github.com/Rajprince15/brain_tumor_project/releases/tag/v1.0-models) so that the Git repository stays lightweight (and because `best.pt` exceeds GitHub's 100 MB standard Git file limit).

## What it does

- Four classifier labels: glioma, meningioma, pituitary and no tumour.
- Separate YOLO detection and classifier-based Grad-CAM overlays.
- Image upload, returned visualizations and client-side report review.

## How it works

1. **Upload.** The diagnosis screen sends an image to the Flask prediction endpoint. The classifier converts it to three-channel grayscale, resizes to 256 × 256 and applies normalization.
2. **Compare signals.** EfficientNet-B3 produces the class label. A separate YOLO pass produces detections, and Grad-CAM visualizes classifier activations. In this published snapshot, the response confidence field comes from YOLO; it is not a calibrated classifier probability.
3. **Review.** The API returns label, confidence fields and encoded visualizations. The UI adds a report to its local state and navigates to the reports view.

## Architecture

Both models consume the uploaded image. Grad-CAM explains the classifier; YOLO supplies a separate detection signal. The report store is browser memory, not a patient-record database.

```mermaid
flowchart TD
  ui["React / TypeScript<br/>MRI image upload<br/>POST /predict"]
  api["Flask inference endpoint<br/>Decode uploaded image bytes<br/>Coordinate model execution"]
  classifier["EfficientNet-B3<br/>Grayscale → 3 channels · resize<br/>Normalize → four class scores"]
  detector["YOLO detection<br/>Independent image inference<br/>Detection confidence + annotations"]
  cam["Grad-CAM<br/>Classifier feature gradients<br/>Activation overlay"]
  gate["Response assembly<br/>Confidence / rejection checks<br/>Label · scores · encoded images"]
  report["Browser report workflow<br/>Zustand in-memory reports<br/>Result and overlay review"]
  ui --> api
  api --> classifier
  api --> detector
  classifier --> cam
  classifier --> gate
  detector --> gate
  cam --> report
  gate --> report
```

Solid arrows are implemented call/data paths; dashed arrows represent optional integrations. Responses return to callers. This is a component overview rather than an exhaustive endpoint inventory.

### Connections

- **React / TypeScript → Flask inference endpoint:** Uploads image bytes.
- **Flask inference endpoint → EfficientNet-B3:** Runs preprocessed image classification.
- **Flask inference endpoint → YOLO detection:** Runs separate detection on the uploaded image.
- **EfficientNet-B3 → Grad-CAM:** Uses the predicted-class gradients.
- **EfficientNet-B3 → Response assembly:** Passes the classifier label.
- **YOLO detection → Response assembly:** Passes detection confidence and annotation.
- **Grad-CAM → Browser report workflow:** Returns the explanation image in the API response.
- **Response assembly → Browser report workflow:** Returns prediction and report fields.

## Engineering choices

Classification, object detection and activation visualization remain distinct stages. The browser receives the model label and encoded images through one Flask response.

## Setup and runtime requirements

### Frontend

```bash
git clone https://github.com/Rajprince15/brain_tumor_project.git
cd brain_tumor_project
npm install
npm run dev
```

### Inference service

Create a Python virtual environment and install the dependencies listed in `requirements.txt`:

```bash
pip install -r requirements.txt
```

Download both compatible model files from the [v1.0-models GitHub Release](https://github.com/Rajprince15/brain_tumor_project/releases/tag/v1.0-models) and place them in `src/components/models/`:

- `src/components/models/best_model.pth` (EfficientNet-B3 classifier, ~43 MB)
- `src/components/models/best.pt` (YOLO detector, ~137 MB)

The checkpoint architecture and class order must match `src/components/app.py`. Do not substitute unrelated checkpoints.

```bash
python src/components/app.py
```

The Flask development service listens on port 8080; `src/components/Diagnose.tsx` posts images to `http://localhost:8080/predict`. Use the URL printed by Vite for the frontend. CUDA is used when available, otherwise CPU.

Frontend checks: `npm run build` and `npm run lint`. Rejection-logic unit checks pass for `notumour`, low classification confidence, low YOLO confidence, and accepted tumor predictions. Full end-to-end inference requires installing the Python packages and placing the released model weights.

## Limits and validation

Research prototype, not clinically validated. The repository does not establish clinical accuracy, DICOM/NIfTI support, durable patient storage or regulatory compliance. Model weights are external runtime prerequisites. Report state is browser-local and should not be treated as a patient-record system.

This documentation records inspected implementation, not a fresh end-to-end execution of the reference application. No performance, availability or clinical accuracy claims are inferred from the diagram.

## Repository map

- [Inference service](src/components/app.py)
- [Upload and result flow](src/components/Diagnose.tsx)
- [Report state](src/components/reportStore.ts)
- [Classifier notebook](efficientnet.ipynb)
- [Detector notebook](yolo.ipynb)

## Credits

Project maintained by [Prince Raj](https://github.com/Rajprince15). Built with PyTorch/torchvision, Ultralytics YOLO, Flask, React, Vite and Zustand. Dataset and checkpoint availability/licensing must be checked separately.
