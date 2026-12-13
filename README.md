# Machine-Learning-Projects

Six small machine learning projects built while learning the stack: a training notebook or
script for each, and a Flask or Streamlit app that loads the trained model and serves a form.
They are coursework-sized, not production systems, and each one is self-contained in its own
folder with its own dataset.

| Project | What it does | How it runs |
| --- | --- | --- |
| `Engine Failure Prediction` | Failure classification over a sensor dataset, with a training notebook and a Flask front end | `python "Engine Failure Prediction/Flask/app.py"` |
| `PREDICTIVE MAINTENANCE FOR AIRLINES` | Keras model over airline maintenance data, served by a Flask app with a year/month form | `python "PREDICTIVE MAINTENANCE FOR AIRLINES/app.py"` (needs `airlines-model.h5` in that folder) |
| `WATER QUALITY` | Water-quality index regression from seven inputs, a pickled scikit-learn model behind Flask, plus the IBM Watson notebooks | `python "WATER QUALITY/app.py"` |
| `Learning Recommendation System` | Streamlit app that queries a local MySQL database of job postings and returns matching roles, with the notebook used to build the data | `streamlit run "Learning Recommendation System/app.py"` (needs the MySQL settings below) |
| `High Quality Facial Recognition System` | OpenCV face recognition: `encode_faces.py` builds `encodings.pickle`, `recognize_faces_image.py` labels a photo | `python "High Quality Facial Recognition System/encode_faces.py"` |
| `one year life expectancy post thoracic surgery using ibm watson studio machine learning` | Thoracic surgery survival model, with the training notebooks, the IBM Watson deployment script, and the Flask app that calls the deployed model | see the env setup below, then `python "…/IBM Deployment files/ibmapp.py"` |

## Setup

Each app has its own requirements (Flask, Streamlit, scikit-learn, Keras/TensorFlow, OpenCV,
mysql-connector-python). Install what the project you want to run needs, for example:

```bash
python -m venv .venv && . .venv/bin/activate
pip install flask scikit-learn pandas numpy
```

## Credentials

Two of the projects talk to services that need a credential, and neither credential is stored in
this repository. They are read from the environment instead:

```bash
cp .env.example .env      # then fill in your own values
set -a; . ./.env; set +a  # export them into the shell you run the app from
```

- `Learning Recommendation System` reads `MYSQL_PASSWORD`, and optionally `MYSQL_USER`,
  `MYSQL_HOST` and `MYSQL_DATABASE`. The app stops with a clear error if the password is unset.
- The IBM Watson deployment script reads `IBM_CLOUD_API_KEY`, your own key from IBM Cloud.

`.env` is git-ignored. Nothing here needs a paid account to read; the apps that call a hosted
model need your own key to run end to end.

## What is not here

Some of the Flask apps expect a trained model file (`.h5`, `.pkl`) in their own folder. Where a
model file is missing, run the training notebook beside it to produce one. Datasets are included
in each project folder.
