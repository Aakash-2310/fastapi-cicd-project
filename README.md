# FastAPI CI/CD Sample Project

## Run locally
pip install -r requirements.txt
uvicorn app.main:app --reload

## CI/CD
GitHub Actions automatically:
- installs dependencies
- runs tests
