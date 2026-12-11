# Linux Python ID OCR project: School Pickup Authorization with the FaceOnLive SDK

> Check that an adult collecting a child is on the authorized list.

**Engine:** Document service, port 8082  
**Deployment:** On-premise Linux or Docker  
**Language:** Python  
**SDK repo:** [ID-Card-Passport-Recognition-SDK-Linux](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux)

## Run it

1. Run `pip install -r requirements.txt`.
2. Start the document service on port 8082 and activate it.
3. Run `uvicorn main:app --port 8000`.

## Troubleshooting

- **`errorCode` not 0.** Check the status codes. `LICENSE_*` codes mean re-activate with a valid key.
- **Poor reads.** Use flat, evenly lit documents and test only with samples you have permission to use.

## How it works

```
Browser  ->  Backend (Python, :8000)  ->  FaceOnLive service (:8082)  ->  decision
```

The SDK does the biometric work on-premise. This project only moves data between the screen and the SDK and turns the result into a decision.

## Files

- `main.py`
- `sdk_client.py`
- `requirements.txt`

## Configuration

| Setting | Default | Purpose |
|---|---|---|
| `FACE_SDK_URL` | `http://127.0.0.1:8082` | Address of the on-premise service |

## About the use case

Authorization lists change often. Keep enrolment under the school's control and log every pickup decision.

Thanks for looking. The backend layer is intentionally small so you can swap in your own service code.
