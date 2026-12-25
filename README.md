# SentinelAI

**AI-Powered Identity Document Screening, Risk Assessment & Audit System**

SentinelAI is an end-to-end identity and travel-document verification prototype built for Smart India Hackathon (SIH). It combines OCR, MRZ validation, face verification, tamper analysis, synthetic registry/watchlist checks, automated risk scoring, officer review, persistent case management, and blockchain-backed audit integrity in a single workflow.

> Built as a decision-support prototype for document screening and border-security style workflows using synthetic demo data.

---

## Why SentinelAI?

Manual identity verification at checkpoints can be slow, inconsistent, and difficult to scale.

SentinelAI demonstrates how multiple verification signals can be combined into one structured screening pipeline:

```text id="2ucq6a"
Document + Selfie
        ↓
OCR / Field Extraction
        ↓
MRZ Validation
        ↓
Document & Tamper Checks
        ↓
Face Verification
        ↓
Registry / Watchlist Check
        ↓
Risk Assessment
        ↓
Officer Review
        ↓
Persistent Decision
        ↓
Blockchain Audit
```

---

## Core Features

* Passport / identity-document upload
* OCR-based field extraction
* MRZ extraction and ICAO-style validation
* MRZ check-digit verification
* Document quality and authenticity checks
* Tamper and forensic signal analysis
* Selfie-to-document face verification
* Synthetic identity registry lookup
* Blacklist / watchlist detection
* Duplicate / mismatch detection
* Automated risk scoring
* Human-readable risk reasons
* Secondary-inspection recommendation
* Officer approval / rejection / review workflow
* Officer remarks and decision persistence
* Case reopening and retrieval
* Blockchain-based audit anchoring
* Audit integrity verification
* Graceful fallback when optional services are unavailable
* React-based officer dashboard
* FastAPI REST backend
* SQLite persistence layer

---

## Tech Stack

### Backend

* Python
* FastAPI
* SQLAlchemy
* SQLite
* RapidOCR / ONNX Runtime
* Face verification pipeline
* Pytest

### Frontend

* React
* TypeScript
* Vite

### Blockchain

* Solidity
* Hardhat
* Local Ethereum development network
* Canonicalized audit hashes

---

## System Architecture

```text id="ypf997"
┌───────────────────────────────┐
│        React Frontend         │
│        Vite + TypeScript      │
└──────────────┬────────────────┘
               │ REST API
               ▼
┌───────────────────────────────┐
│        FastAPI Backend        │
├───────────────────────────────┤
│ OCR / Field Extraction        │
│ MRZ Validation                │
│ Document Validation           │
│ Tamper Analysis               │
│ Face Verification             │
│ Registry / Watchlist Checks   │
│ Risk Engine                   │
└──────────────┬────────────────┘
               │
       ┌───────┴────────┐
       ▼                ▼
┌─────────────┐   ┌──────────────┐
│   SQLite    │   │   Hardhat    │
│ Persistence │   │ Audit Ledger │
└─────────────┘   └──────────────┘
```

---

## Verification Pipeline

A typical screening request performs the following:

1. Document upload
2. Image preprocessing and quality analysis
3. Document-type detection
4. OCR and field extraction
5. MRZ parsing and check-digit validation
6. Document consistency validation
7. Tamper / forensic analysis
8. Face comparison against selfie or camera input
9. Registry lookup
10. Watchlist / blacklist verification
11. Risk-score calculation
12. Recommendation generation
13. Case persistence
14. Officer decision
15. Blockchain audit anchoring

---

## Risk Assessment

SentinelAI combines multiple verification signals into a single backend risk result.

Example risk signals include:

| Signal                    | Effect                    |
| ------------------------- | ------------------------- |
| Valid MRZ                 | No additional risk        |
| Invalid MRZ / check digit | Risk increase             |
| OCR–MRZ mismatch          | Risk increase             |
| Expired document          | Risk increase             |
| Face mismatch             | Significant risk signal   |
| Document tampering        | Significant risk signal   |
| Watchlist hit             | High-priority risk signal |
| Database mismatch         | Risk increase             |

