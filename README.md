# DeepCrack Detection

DeepCrack is a Flask + TensorFlow/Keras web app that detects structural cracks in images and videos using a trained CNN, measures crack length and depth via OpenCV, and includes user authentication, an admin approval workflow, and a dashboard for managing registered users.

## Features

- **Crack Detection** — upload an image or video and the trained CNN model predicts whether a structural crack is present.
- **Crack Measurement** — for detected cracks, OpenCV contour/ellipse analysis estimates the crack's length and depth in millimeters.
- **User Registration & Login** — users sign up with their details (name, mobile, email, locality, state) and log in once their account is activated.
- **Admin Dashboard** — a separate admin login lets administrators view all registered users and activate/deactivate their accounts.
- **Model Training Route** — a built-in `/training` endpoint retrains the CNN on a local image dataset using Keras' `ImageDataGenerator`.

## Tech Stack

- **Backend:** Flask, Flask-SQLAlchemy, Flask-SocketIO
- **Machine Learning:** TensorFlow / Keras (CNN for crack classification), OpenCV (crack measurement)
- **Database:** SQLite (`user_registration.db`)
- **Frontend:** HTML templates (Jinja2)

## Project Structure

```
├── app.py                  # Main Flask application (routes, model loading, training)
├── requirments.txt         # Python dependencies
├── media/
│   ├── my_model123.h5      # Trained CNN model (not included in repo — see note below)
│   └── dataset/            # Training images (not included in repo)
├── static/
│   └── uploads/            # User-uploaded images/videos for prediction
├── templates/
│   ├── index.html
│   ├── register.html
│   ├── login.html
│   ├── admin_login.html
│   ├── adminhome.html
│   ├── userdetails.html
│   └── user/
│       ├── userhome.html
│       ├── index1.html
│       ├── result1.html
│       └── training.html
└── HOW TO RUN              # Setup notes
```

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/naiduyarramsetti9-dotcom/DeepCrack-Detection.git
cd DeepCrack-Detection
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv
venv\Scripts\activate      # Windows
# source venv/bin/activate  # macOS/Linux
```

### 3. Install dependencies

```bash
pip install -r requirments.txt
```

### 4. Add the trained model

> **Note:** The trained model file `media/my_model123.h5` is **not included in this repository** because it exceeds GitHub's 100 MB file size limit.
>
> To run the app, you'll need to either:
> - Train your own model by preparing a dataset under `media/dataset1/` and visiting the `/training` route, or
> - Obtain the pre-trained `my_model123.h5` file separately (e.g. from cloud storage) and place it in the `media/` folder.

### 5. Run the app

```bash
python app.py
```

The app will be available at `http://localhost:8000`.

## Usage

1. **Register** a new user account at `/user_register`.
2. An **admin** logs in at `/admin_login` (default: `admin` / `admin`) and activates the new user from the admin dashboard.
3. Once activated, the user logs in at `/user_login`.
4. From the user home, upload an image or video for crack detection at `/upload_file`.
5. If a crack is detected, the app displays the estimated **length** and **depth** of the crack.

## License

Not currently licensed for reuse.
