# Features: Custom Fields

Personalize your trading data collection with flexible custom fields that adapt to your specific trading style and requirements.

## Overview

Custom fields allow you to extend Journalit's default trade tracking capabilities with data points that matter to your specific trading approach. Whether you're tracking market sentiment, news events, or proprietary indicators, custom fields provide the flexibility to capture any information you need.

## Field Types

### Text Fields
- **Short Text** - Single-line text for symbols, setups, or brief notes
- **Long Text** - Multi-line text areas for detailed analysis
- **Rich Text** - Formatted text with markdown support
- **Tags** - Comma-separated labels for categorization

### Numeric Fields
- **Integer** - Whole numbers for counts or ratings
- **Decimal** - Precise numbers for prices or percentages
- **Currency** - Monetary values with currency formatting
- **Percentage** - Values displayed as percentages

### Selection Fields
- **Dropdown** - Single selection from predefined options
- **Multi-select** - Multiple selections from option list
- **Radio Buttons** - Single choice from visible options
- **Checkboxes** - Multiple boolean selections

### Date and Time
- **Date** - Calendar date picker
- **Time** - Time selection
- **DateTime** - Combined date and time
- **Duration** - Time intervals or periods

### Advanced Types
- **File Upload** - Attach documents, images, or files
- **URL** - Links to external resources
- **Color** - Color picker for visual categorization
- **Rating** - Star or numeric rating systems

## Configuration Options

### Field Properties
**Basic Settings**
- Field name and display label
- Help text and descriptions
- Required vs optional designation
- Default values
- Field ordering and grouping

**Validation Rules**
- Minimum and maximum values
- Text length restrictions
- Format validation (email, URL, etc.)
- Custom validation expressions
- Error message customization

**Display Options**
- Field visibility conditions
- Form layout positioning
- Mobile display optimization
- Export formatting preferences

### Conditional Logic

**Show/Hide Fields**
Based on other field values:
```
If "Asset Class" = "Options"
  Show: "Strike Price", "Expiration Date", "Greeks"
  Hide: "Swap", "Dividend"

If "Trade Type" = "Scalping" 
  Show: "Session", "Spread (pips)"
  Hide: "Fundamental Analysis"
```

**Dynamic Options**
Populate dropdown options based on selections:
```
If "Market" = "Forex"
  Symbol Options: EURUSD, GBPUSD, USDJPY...

If "Market" = "Stocks"  
  Symbol Options: AAPL, GOOGL, MSFT...
```

## Trading Style Examples

### Scalping Setup
```yaml
Session:
  Type: Dropdown
  Options: [London, New York, Tokyo, Sydney, Overlap]
  Required: true

Spread (pips):
  Type: Decimal
  Min: 0.1
  Max: 50
  Required: true

Time in Trade:
  Type: Duration
  Format: Minutes
  Default: 5
```

### Swing Trading Setup
```yaml
Catalyst:
  Type: Multi-select
  Options: [Earnings, FDA Approval, Economic Data, Technical Breakout]
  
Market Sentiment:
  Type: Rating
  Scale: 1-10 (Bearish to Bullish)
  
Fundamental Score:
  Type: Rating
  Scale: 1-5 stars
```

### Options Trading Setup
```yaml
Strategy Type:
  Type: Dropdown
  Options: [Long Call, Long Put, Iron Condor, Credit Spread, etc.]
  
Strike Price:
  Type: Currency
  Required: true
  
Days to Expiration:
  Type: Integer
  Min: 1
  Max: 365
  
IV Rank:
  Type: Percentage
  Min: 0%
  Max: 100%
```

## Data Management

### Field Groups
Organize related fields into logical groups:

**Market Context Group**
- Economic events
- Market volatility
- News sentiment
- Sector rotation

**Technical Analysis Group**
- Support/resistance levels
- Indicator signals
- Pattern recognition
- Volume analysis

**Risk Management Group**
- Position sizing rationale
- Risk/reward calculation
- Stop loss reasoning
- Profit target methodology

### Import/Export

**CSV Mapping**
- Map custom fields to CSV columns
- Handle data type conversions
- Validate imported values
- Error reporting and correction

**Template Sharing**
- Export field configurations
- Import community templates
- Version control for field schemas
- Backup and restore capabilities

## Analytics Integration

### Custom Reporting
Generate reports using custom field data:
- Performance by custom categories
- Correlation analysis with custom metrics
- Custom field distribution charts
- Trend analysis over time

### Filtering and Sorting
Use custom fields for advanced filtering:
- Filter trades by custom field values
- Sort trade logs by custom metrics
- Create custom saved filters
- Export filtered datasets

### Dashboard Widgets
Display custom field analytics:
- Custom field summary cards
- Performance by custom categories
- Custom field trend charts
- Goal tracking for custom metrics

## Best Practices

### Field Design
1. **Keep it simple** - Only add fields you'll consistently use
2. **Use clear labels** - Make field names self-explanatory
3. **Provide help text** - Guide users on expected input
4. **Set appropriate defaults** - Reduce data entry effort
5. **Group related fields** - Organize logically for better UX

### Data Quality
1. **Use validation rules** - Prevent invalid data entry
2. **Make key fields required** - Ensure critical data is captured
3. **Regular data review** - Check for inconsistent entries
4. **Standardize options** - Use dropdowns for consistency
5. **Document field meanings** - Maintain field definitions

### Performance Considerations
1. **Limit field count** - Too many fields slow down forms
2. **Use appropriate types** - Choose the most efficient field type
3. **Index searchable fields** - Improve query performance
4. **Regular cleanup** - Remove unused or obsolete fields
5. **Optimize mobile display** - Consider mobile form layout

## Technical Implementation

### Field Storage
Custom fields are stored as JSON metadata:
```json
{
  "customFields": {
    "marketSentiment": 7,
    "catalyst": ["earnings", "technical_breakout"],
    "timeInTrade": 15,
    "spreadPips": 1.2
  }
}
```

### API Access
Access custom fields via API:
```typescript
// Get custom field value
const sentiment = trade.customFields.marketSentiment;

// Set custom field value
trade.customFields.catalyst = ["earnings"];

// Validate custom field data
const isValid = validateCustomFields(trade.customFields);
```

### Search and Filter
Query trades by custom fields:
```typescript
// Filter by custom field
const scalps = trades.filter(t => 
  t.customFields.session === "London"
);

// Sort by custom field
trades.sort((a, b) => 
  a.customFields.marketSentiment - b.customFields.marketSentiment
);
```

## Migration and Backup

### Field Schema Changes
Handle field modifications safely:
- Version custom field schemas
- Migrate existing data when fields change
- Provide rollback capabilities
- Maintain data integrity during updates

### Data Portability
Ensure custom field data remains accessible:
- Export custom fields with trade data
- Import custom field configurations
- Cross-platform compatibility
- Long-term data preservation

---

**Ready to customize your trading data collection?**

Custom fields provide the flexibility to capture any trading information that matters to your strategy. Start with a few key fields and expand as your needs grow.

Next: Explore [Performance Tracking](Features:-Performance-Tracking) to monitor your custom metrics and goals.