The final result includes:

```json id="g5rlmj"
{
  "score": 65,
  "level": "HIGH",
  "reasons": [
    "Face mismatch detected",
    "Watchlist match detected"
  ],
  "recommendation": "SECONDARY_INSPECTION"
}
```

The scoring logic is prototype logic intended for demonstration and is not a production immigration decision system.

---

## Human-in-the-Loop Decision Flow

SentinelAI does not treat automated screening as the final authority.

After analysis, an officer can review:

* extracted identity
* MRZ status
* face result
* tamper findings
* registry status
* watchlist result
* risk score
* risk reasons
* system recommendation

The officer can then record:

* `APPROVED`
* `REJECTED`
* `SECONDARY_INSPECTION`

Officer remarks and timestamps are persisted with the case.

---

## Blockchain Audit Layer

SentinelAI uses a local Hardhat-based blockchain audit layer to demonstrate tamper-evident case auditing.

Instead of storing sensitive case information directly on-chain, the system:

1. canonicalizes relevant case data
2. generates a cryptographic hash
3. anchors the hash through a smart contract
4. stores the transaction / audit metadata
5. verifies integrity by recomputing and comparing hashes

The screening pipeline continues operating even if the blockchain service is temporarily unavailable.

---

## Database

The application uses SQLite for prototype persistence.

Main entities include:

```text id="c41s4g"
verification_cases
persons
documents
watchlist
watchlist_checks
ocr_results
face_results
face_embeddings
tamper_results
blockchain_audits
```

The registry and watchlist data are synthetic demonstration records.

---

## Validation Status

The final integrated build has been validated with:

```text id="pmlnof"
Backend tests:            127 passed
Persistence/readiness:     19 passed
Contract tests:            12 passed
Real demo scenarios:        4 passed
E2E:                       Passed
Smoke tests:               Passed
Python compilation:        Passed
Frontend build:            Passed
Blockchain anchoring:      Passed
Audit integrity check:     Passed
```

The remaining hardware-dependent verification is physical webcam interaction in the target browser/environment.

---

## Demo Scenarios

### Clean Traveller

Expected behavior:

```text id="s5eiev"
MRZ: VALID
Face: MATCH
Watchlist: CLEAR
Tamper: CLEAR
Risk: LOW
Recommendation: APPROVAL / normal review
```

### Face Mismatch

Expected behavior:

```text id="6nuk1x"
Face: MISMATCH
Risk: Increased
Reason: Face verification failure
Recommendation: Additional review
```

### Watchlist Match

Expected behavior:

```text id="3jdw0t"
Watchlist: MATCH
Risk: HIGH
Priority: HIGH
Recommendation: SECONDARY INSPECTION
```

### Invalid / Tampered Document

Expected behavior:

```text id="x89on1"
Validation or Tamper Check: FAILED
Risk: Increased
Reason: Visible in risk breakdown
Recommendation: Manual review
```

---

## Localhost Quick Start (Windows PowerShell)

The commands below run the project directly from the downloaded/checked-out repository. Use the project root: the directory that contains `backend`, `blockchain`, `frontend`, and `scripts`.

For example:

```powershell
$PROJECT_ROOT = "C:\Users\<Windows-User>\Downloads\SentinelAI-main\SentinelAI-main"
cd $PROJECT_ROOT
```

Set `$PROJECT_ROOT` in each terminal (replace `<Windows-User>` and the path with the actual checkout location). For the checkout used in the local setup, the value may be:

```powershell
$PROJECT_ROOT = "C:\Users\Ashwin Rathinakumar\Downloads\SentinelAI-main\SentinelAI-main"
cd $PROJECT_ROOT
```

Before starting, confirm the root folder contains:

```powershell
Test-Path .\backend
Test-Path .\blockchain
Test-Path .\frontend
Test-Path .\scripts
```

All four checks should return `True`. Do not run the procedures from the nested `SenitalAI` or `SentinelAI` copies.

