# Investment Platform

A full-stack academic project for exploring portfolios on the Tunisian stock market. An investor can compare allocations, inspect portfolio performance and ask questions about financial documents.

## How it works

| Module | Responsibility |
| --- | --- |
| `portopt/advisor` | Investor, manager and administrator accounts, holdings and financial report processing |
| `portopt/recommendations` | Estimate asset returns and covariance, simulate allocations and compare risk-adjusted returns |
| `portopt/graph` | Compute portfolio value and changes over time for the dashboard |
| `portopt/chatbot` | Retrieve document passages with FAISS and use Gemini to answer questions |
| `graph/frontend` | Next.js interface for sign-in, portfolio exploration and analytics |

The optimization code uses the Sharpe ratio to compare excess return per unit of volatility. The FRED integration uses a US Treasury rate as a proxy and falls back to 2%. This modeling assumption matters when interpreting results for Tunisian assets.

## Local setup

Use Python 3.11, PostgreSQL, Node.js 22 and npm. Create an empty PostgreSQL database named `invest` with a dedicated local user. Run these commands from the repository root in a Bash shell.

~~~bash
cd portopt
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
python -c "import secrets; print(secrets.token_urlsafe(64))"
~~~

Put the generated value in `DJANGO_SECRET_KEY` inside the local `.env`. Set the database user and password. Configure a reCAPTCHA v2 checkbox key pair for localhost for the sign-in flow. Keep the private key on the server.

~~~bash
python manage.py check
python manage.py migrate
python manage.py runserver
~~~

In another terminal at the repository root, configure the frontend.

~~~bash
cd graph/frontend
cp .env.example .env.local
# Set NEXT_PUBLIC_RECAPTCHA_SITE_KEY to the public site key.
npm ci
npm run dev
~~~

Open http://localhost:3000/login. The API runs at http://localhost:8000.

## Data and limitations

This source release excludes market datasets, account records, reports, trained models and vector indexes. An empty database has no investor accounts or positions. Use synthetic fixtures for demonstrations.

- Charts read `portopt/media/stock.csv`. Recommendations use `stock_tn.csv` and `all_80_companies_with_sectors.xlsx` in the same directory. Check the parsers before supplying licensed or synthetic data.
- For document chat, place approved UTF-8 text files in `docs for chat/` at the project root and run `python build_vitor.py` from `portopt/`. Load only indexes you built yourself. The index uses Python pickle. Configure `GEMINI_API_KEY` and verify model availability before use. Excerpts may be sent to the provider.
- The source illustrates an academic prototype. Review authentication, access controls, dependencies and data licensing before deployment. Outputs are simulations and carry no investment recommendation.
