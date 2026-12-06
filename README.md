![PhishGuard AI](assets/project-banner-motion-v5.svg)

# PhishGuard AI

A cybersecurity-focused machine learning prototype that combines a Flask web interface with text classification to flag potentially suspicious emails. Built as an academic project to explore practical AI applications.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit-learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=white)

## Capabilities and implementation status

| Module | Status | Implementation |
|---|---|---|
| Email scanner | Implemented | TF-IDF + Logistic Regression inference |
| URL scanner | Prototype | UI and static demo result; separate training prototype |
| SMS scanner | Prototype | UI and static demo result |
| Web interface | Implemented | Flask, HTML, CSS and JavaScript |

**Important:** URL and SMS demo results are hardcoded, not live predictions. The email result percentage is the probability of the predicted class, not a calibrated phishing risk score. Treat this project as a learning prototype, not as a production security tool.

## System architecture

```mermaid
flowchart TD
    A[Email input] --> B[Flask POST route]
    B --> C[TF-IDF vectorizer]
    C --> D[Logistic Regression]
    D --> E[Predicted label and confidence]
    E --> F[Result page]
```

## Technical approach

- **Training:** Load labeled email text, remove incomplete rows, encode labels, vectorize text and train a Logistic Regression classifier.
- **Inference:** Load serialized model and vectorizer using Joblib, transform an email and predict its label and class probability.
- **Application:** Use Flask routes to display the scanner UI and render prediction results.
- **Interface:** Responsive layouts, glassmorphism styling and interactive loading animations.

## Repository guide

| Location | Role |
|---|---|
| [app.py](app.py) | Flask app and routing |
| [utils/predictor.py](utils/predictor.py) | Email classification inference |
| [model/train_model.py](model/train_model.py) | Email model training |
| [model/train_url_model.py](model/train_url_model.py) | Experimental URL classifier |
| [model/](model/) | Serialized email model and vectorizer |
| [templates/](templates/) | Application pages |
| [static/](static/) | Front-end styles and scripts |

## Run locally

```bash
git clone https://github.com/sparshhkul/PhishGuard-AI.git
cd PhishGuard-AI
python -m venv .venv
# Activate .venv (Windows: .venv\\Scripts\\activate; macOS/Linux: source .venv/bin/activate)
pip install Flask pandas numpy scikit-learn joblib
python app.py
```

Open `http://127.0.0.1:5000` and navigate to the email scanner. If the saved model is incompatible with your installed scikit-learn version, retrain locally with `python model/train_model.py`. Only load trusted serialized model files. The application runs in debug mode for local development; do not expose it publicly as-is.

## Roadmap

- Connect the URL classifier to live inference and evaluate it independently.
- Build and validate an SMS-specific classifier.
- Improve confidence calibration and report accuracy, precision, recall and false negatives on held-out data.
- Add automated tests and production-safe configuration.

## Safety note

A prediction of “Safe Email” is not a security guarantee. Verify suspicious messages independently and do not submit sensitive or confidential email content.

---

**Sparsh Kulshrestha** · MCA · Applied data & AI

[GitHub profile](https://github.com/sparshhkul) · [LinkedIn](https://www.linkedin.com/in/sparsh-kulshrestha-95555124a)