### Prerequisites

Install:

- Python 3.11 (recommended)
- Node.js 20.19+ or 22.12+
- npm
- Microsoft C++ Build Tools if pip cannot install a native package

Verify the tools:

```powershell
python --version
node --version
npm --version
```

PowerShell script execution can be enabled only for the current terminal:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

### 1. Create the Python environment

From the project root:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1

python -m pip install --upgrade pip setuptools wheel
python -m pip install -r backend\requirements.txt
python -m pip install requests
```

If `py -3.11` is unavailable:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip setuptools wheel
python -m pip install -r backend\requirements.txt
python -m pip install requests
```

Keep using Python 3.11/3.12 consistently; do not mix it with packages in another environment.

### 2. Install Node dependencies

In the same setup terminal:

```powershell
$PROJECT_ROOT = "C:\Users\Ashwin Rathinakumar\Downloads\SentinelAI-main\SentinelAI-main"
cd $PROJECT_ROOT

cd blockchain
npm ci
cd ..

cd frontend
npm ci
cd ..
```

Run the final `cd ..` so the terminal returns to the project root. In every terminal, set `$PROJECT_ROOT` to the same actual checkout path before running project commands.

### 3. Run with local blockchain

Use four terminals for the complete local setup. Keep terminals 1-3 open.

#### Terminal 1: local Hardhat node

```powershell
$PROJECT_ROOT = "C:\Users\Ashwin Rathinakumar\Downloads\SentinelAI-main\SentinelAI-main"
cd $PROJECT_ROOT
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\scripts\start-hardhat.ps1
```

Expected RPC address:

```text
http://127.0.0.1:8545
```

Do not close this terminal.

#### Terminal 2: deploy the contract and start the backend

Wait until Terminal 1 reports that its RPC server is running, then open another terminal:

```powershell
$PROJECT_ROOT = "C:\Users\Ashwin Rathinakumar\Downloads\SentinelAI-main\SentinelAI-main"
cd $PROJECT_ROOT
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
.\scripts\deploy-local.ps1
cd $PROJECT_ROOT
.\.venv\Scripts\Activate.ps1
.\scripts\start-backend.ps1
```

`deploy-local.ps1` changes the working directory internally. The explicit `cd $PROJECT_ROOT` ensures the backend script is found from the root.

Keep this terminal open. The backend should run at:

```text
http://127.0.0.1:8000
```

If `start-backend.ps1` reports stale `BLOCKCHAIN_*` variables or deployment environment overrides:

```powershell
Get-ChildItem Env:BLOCKCHAIN_* | ForEach-Object { Remove-Item "Env:$($_.Name)" }
.\.venv\Scripts\Activate.ps1
.\scripts\start-backend.ps1
```

#### Terminal 3: frontend

```powershell
$PROJECT_ROOT = "C:\Users\Ashwin Rathinakumar\Downloads\SentinelAI-main\SentinelAI-main"
cd $PROJECT_ROOT
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\scripts\start-frontend.ps1
```

Keep this terminal open and open:

