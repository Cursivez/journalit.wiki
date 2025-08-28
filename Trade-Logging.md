# Trade Logging

Master the art of effective trade logging with Journalit's comprehensive trade entry system.

## 🎯 Trade Entry Methods

### Quick Trade Entry
The fastest way to log a completed trade:

1. **Ribbon Menu** → "New Trade"
2. **Command Palette** → `Ctrl/Cmd + P` → "Journalit: New Trade"
3. **Hotkey** → Set custom keyboard shortcut in settings

### Trade Form Fields

**Essential Information**
```
Symbol: EURUSD, AAPL, BTCUSD, etc.
Direction: Long (Buy) or Short (Sell)
Entry Price: Your fill price
Exit Price: Your closing price
Quantity: Position size (units, shares, lots)
Entry Time: When you opened the position
Exit Time: When you closed the position
```

**Additional Details**
```
Setup Type: Breakout, Pullback, Reversal, etc.
Risk/Reward: Planned R:R ratio
Stop Loss: Your stop level
Take Profit: Your target level
Commission: Trading costs
Swap/Interest: Overnight fees
```

---

## 📝 Trade Notes & Psychology

### Psychology Tracking

**Emotional State**
- Pre-trade mindset (confident, uncertain, FOMO)
- During trade emotions (patient, anxious, excited)
- Post-trade feelings (satisfied, regret, learning)

**Decision Quality**
```
Planning: How well did you plan this trade?
Execution: Did you follow your plan?
Exit: Was your exit well-timed?
Overall: Rate your trading discipline (1-10)
```

### Detailed Analysis

**Market Context**
- What was happening in the market?
- Key news events or announcements
- Technical setup and patterns
- Confluence factors

**Trade Rationale**
- Why did you take this trade?
- What was your thesis?
- Risk management considerations
- Expected outcomes

**Lessons Learned**
- What went right/wrong?
- What would you do differently?
- Key takeaways for future trades

---

## 📊 Advanced Trade Data

### Custom Fields

Create fields specific to your trading style:

**For Scalpers**
```
Session: London, New York, Asian
Spread: Entry spread in pips
Slippage: Fill vs intended price
Time in Trade: Duration in minutes
```

**For Swing Traders**
```
Market Regime: Trending, Ranging, Volatile
Fundamental Bias: Bullish, Bearish, Neutral
Catalyst: Earnings, News, Technical
Hold Duration: Days held
```

**For Options Traders**
```
Strategy: Iron Condor, Strangle, etc.
Implied Volatility: IV at entry/exit
Greeks: Delta, Gamma, Theta, Vega
Expiration: Days to expiration
```

### Automated Calculations

Journalit automatically calculates:
- **P&L** in account currency
- **Return %** on position size
- **Risk %** of account balance
- **R-Multiple** (actual vs planned R:R)
- **Commission %** impact on profits
- **Win/Loss** classification

---

## 🖼️ Visual Documentation

### Screenshots & Charts

**Attach Images**
- Entry and exit charts
- Trading platform screenshots
- News headlines or events
- Technical analysis drawings

**Image Organization**
- Automatic file naming
- Folder organization by date/symbol
- Thumbnail previews
- Full-screen viewing

### Drawing Tools Integration

**TradingView Integration**
- Export charts directly from TradingView
- Maintain drawing tools and indicators
- Link to TradingView ideas

**Platform Screenshots**
- MT4/MT5 charts
- Broker platform screenshots
- Order execution confirmations
- Account statements

---

## ⚡ Quick Entry Templates

### Pre-configured Templates

**Scalping Template**
```yaml
Asset Class: Forex
Timeframe: M1-M5
Risk: 0.5% of account
Typical R:R: 1:1 to 1:2
Session: Major overlaps
```

**Swing Trading Template**
```yaml
Asset Class: Stocks/Crypto
Timeframe: H4-D1
Risk: 1-2% of account
Typical R:R: 1:3 to 1:5
Hold Time: 2-14 days
```

**Options Template**
```yaml
Asset Class: Options
Strategy Type: Credit/Debit Spread
Risk: Defined risk strategies
Timeframe: 30-45 DTE
Management: 21 DTE or 50% profit
```

