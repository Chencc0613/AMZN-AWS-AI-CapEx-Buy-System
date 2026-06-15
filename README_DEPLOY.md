# AMZN AWS + AI CapEx Buy System

Streamlit Cloud deployment package.

## Files

- `streamlit_app.py` — Streamlit UI
- `amzn_aws_ai_buy_system.py` — AMZN core model
- `requirements.txt` — dependencies
- `.streamlit/config.toml` — dark mobile-friendly theme

## Local run

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

## Streamlit Cloud

Main file path:

```text
streamlit_app.py
```

Recommended Python version: 3.11 or 3.12.

No `pandas_datareader` and no FRED dependency.

## Model focus

AMZN-specific drivers:

- AWS Growth
- AI CapEx Efficiency
- Trainium / Inferentia / Bedrock
- Retail / Advertising / Prime cash flow
- Operating Margin / FCF
- Debt / CapEx pressure
- Valuation / Macro

Manual execution only. This app does not place orders.