```text
http://localhost:5173
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

#### Terminal 4: readiness check

After terminals 1-3 are running:

```powershell
$PROJECT_ROOT = "C:\Users\Ashwin Rathinakumar\Downloads\SentinelAI-main\SentinelAI-main"
cd $PROJECT_ROOT
.\.venv\Scripts\Activate.ps1
python scripts\check-demo.py --warmup
```

The first warmup can take several minutes while OCR/face models initialize.

### 4. Run without blockchain

If local contract setup is failing or blockchain audit is not needed, use only terminals 2 and 3:

Terminal 2:

```powershell
$PROJECT_ROOT = "C:\Users\Ashwin Rathinakumar\Downloads\SentinelAI-main\SentinelAI-main"
cd $PROJECT_ROOT
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
.\scripts\start-backend.ps1 -WithoutBlockchain
```

Terminal 3:

```powershell
$PROJECT_ROOT = "C:\Users\Ashwin Rathinakumar\Downloads\SentinelAI-main\SentinelAI-main"
cd $PROJECT_ROOT
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\scripts\start-frontend.ps1
```

Hardhat terminal 1 is not required in this mode.

### 5. Direct/backend-only commands

The scripts are convenient wrappers. The equivalent direct backend command is:

```powershell
$PROJECT_ROOT = "C:\Users\Ashwin Rathinakumar\Downloads\SentinelAI-main\SentinelAI-main"
cd $PROJECT_ROOT
.\.venv\Scripts\Activate.ps1
python -m uvicorn app.main:app --app-dir backend --host 127.0.0.1 --port 8000 --env-file backend\.env.audit-local
```

Without blockchain:

```powershell
$PROJECT_ROOT = "C:\Users\Ashwin Rathinakumar\Downloads\SentinelAI-main\SentinelAI-main"
cd $PROJECT_ROOT
.\.venv\Scripts\Activate.ps1
$env:BLOCKCHAIN_ENABLED = "false"
python -m uvicorn app.main:app --app-dir backend --host 127.0.0.1 --port 8000
```

Direct frontend command:

```powershell
$PROJECT_ROOT = "C:\Users\Ashwin Rathinakumar\Downloads\SentinelAI-main\SentinelAI-main"
cd (Join-Path $PROJECT_ROOT "frontend")
$env:VITE_API_URL = "http://127.0.0.1:8000"
npm.cmd run dev -- --host 127.0.0.1 --port 5173 --strictPort
```

Direct Hardhat command:

```powershell
$PROJECT_ROOT = "C:\Users\Ashwin Rathinakumar\Downloads\SentinelAI-main\SentinelAI-main"
cd (Join-Path $PROJECT_ROOT "blockchain")
npx.cmd hardhat node --hostname 127.0.0.1
```

Direct contract deployment/configuration from a separate terminal while Hardhat is running:

```powershell
$PROJECT_ROOT = "C:\Users\Ashwin Rathinakumar\Downloads\SentinelAI-main\SentinelAI-main"
cd (Join-Path $PROJECT_ROOT "blockchain")
npx.cmd hardhat run scripts/deploy.js --network localhost
npx.cmd hardhat run scripts/configure-local.js --network localhost
```

### 6. Ports and URLs

| Service | Address |
|---|---|
| Frontend | http://localhost:5173 |
| Backend | http://127.0.0.1:8000 |
| Backend health | http://127.0.0.1:8000/health |
| API documentation | http://127.0.0.1:8000/docs |
| Hardhat RPC | http://127.0.0.1:8545 |

### 7. Stop and restart

Stop each running service with `Ctrl+C` in its terminal.

If local Hardhat is restarted, redeploy/configure it and restart the backend. Restarting the local chain resets chain history; new audit operations should be performed after redeployment. A live same-chain deployment can reuse an existing contract.

Normal restart order:

1. Terminal 1: start Hardhat.
2. Terminal 2: deploy/configure and start the backend.
3. Terminal 3: start the frontend.

### 8. Practical demo images

Bundled test/demo images are in:

```text
C:\Users\Ashwin Rathinakumar\Downloads\SentinelAI-main\SentinelAI-main\backend\tests\demo_samples
```

Examples include `case1_valid_passport.png`, `case1_selfie_match.png`, `case5_face_mismatch_doc.png`, `case5_face_mismatch_selfie.png`, `astronaut_public_domain.png`, and `grace_hopper_public_domain.jpg`.

These are test fixtures/synthetic demos, not real identity documents or guaranteed face-recognition matches in every environment.

### 9. Troubleshooting

#### Backend port 8000 is refused or disconnected

Confirm the backend is listening:

```powershell
Get-NetTCPConnection -LocalPort 8000 -State Listen -ErrorAction SilentlyContinue
Invoke-RestMethod -Uri "http://127.0.0.1:8000/health"
```

If no listener exists, start the backend and keep the terminal open. Paste the terminal startup traceback if it exits.

#### OpenCV/cv2 circular-import or conflicting package error

The project should use only `opencv-python-headless`, not both headless and GUI OpenCV distributions:

```powershell
$PROJECT_ROOT = "C:\Users\Ashwin Rathinakumar\Downloads\SentinelAI-main\SentinelAI-main"
cd $PROJECT_ROOT
.\.venv\Scripts\Activate.ps1