### Custom Templates

Create templates for your specific strategies:

1. **Settings** → **Journalit** → **Templates**
2. Click **"New Template"**
3. Configure default values
4. Save with descriptive name

---

## 🔄 Trade Lifecycle Management

### Trade States

**Planning Phase**
- Trade idea and setup identification
- Risk/reward planning
- Entry/exit criteria definition

**Execution Phase**
- Entry order placement
- Position monitoring
- Risk management adjustments

**Management Phase**
- Partial profit taking
- Stop loss adjustments
- Position sizing changes

**Closing Phase**
- Final exit execution
- Post-trade analysis
- Performance review

### Partial Closes

Track complex trade management:

```
Initial Position: 10,000 units EURUSD @ 1.0800
First Partial: 3,000 units @ 1.0850 (+50 pips)
Second Partial: 4,000 units @ 1.0900 (+100 pips)
Final Exit: 3,000 units @ 1.0780 (-20 pips)
Net Result: +130 pips total
```

---

## 📈 Performance Analytics

### Real-time Metrics

**As you log trades, see:**
- Updated win rate percentage
- Average win/loss amounts
- Best and worst trades
- Current drawdown status
- Monthly performance trends

### Trade Quality Scoring

Journalit scores each trade on:
- **Execution Quality** (1-10)
- **Risk Management** (followed rules?)
- **Market Timing** (good entry/exit?)
- **Overall Discipline** (stuck to plan?)

---

## 🛠️ Advanced Features

### Batch Import

**CSV Import**
- Import multiple trades from spreadsheet
- Map columns to Journalit fields
- Validate data before import
- Duplicate detection

**MT5 Integration**
- Automatic trade sync via FTP
- Real-time position updates
- Historical trade import
- Account balance sync

### Trade Linking

**Related Trades**
- Link trades in the same setup
- Track strategy variations
- Compare similar market conditions
- Portfolio-level analysis

**Trade Series**
- Multiple entries in same position
- Dollar-cost averaging
- Pyramid building
- Scale-in/scale-out strategies

---

## ⚙️ Settings & Preferences

### Trade Entry Settings

```
Settings → Journalit → Trade Entry

Required Fields: Symbol, Entry, Exit, Quantity
Optional Fields: Setup, Psychology, Images
Default Values: Risk %, Commission rates
Auto-calculations: Enable P&L, R:R, Risk%
```

### Display Preferences

```
Date Format: MM/DD/YYYY, DD/MM/YYYY, YYYY-MM-DD
Time Format: 12-hour, 24-hour
Currency: Account base currency
Number Format: Decimal places, thousand separator
```

---

## 🆘 Troubleshooting

### Common Issues

**Trade Won't Save**
- Check all required fields are filled
- Verify dates/times are valid
- Ensure quantity is positive number
- Check price format (use decimals, not commas)

**Calculations Look Wrong**
- Verify entry/exit prices are correct
- Check position direction (long/short)
- Confirm quantity and price units match
- Review commission and swap entries

**Images Won't Attach**
- Check file format (PNG, JPG, GIF)
- Ensure file size under 10MB
- Verify file permissions
- Try different file location

### Advanced Troubleshooting

**Export Trade Data**
```
Settings → Journalit → Data → Export Trades → CSV
```

**Clear Trade Cache**
```
Settings → Journalit → Advanced → Clear Trade Cache
```

**Validate Trade Data**
```
Settings → Journalit → Data → Validate Data Integrity
```

---

## 📱 Mobile Trade Logging

### Mobile-Optimized Interface

- **Touch-friendly forms** with large input fields
- **Voice notes** for psychology tracking
- **Photo capture** directly from your phone
- **Quick templates** for fast entry
- **Offline capability** - sync when connected

### Best Practices on Mobile

1. **Use templates** for faster entry
2. **Voice notes** for detailed analysis
3. **Photos** instead of screenshots when possible
4. **Short sessions** - log immediately after trades
5. **Sync regularly** to avoid data loss

---

**Ready to start logging like a pro?** 📝

Next: Explore [Analytics](Analytics) to turn your trade logs into actionable insights!