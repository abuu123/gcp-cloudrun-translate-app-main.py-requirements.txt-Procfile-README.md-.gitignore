# gcp-cloudrun-translate-app-main.py-requirements.txt-Procfile-README.md-.gitignore



from flask import Flask, request
import google.auth
from google.cloud import translate

app = Flask(__name__)

# Get GCP Project ID
_, PROJECT_ID = google.auth.default()

# Initialize Translate Client
TRANSLATE = translate.TranslationServiceClient()
PARENT = f"projects/{PROJECT_ID}"

@app.route('/', methods=['GET', 'POST'])
def index():
    translated = None

    if request.method == 'POST':
        text = request.get_json().get('text').strip()

        if text:
            data = {
                "contents": [text],
                "parent": PARENT,
                "target_language_code": "es"
            }

            try:
                response = TRANSLATE.translate_text(request=data)
            except TypeError:
                response = TRANSLATE.translate_text(**data)

            translated = response.translations[0].translated_text

    return {"trtext": translated}


if __name__ == "__main__":
    import os
    app.run(host="0.0.0.0", port=int(os.environ.get("PORT", 8080)))

    Flask>=2.2
gunicorn==23.0.0
google-cloud-translate__pycache__/
*.pyc
.env
venv/
.DS_Store







