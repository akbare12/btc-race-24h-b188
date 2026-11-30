# Vol-Scaled True-Anchor Washout Sniper V170-24h — BTC race bot (btc-race-24h-20261130-0200)

Vol-scaled true-anchor washout sniper for the 24h BTC race. It waits for a deep, volatility-scaled dip below a true anchor (the lower of the first open and the 360-bar SMA), latches the arming setup until the trough-plus-rebound trigger fires, then scales in one $187 chunk per bar over 3 stages. Exits use a positive-SL hard stop, a take-profit, and a trailing stop that arms at +130 bps peak gain. A $1.50 micro-buy at bar 1436 fires only if no trade filled yet.

## Parameters

- k_vol 3.8, anchor offset -79, TP +248 bps, SL 145 bps (stored positive, exit when gain <= -SL)
- chunk $187/bar, 3 stages, trough wait 8 bars, rebound >= +20 bps, r5 > 0, r30 >= -40 bps
- trailing +130/+80 bps, cooldown 120 bars, entry window bars 60-1350, max 2 shots
- buy max_slippage_bps 30, sell max_slippage_bps 100, sell-all uses full held qty
- insurance micro-buy $1.50 at bar 1436 when zero trades filled
- latch arming: once armed the setup stays alive until the trigger fires; the latch resets only on a sell fill (staging abandon after 10 bars without a stage-1 fill also resets the latch)
- staging branch has no `!holding` condition; the holding branch checks exits first and falls through to staging; stage fills are matched by explicit client_id

## Grade-local

- Net PnL: +$8.003497 USDC
- Trades: 4, win rate: 100%, max drawdown: 0.53%, rejected: 0, fee: $0.452093
