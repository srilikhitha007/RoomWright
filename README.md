# Roomwright: Homepage + Feature 1 (Ready-made Combinations)

## Run
    python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
    pip install -r requirements.txt
    python app.py
Open http://127.0.0.1:5000

## What is included
- Homepage, Combinations browser (room/style filters), design detail page
- Sign up / log in, Like and Save, My Space page
- SQLite database (platform.db, auto-created and seeded with 20 designs: 4 rooms x 5 styles)
- REST endpoints: GET /api/combinations, POST /api/combinations/<id>/save|like
- Room images are generated SVG illustrations. To use photos, add files to static/ and replace the `room()` macro in templates/base.html with an <img>.

## Next steps
- Replace SQLite with MySQL (change the connection in app.py db() and init_db()).
- Set SECRET_KEY as an environment variable before deploying.
- Feature 2, 3 and 4 plug in via the existing /visualiser placeholder and the navigation.

## Image dataset update
Run `pip install -r requirements.txt` then `python app.py` from this directory. Open http://127.0.0.1:5000. The 20 photo designs are new records; old illustrated records and saved references remain intact. Materials and decor are browsable reference catalogues, not verified products. AI room editing and interactive 3D are not implemented. Original database backup: platform.original.db. Set SECRET_KEY for deployment.

## AI Studio (free Colab GPU, subject to quotas)
Upload Roomwright_AI_Colab.ipynb to Google Colab. Select T4 GPU runtime and run both cells. Copy the public Gradio share URL and the printed token. Keep the notebook running. In the same PowerShell window used to start Flask, set:

```powershell
$env:ROOMWRIGHT_AI_URL = "https://YOUR-SHARE-URL.gradio.live"
$env:ROOMWRIGHT_AI_TOKEN = "YOUR-PRINTED-TOKEN"
& "$env:LOCALAPPDATA\Programs\Python\Python312\python.exe" -m pip install -r requirements.txt
& "$env:LOCALAPPDATA\Programs\Python\Python312\python.exe" app.py
```

Sign in, select four materials, enter additional specifications and generate. Optional photo is sent to the remote Colab service; only upload photos you have permission to share. The model uses material names as text, not reference-image conditioning; redesign may change room layout. Gradio share URLs expire; reconnect and restart Flask when needed. Generated files are stored locally under static/generated; this is a local demo, not private production hosting. Do not share the token. Live generation requires a working Colab GPU and tunnel; no fake output is provided.
