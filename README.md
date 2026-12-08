# Smart Voting System

A local development project for an online voting interface. It combines a Next.js frontend, a Flask API, face verification and email OTP flows, a SQLite database, and optional Ethereum Sepolia integration.

> This is a development project. Do not use it to run a real election or store real voter data without a full security, privacy, accessibility, and operational review.

## Project structure

```text
smart_voting_system/
├── backend/
│   ├── api/
│   │   ├── app.py                 # Flask API, port 5000
│   │   ├── email_templates.py
│   │   ├── .env.example           # Backend environment template
│   │   ├── voting.db              # Local SQLite data (if present)
│   │   ├── faces/                 # Face images/model cache
│   │   ├── party_symbols/         # Candidate/party images
│   │   └── uploads/               # Uploaded files
│   └── services/
│       ├── blockchain.py          # Local hash-linked vote records
│       ├── ethereum.py            # Optional Sepolia integration
│       └── liveness.py            # Liveness checks
├── blockchain/
│   ├── contracts/Voting.sol
│   ├── scripts/deploy.py
│   └── requirements.txt           # Web3 dependency for deployment
├── frontend/
│   ├── app/                       # Next.js pages
│   ├── lib/firebase.ts            # Firebase client setup
│   └── package.json
├── check_system_status.py
└── SYSTEM_STATUS_REPORT.md
```

The existing `frontend/README.md` is the default Next.js starter document. This root README is the project-wide guide. Keep the frontend README for framework-specific notes or replace it with a short link back here. README files in `backend/api/venv/Lib/site-packages` belong to installed dependencies and are not project documentation.

## Requirements

- Python 3.10 or newer (use a version supported by the installed DeepFace/TensorFlow packages)
- Node.js and npm
- A webcam for face and liveness flows
- Optional: Firebase project settings, an SMTP app password, and Sepolia RPC, wallet, and contract settings

## Setup

### 1. Configure the backend

In PowerShell:

```powershell
cd backend/api
Copy-Item .env.example .env
```

Edit `backend/api/.env` and set a long random `JWT_SECRET_KEY`. Add SMTP settings if you want email OTP delivery. Keep `.env` private.

The API reads `FIREBASE_SERVICE_ACCOUNT_PATH` (default: `firebase-service-account.json`) when that file exists. Provide a service account file securely if your setup needs Firebase Admin authentication. Do not commit service-account JSON files or private keys.

Ethereum integration reads `ETH_RPC_URL`, `ETH_PRIVATE_KEY`, and `ETH_CONTRACT_ADDRESS`. Use a dedicated test wallet with Sepolia test funds; never use a wallet holding real assets.

The repository currently has no backend `requirements.txt`. Install the packages required by `backend/api/app.py` in a virtual environment, including Flask, Flask-CORS, OpenCV, NumPy, DeepFace, PyJWT, python-dotenv, Firebase Admin, and Web3. DeepFace may need additional platform-specific setup.

### 2. Configure the frontend

Create `frontend/.env.local` with the Firebase client settings used by `frontend/lib/firebase.ts`:

```dotenv
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=
```

Install dependencies with `npm install` if needed. The frontend currently calls the API at `http://localhost:5000`.

### 3. Run the services

Open two PowerShell windows from the project root.

Backend:

```powershell
cd backend/api
# Activate your virtual environment first, if you created one:
# .\venv\Scripts\Activate.ps1
python app.py
```

Frontend:

```powershell
cd frontend
npm install
npm run dev
```

Open the frontend at [http://localhost:3000](http://localhost:3000). The Flask API listens on port 5000.

Run the backend from `backend/api`; the app uses relative paths for its database and image folders.

## Useful commands

From `frontend/`:

```powershell
npm run dev
npm run build
npm run lint
```

For the Solidity contract, see `blockchain/contracts/Voting.sol`. Deployment instructions and prerequisites are in `blockchain/scripts/deploy.py`; deployments need Sepolia credentials and test ETH.

## Data and credentials

The backend stores local application data in SQLite and uses folders under `backend/api` for face images, party symbols, and uploads. Treat database files, face images, debug captures, `.env` files, Firebase service-account JSON, and wallet private keys as sensitive. Keep them out of source control and use synthetic data for local development.
