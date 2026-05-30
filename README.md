# WNBA Elite Prop + Moneyline Engine v1.1

Streamlit/Railway-ready WNBA engine for Points, Rebounds, Assists, and Moneyline.

## Run locally
```bash
pip install -r requirements.txt
streamlit run app.py
```

## Railway start command
```bash
streamlit run app.py --server.address=0.0.0.0 --server.port=$PORT
```

## Optional secrets
- `ODDS_API_KEY` for sportsbook moneyline odds.

## v1.1 upgrades
- Verified Underdog Matching 2.0
- WNBA-only prop filtering
- PTS/REB/AST market lock
- Underdog debug table
- Manual injury ripple controls
- Team moneyline injury adjustments
- Defense vs position Guard/Wing/Post engine
- Minutes confidence gate
- Official Best Bets filter: probability, edge, data score, and safe minutes
