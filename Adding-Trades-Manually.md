# Adding Trades Manually

Here's the thing about manual trade entry - it's your safety net for when the automated sync doesn't catch everything, or when you're trading on platforms that don't connect to MetaTrader. The trade form in Journalit is designed to be fast and intuitive, but there are some tricks to make it even more efficient.

## Opening the Trade Form

You've got two main ways to add a manual trade:

1. **From the Dashboard**: Hit the "Add Trade" button in the top toolbar
2. **From a Trade Note**: Use the "Add Trade" button when you're viewing an existing trade note

Don't worry about which method you choose - they both open the same comprehensive form that adapts to whatever asset type you're trading.

## The Three-Tab System

Instead of cramming everything into one overwhelming form, Journalit breaks manual entry into three focused tabs:

### Basic Tab - The Essentials
This is where you'll spend most of your time. It contains everything you need for a complete trade:

- **Asset Type** - Choose from stocks, options, futures, forex, crypto, or CFDs. This choice changes what fields appear next, so pick this first
- **Account** - Select which trading account(s) this trade belongs to. You can assign trades to multiple accounts if you're scaling in across different brokers
- **Ticker/Symbol** - The instrument you traded. Journalit remembers your previous entries and lets you create new ones on the fly
- **Direction** - Long or short (this auto-fills for options based on call/put selection)
- **Entry/Exit Details** - Prices, position size, and timing. You can use either simple single-entry fields or the advanced multi-entry system for scaling strategies

The form automatically calculates your P&L as you type, including commission and fees. You'll see your profit/loss update in real-time, which is great for catching data entry mistakes.

### Details Tab - The Context
Here's where you add the strategic context that makes your journal valuable:

- **Trading Setup** - Which strategy or setup you used. Create new setups directly in the form
- **Mistakes** - If something went wrong, tag the specific errors. This builds your mistake database over time
- **Thesis** - Your reasoning for the trade. Keep it concise but specific
- **Images** - Screenshots of charts, level 2 data, or trade confirmations
- **Tags** - Custom tags for filtering and analysis later

### Advanced Tab - The Extras
This tab contains custom fields you've defined, plus any asset-specific details like:

- Options: Strike price, expiration, contract size
- Futures: Dollar-per-point values, tick sizes
- Forex: Lot sizes, pip values
- Crypto: Exchange details, trading pairs

## Smart Field Behavior

The form adapts based on your choices, which speeds up entry significantly:

**Asset-Specific Fields**: Choose "options" and you'll see strike price and expiration fields. Choose "forex" and you get lot sizes and pip values instead.

**Auto-Complete Everywhere**: The ticker field, account selection, setups, and mistakes all remember your previous entries. Just start typing and pick from the dropdown, or type something new to create it.

**Smart Defaults**: For futures contracts, if you've entered the dollar-per-point value for a symbol before, it automatically fills in when you select that symbol again.

**Direction Logic**: For options, your direction (long/short) automatically sets based on whether you choose call or put. For other assets, you select long/short directly.

## Entry Methods: Simple vs Advanced

You've got two ways to enter your price and timing data:

**Simple Entry** (default): Single entry price, single exit price, total position size. This covers 90% of trades and keeps data entry fast.

**Advanced Entry**: Multiple entries and exits with different prices and sizes. Perfect for scaling strategies or complex position management.

Switch between modes using the toggle in the entry/exit section. Don't overthink this choice - you can always edit trades later if you need to add more detail.

## P&L Calculation Modes

Here's something that trips up new users: Journalit can calculate your P&L automatically or let you enter it directly.

**Calculated Mode** (recommended): Enter your prices and position size, and Journalit calculates P&L including commission and fees. This catches math errors and keeps everything consistent.

**Direct Entry Mode**: Just type in your final P&L. Useful when you have complex trades where the math is easier to do in your head or on your broker's platform.

For trades synced from MetaTrader, the form locks into direct entry mode to preserve the exact P&L from your broker.

## Image Upload Strategy

Instead of taking screenshots after the fact, develop a habit of capturing images during the trade:

- **Entry screenshots**: Price action, support/resistance levels, your reasoning
- **Exit screenshots**: What triggered your exit, any price action worth noting
- **Trade confirmations**: From your broker platform

The form organizes images automatically into folders by date and ticker. You can drag-and-drop multiple images at once, and they'll be properly named and stored.

## Validation and Error Prevention

The form won't let you save incomplete trades. Required fields are marked with red asterisks, and you'll see error counts on each tab if something's missing.

Pay attention to the error indicators - they show up as red numbers on the tab labels. Fix errors on the Basic tab first, since those fields are required for P&L calculation.

## Time-Saving Shortcuts

**Missed Trades Toggle**: At the top of the Basic tab, there's a "Missed Trade" toggle. Use this for setups you should have taken but didn't. It changes the file naming and organization.

**Account Memory**: The form remembers your last-used account and asset type, so subsequent trades start with sensible defaults.

**Custom Options**: When you create new setups, mistakes, or tickers, they're automatically saved for future trades. No need to recreate common entries.

**Bulk Data**: You can assign the same trade to multiple accounts, or tag it with multiple setups if it fits several patterns.

## Common Workflow Tips

**Start with the basics**: Asset type → Account → Ticker → Direction. Everything else flows from these core choices.

**Price entry tip**: For crypto or forex, you might need more decimal places. The form adapts automatically based on the asset type.

**Multi-timeframe notes**: Use the thesis field to note different timeframe perspectives (e.g., "Daily uptrend, 4H pullback, 15M entry signal").

**Mistake tracking**: Be honest about errors. The form makes it easy to tag multiple mistakes per trade, which helps you spot patterns over time.

## After You Submit

Once you save the trade, Journalit handles the background work:

- Updates your account balances automatically
- Generates appropriate tags based on the trade data
- Creates the trade note file with proper naming
- Links everything together for reporting and analysis

The trade immediately appears in your dashboard and becomes part of all your performance metrics. You can always edit it later if you need to add notes or correct details.

Remember - the goal isn't perfect data entry on every trade. It's building consistent habits that give you the insights you need to improve your trading over time.