python -m pip uninstall -y opencv-python opencv-python-headless
python -m pip install --force-reinstall --no-cache-dir opencv-python-headless==4.11.0.86
python -c "import cv2; print('cv2', cv2.__version__)"
```

Do not install `opencv-python` alongside `opencv-python-headless` unless there is a specific project need and package conflict resolution is understood.

#### Script is not recognized or working directory changed

Always return to the project root explicitly:

```powershell
$PROJECT_ROOT = "C:\Users\Ashwin Rathinakumar\Downloads\SentinelAI-main\SentinelAI-main"
cd $PROJECT_ROOT
Test-Path .\scripts\start-backend.ps1
Test-Path .\scripts\start-frontend.ps1
```

Both checks should return `True`.

#### RPC/contract deployment fails

Confirm the Hardhat terminal is running and test RPC:

```powershell
$body = '{"jsonrpc":"2.0","method":"eth_chainId","params":[],"id":1}'
Invoke-RestMethod -Uri "http://127.0.0.1:8545" -Method Post -ContentType "application/json" -Body $body
```

For detailed deployment output:

```powershell
$PROJECT_ROOT = "C:\Users\Ashwin Rathinakumar\Downloads\SentinelAI-main\SentinelAI-main"
cd (Join-Path $PROJECT_ROOT "blockchain")
npx.cmd hardhat run scripts/deploy.js --network localhost
```

---

## Project Structure

```text id="ee6gai"
SentinelAI/
│
├── backend/
│   ├── app/
│   │   ├── routers/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── database.py
│   │   ├── models.py
│   │   └── main.py
│   │
│   ├── tests/
│   └── requirements.txt
│
├── blockchain/
│   ├── contracts/
│   ├── scripts/
│   └── hardhat.config.js
│
├── frontend/
│   ├── src/
│   └── package.json
│
├── scripts/
│   ├── start-hardhat.ps1
│   ├── deploy-local.ps1
│   ├── start-backend.ps1
│   ├── start-frontend.ps1
│   ├── check-demo.py
│   └── verify-final-demo.py
│
├── INTEGRATION_REPORT.md
└── README.md
```

---

## Synthetic Demo Registry

The project intentionally uses synthetic identities and watchlist records for safe, reproducible testing.

It is **not connected to any live government, immigration, passport, law-enforcement, or border-security database**.

This design keeps the prototype demonstrable without exposing or depending on sensitive real-world datasets.

---

## Security & Privacy

Do not use this repository with:

* real passports
* real biometric data
* sensitive identity information
* production credentials
* confidential government records

A production deployment would require additional controls such as:

* authentication and authorization
* encrypted storage and transport
* secrets management
* access logging
* data-retention controls
* secure biometric handling
* regulatory and privacy compliance
* hardened infrastructure

---

## Limitations

* Registry and watchlist data are synthetic.
* Blockchain currently uses a local Hardhat environment.
* Hardhat chain history resets when the local node is restarted.
* Risk scoring is demonstration logic, not a certified decision model.
* Physical webcam behavior depends on browser and device permissions.
* The prototype is not connected to real government databases.

---

## Disclaimer

SentinelAI is a research, educational, and hackathon prototype.

It must not be used as the sole basis for immigration, border-control, law-enforcement, identity, or other high-impact decisions.

Automated verification outputs are intended to support human review, not replace it.

---

## Project Status

**Prototype: Complete**

**Integration: Validated**

**Local Demo: Ready**

**Public Deployment: Optional / Future Work**

---

## SentinelAI

**Document Verification → Identity Validation → Risk Assessment → Human Review → Persistent Decision → Blockchain Audit**
