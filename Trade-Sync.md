# Trade Sync

Here's the thing about Trade Sync, it's your secret weapon for never having to manually log trades again. Instead of copying data from broker reports into your journal, the system automatically pulls your completed trades from the backend server and creates beautiful markdown files in your vault.

*NOTE: We currently ONLY support MetaTrader 5 reports in ENGLISH. More platforms/broker support will be added in the future*

## How It Actually Works

Don't worry about the technical complexity, Trade Sync handles everything behind the scenes. Here's what happens when you hit that sync button:

**Step 1: Fresh Data Fetch**
The system first triggers your FTP server to pull the latest trade reports from MetaTrader. This ensures you're getting the most current data, not yesterday's trades.

**Step 2: Smart Trade Detection**
Instead of blindly importing everything, Trade Sync is intelligent. It scans through all your trades and filters out ones you already have in your vault. No duplicates, no mess.

**Step 3: Lightning-Fast File Matching**
Here's where things get clever - Trade Sync builds an in-memory cache of all your existing trade files. When it encounters a new trade, it can instantly check if you already have a matching file based on symbol, entry time, and price. We're talking milliseconds, not minutes.

**Step 4: Account Management**
When Trade Sync discovers trades from a new MetaTrader account, it doesn't just dump them in a folder labeled "Unknown Account." Instead, it opens a smart dialog asking you to either create a new account profile or link the trades to an existing one. You stay in control.

**Step 5: Perfect File Creation**
Every synced trade becomes a properly formatted markdown file with complete frontmatter, positioned in the right week folder, with the correct naming convention. No manual file organisation required.

## Why You'll Love Automated Trade Logging

**Never Miss a Trade Again**
You know that feeling when you realize you forgot to log a trade from last week? That's gone forever. Trade Sync runs automatically every hour, so every trade gets captured.

**Zero Data Entry**
Stop typing entry prices, exit prices, lot sizes, and timestamps. Trade Sync pulls this data directly from MetaTrader with perfect accuracy. No more typos in your P&L calculations.

**Consistent File Organization**
Instead of having some trades in January folders and others scattered around, Trade Sync follows your vault's structure religiously. Every file lands in the correct year/month/week/trades folder automatically.

**Smart Updates**
When an open trade finally closes, Trade Sync doesn't create a new file - it intelligently updates your existing file with the exit data and final P&L. Your trade history stays clean and connected.

## Setting Up Trade Sync (The Easy Way)

**Step 1: Get Your FTP Credentials**
Open Journalit settings and navigate to the Backend Integration section. Click "Create FTP Credentials" - the system generates a unique username and password for your MetaTrader connection.

**Step 2: Connect MetaTrader**
In your MetaTrader terminal, set up FTP publishing with the credentials from Step 1. Point it to `159.69.105.33:2121` and enable automatic report uploads.

**Step 3: Enable Sync**
Back in Journalit settings, toggle on "Enable Trade Sync." The system immediately starts watching for your trade reports.

**Step 4: Run Your First Sync**
Click "Force Sync" to pull any existing trades. Watch as your vault populates with perfectly formatted trade files, each one containing complete entry/exit data, P&L calculations, and account information.

## Pro Tips for Power Users

**Batch Processing Intelligence**
Trade Sync processes trades in batches of 500 to keep your vault responsive. If you have thousands of historical trades, don't worry - it will auto-continue until everything is imported.

**Account Linking Strategy**
When Trade Sync detects a new MetaTrader account, choose "Link to Existing" if you already have an account page for that broker. This keeps all your performance metrics connected properly.

**Cache Optimization**
The system builds a cache of your trade files for ultra-fast lookups. If you notice sync getting slower, restart Obsidian to rebuild the cache from scratch.

**Review Auto-Creation**
Enable "Auto-create DRC on first trade" and "Auto-create Weekly Review on first trade" in settings. Trade Sync will automatically generate your review templates when new trading periods begin.

## When Things Don't Go According to Plan

**"No New Trades Found"**
This usually means your FTP reports haven't updated yet. Check that MetaTrader is actively publishing reports and that you've made some trades since the last sync.

**Duplicate Account Detection**
If Trade Sync keeps asking about the same account, it means the display names don't match exactly. Use the account management dialog to standardize naming across all your MetaTrader accounts.

**Missing Exit Data**
For trades that are still open, Trade Sync creates the file with entry data only. When you close the position, the next sync automatically updates the file with exit prices and final P&L.

**Authentication Errors**
Instead of panicking about 401 errors, just re-authenticate in the plugin settings. Your JWT token probably expired, which happens every few weeks for security.

## Making Trade Sync Work for You

The real power comes from setting it up once and forgetting about it. Enable auto-sync, connect your MetaTrader accounts, and let the system handle the boring data entry work.

You'll spend your time analysing trades and improving your strategy instead of copying numbers from one screen to another. That's the whole point - automate the tedious stuff so you can focus on becoming a better trader.

Trade Sync turns your vault into a living record of your trading activity, with every position automatically documented, organised, and ready for analysis. No more excuses about incomplete data or missing trades.