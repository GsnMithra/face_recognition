<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-dark.svg">
  <img alt="face_recognition: recognises trained people in photos with a custom-trained YOLOv5 model." src=".github/readme/hero-light.svg">
</picture>

Recognises trained people in photos with a custom-trained YOLOv5 model. Includes the training notebook, a FastAPI inference service and a small full-stack web app.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/how-it-works-dark.svg">
  <img alt="How it works: label faces and train YOLOv5 in a notebook, save the weights; then upload an image to the FastAPI service, which detects faces and returns JSON or a boxed image." src=".github/readme/how-it-works-light.svg">
</picture>

## Parts

- `training.ipynb`: trains YOLOv5 on a labelled face dataset (written for Google Colab).
- `fast_api/`: a FastAPI service that loads the trained weights from `static/` (confidence threshold 0.8).
  - `GET /notify/v1/health`: health check.
  - `POST /object-to-json`: upload an image, get detections as JSON.
  - `POST /object-to-img`: upload an image, get the names it recognised and the image with boxes drawn, base64-encoded.
- `full_stack/`: an Express and MongoDB server for sign-up and login (`server.js`, `database/`), and a React client with Material UI (`client/`).

## Run the API

```bash
cd fast_api
git clone https://github.com/ultralytics/yolov5     # loaded locally through torch.hub
pip install -r yolov5/requirements.txt fastapi uvicorn python-multipart
uvicorn main:app --reload                            # docs at http://localhost:8000/docs
```

`fast_api/requirements.txt` is saved as UTF-16. Convert it to UTF-8 if pip refuses to read it.

## Run the web app

```bash
cd full_stack && npm install && node server.js
cd full_stack/client && npm install && npm start
```

## License

MIT
