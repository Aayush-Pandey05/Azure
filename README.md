# Flask deployment exercise

A minimal Python web service for testing a deployment. [main.py](main.py) defines a single `GET /` endpoint that returns an HTML greeting.

## Local check

Use a fresh Python virtual environment. Run the following from the repository root.

```sh
python -m pip install -r requirements.txt
python -m flask --app main run
```

Open [localhost:5000](http://127.0.0.1:5000/). The response should contain “Bazinga!”. On a Linux host the WSGI entry point is `main:app`.
