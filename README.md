from flask import Flask, request, jsonify
from flask_sqlalchemy import SQLAlchemy
from flask_cors import CORS
import bcrypt
import random
import string
import requests
import os
from datetime import datetime

# ------------------- CONFIG -------------------
app = Flask(__name__)
CORS(app)

# Environment variables or defaults
app.config['SECRET_KEY'] = os.environ.get("SECRET_KEY", "supersecretkey")
app.config['SQLALCHEMY_DATABASE_URI'] = os.environ.get("DATABASE_URL", "sqlite:///cogency.db")
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False
AI_API_KEY = os.environ.get("OLLAMA_API_KEY", "")

db = SQLAlchemy(app)

# ------------------- DATABASE MODELS -------------------
class User(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(50), unique=True)
    email = db.Column(db.String(120), unique=True)
    password = db.Column(db.String(255))
    friend_code = db.Column(db.String(20), unique=True)
    subscription_active = db.Column(db.Boolean, default=False)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)

class Note(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    user_id = db.Column(db.Integer, db.ForeignKey('user.id'))
    title = db.Column(db.String(100))
    content = db.Column(db.Text)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)

class StudySession(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    session_name = db.Column(db.String(100))
    participants = db.Column(db.Text)  # JSON string of user_ids
    created_at = db.Column(db.DateTime, default=datetime.utcnow)

with app.app_context():
    db.create_all()

# ------------------- HELPERS -------------------
def generate_friend_code():
    return ''.join(random.choices(string.ascii_uppercase + string.digits, k=8))

def call_cogent_ai(prompt):
    if not AI_API_KEY:
        return "No AI API key configured."
    url = "https://api.ollama.com/v1/generate"
    headers = {"Authorization": f"Bearer {AI_API_KEY}"}
    data = {"model": "cogent", "prompt": prompt}
    try:
        response = requests.post(url, json=data, headers=headers)
        if response.status_code == 200:
            return response.json().get("text", "")
        else:
            return f"AI Error {response.status_code}"
    except Exception as e:
        return f"AI Exception: {e}"

# ------------------- ROUTES -------------------

# Home
@app.route("/")
def home():
    return {"message": "Cogency Backend Online"}

# Signup
@app.route("/api/auth/signup", methods=["POST"])
def signup():
    data = request.json
    hashed_pw = bcrypt.hashpw(data["password"].encode(), bcrypt.gensalt())
    code = generate_friend_code()
    user = User(username=data["username"], email=data["email"], password=hashed_pw, friend_code=code)
    db.session.add(user)
    db.session.commit()
    return jsonify({"message": "User created", "friend_code": code})

# Login
@app.route("/api/auth/login", methods=["POST"])
def login():
    data = request.json
    user = User.query.filter_by(email=data["email"]).first()
    if user and bcrypt.checkpw(data["password"].encode(), user.password):
        return jsonify({"message": "Login successful", "friend_code": user.friend_code})
    return jsonify({"message": "Invalid credentials"}), 401

# Notes
@app.route("/api/notes/add", methods=["POST"])
def add_note():
    data = request.json
    note = Note(user_id=data["user_id"], title=data["title"], content=data["content"])
    db.session.add(note)
    db.session.commit()
    return jsonify({"message": "Note saved"})

@app.route("/api/notes/<int:user_id>")
def get_notes(user_id):
    notes = Note.query.filter_by(user_id=user_id).all()
    return jsonify([{"id": n.id, "title": n.title, "content": n.content} for n in notes])

# Study Sessions
@app.route("/api/study/create", methods=["POST"])
def create_study_session():
    data = request.json
    session = StudySession(session_name=data["session_name"], participants=str(data["participants"]))
    db.session.add(session)
    db.session.commit()
    return jsonify({"message": "Study session created", "session_id": session.id})

@app.route("/api/study/<int:session_id>")
def get_study_session(session_id):
    session = StudySession.query.get(session_id)
    if not session:
        return jsonify({"message": "Session not found"}), 404
    return jsonify({
        "session_name": session.session_name,
        "participants": session.participants
    })

# Cogent AI
@app.route("/api/ai", methods=["POST"])
def ai():
    data = request.json
    prompt = data.get("prompt", "")
    result = call_cogent_ai(prompt)
    return jsonify({"response": result})

# Subscription / Friend Code
@app.route("/api/subscription/activate", methods=["POST"])
def activate_subscription():
    data = request.json
    code = data.get("friend_code")
    user = User.query.filter_by(friend_code=code).first()
    if user:
        user.subscription_active = True
        db.session.commit()
        return jsonify({"message": f"Subscription activated for {user.username}"})
    return jsonify({"message": "Invalid friend code"}), 404

# ------------------- RUN -------------------
if __name__ == "__main__":
    app.run(debug=True)# Python-cogency-
A study app backend 
