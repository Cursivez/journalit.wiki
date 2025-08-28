# Migration Guide

Import your existing trading data and transition from other trading journals to Journalit.

## Overview

Journalit supports importing trading data from various sources, making it easy to transition from spreadsheets, other trading journals, or broker platforms while preserving your historical performance data.

## Supported Import Sources

### Broker Platforms
- **MetaTrader 4/5** - Direct HTML report import
- **TradingView** - CSV trade list export
- **Interactive Brokers** - Flex query reports
- **TD Ameritrade** - thinkorswim trade history
- **E*TRADE** - Account activity reports
- **Fidelity** - Trade confirmation exports

### Trading Journal Software
- **Edgewonk** - CSV export/import
- **TraderSync** - Data export compatibility
- **TradeBench** - Migration assistance
- **MyFXBook** - CSV trade history
- **TradingDiary** - Custom import format

### Spreadsheet Sources
- **Excel/Google Sheets** - CSV export
- **Custom tracking sheets** - Field mapping
- **Manual trade logs** - Data transformation
- **Performance calculators** - Metric preservation

## Import Process

### Step 1: Export Your Data

**From Broker Platforms**
1. Log into your broker platform
2. Navigate to account history or trade reports
3. Select date range (all historical data recommended)
4. Export as CSV or download trade statements
5. Save files in a accessible location

**From Other Trading Journals**
1. Open your current trading journal software
2. Look for "Export" or "Backup" functionality
3. Export all trade data as CSV format
4. Include custom fields if available
5. Export any attached images or documents

**From Spreadsheets**
1. Open your Excel or Google Sheets file
2. Select all data including headers
3. Use "Save As" or "Download" as CSV
4. Ensure proper date and number formatting
5. Create separate files if you have multiple sheets

### Step 2: Prepare Your Data

**Required Fields**
Every import must include these minimum fields:
- Symbol or instrument name
- Entry date and time
- Exit date and time (for closed trades)
- Entry price
- Exit price (for closed trades)
- Quantity or position size
- Buy/Sell direction

**Optional Fields**
Include these fields when available:
- Commission and fees
- Stop loss and take profit levels
- Trade notes and comments
- Setup or strategy classification
- Images or chart screenshots

**Data Formatting**
- Dates: Use YYYY-MM-DD format
- Times: Use 24-hour format (HH:MM:SS)
- Numbers: Use decimal points (not commas)
- Currency: Exclude currency symbols
- Text: Remove special characters

### Step 3: Import Into Journalit

**Access Import Tool**
1. Open Journalit in Obsidian
2. Click the ribbon icon
3. Select "Import Trades" from menu
4. Choose "CSV Import" option

**Map Your Fields**
1. Upload your CSV file
2. Review field mapping interface
3. Map your columns to Journalit fields
4. Set data type for each field
5. Preview mapped data

**Validate and Import**
1. Review import preview
2. Check for data validation errors
3. Resolve any mapping issues
4. Execute the import process
5. Verify imported trade count

## Migration Scenarios

### Excel to Journalit

**Common Excel Structures**
```csv
Date,Symbol,Action,Quantity,Price,Total,Notes
2024-01-15,EURUSD,BUY,10000,1.0850,0,Good breakout setup
2024-01-15,EURUSD,SELL,10000,1.0900,500,Target reached
```

**Field Mapping**
- Date → Entry Date
- Symbol → Symbol
- Action → Direction (BUY=Long, SELL=Short for exit)
- Quantity → Position Size
- Price → Entry Price (first entry) / Exit Price (exit)
- Notes → Trade Notes

### MetaTrader Migration

**MT4/MT5 Report Format**
MetaTrader generates HTML reports with trade data:
1. In MT4/5, go to Account History tab
2. Right-click and select "Save as Report"
3. Choose detailed HTML report format
4. Use Journalit's MT report parser

**Automatic Processing**
- HTML report parsing extracts all trade data
- Automatic field mapping for MT format
- Commission and swap included
- Order comments preserved as notes

### TradingView Migration

**Trade List Export**
1. Open TradingView Pine strategy
2. Go to Strategy Tester tab
3. Click "List of Trades"
4. Export as CSV file
5. Import using standard CSV process

### Other Journal Software

**Edgewonk Migration**
1. Export all trades from Edgewonk as CSV
2. Use Edgewonk-specific import template
3. Custom fields automatically mapped
4. Screenshots require manual import

**TraderSync Migration**
1. Export trade history as CSV
2. Map TraderSync fields to Journalit
3. Import P&L and performance data
4. Recreate custom tags as needed

## Advanced Migration Features

### Batch Import Processing
- Import multiple CSV files simultaneously
- Combine data from different sources
- Deduplicate overlapping trades
- Merge partial trade data

### Data Transformation
- Currency conversion during import
- Time zone adjustment
- Date format standardization
- Custom calculation formulas

### Validation and Quality Control
- Duplicate trade detection
- Data consistency checks
- P&L calculation verification
- Missing data identification

## Common Migration Challenges

### Data Format Issues

**Date Format Problems**
```
Problem: MM/DD/YYYY vs DD/MM/YYYY confusion
Solution: Specify date format during import

Problem: Mixed date formats in same file
Solution: Standardize format before import
```

**Currency and Number Formats**
```
Problem: European format (1.234,56)
Solution: Convert to US format (1,234.56)

Problem: Currency symbols in price fields
Solution: Remove symbols, specify currency separately
```

### Missing Information

**Partial Trade Data**
- Entry without exit data (open positions)
- Missing commission information
- Incomplete time stamps
- No setup classification

**Resolution Strategies**
- Import open positions separately
- Estimate missing fees based on broker rates
- Use approximate times where needed
- Add setup classifications post-import

### Data Quality Issues

**Duplicate Detection**
Journalit identifies potential duplicates by:
- Exact symbol, date, time, and price matches
- Similar trades within short time periods
- Identical P&L amounts for different entries

**Inconsistent Data**
- Verify P&L calculations match
- Check for unrealistic prices or sizes
- Confirm date sequences are logical
- Validate total performance matches expectations

## Post-Migration Verification

### Data Integrity Checks
1. Compare total number of trades
2. Verify P&L totals match source
3. Check date ranges are complete
4. Confirm all symbols imported correctly
5. Test search and filtering functions

### Performance Validation
1. Compare key performance metrics
2. Verify win rate calculations
3. Check maximum drawdown figures
4. Confirm return percentages
5. Validate risk metrics

### Cleanup and Organization
1. Review and correct any data issues
2. Add missing setup classifications
3. Import and attach any saved charts
4. Configure account settings
5. Set up performance goals

## Migration Support

### Assisted Migration
For complex migrations, Journalit offers:
- One-on-one migration assistance
- Custom import script development
- Data quality assurance
- Performance verification

### Community Resources
- Migration templates library
- Field mapping guides
- Video tutorials
- Community forum support

---

**Ready to migrate your trading history?**

Start with a small subset of your data to test the import process, then proceed with your complete trading history once you've verified the mapping and format.

Migration preserves your valuable trading history while unlocking Journalit's advanced analytics and features.