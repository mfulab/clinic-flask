# Linux Flask: Clinic patient ID

Matches a patient to their record at the front desk of a clinic. This is the Linux Flask version, written in Python.

Front desk capture, one lookup, and the record opens on a match.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## How to run it

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the recognition service on port 8092 and activate it with your key.
3. Run `REFERENCE_IMAGE=/path/to/ref.jpg python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

The Flask app is a thin proxy. Keep the reference photo on the server, not in the browser.

Fixes and questions are welcome. Open an issue if something breaks.
