# API Reference

Developer documentation for integrating with Journalit and extending functionality.

## 🔌 Plugin API Overview

Journalit provides several APIs for developers to extend functionality and integrate with external tools.

### Core APIs
- **Trade Data API** - Access and manipulate trade records
- **Account Management API** - Manage trading accounts and balances  
- **Analytics API** - Generate custom performance metrics
- **Settings API** - Manage plugin configuration
- **Event API** - React to plugin events and changes

## 📊 Trade Data API

### Accessing Trade Data

```typescript
// Get all trades
const trades = await this.plugin.tradeService.getAllTrades();

// Get trades by date range
const trades = await this.plugin.tradeService.getTradesByDateRange(
  startDate: Date,
  endDate: Date
);

// Get trades by symbol
const trades = await this.plugin.tradeService.getTradesBySymbol("EURUSD");
```

### Trade Object Structure

```typescript
interface Trade {
  id: string;
  symbol: string;
  direction: 'long' | 'short';
  entryPrice: number;
  exitPrice: number;
  quantity: number;
  entryTime: Date;
  exitTime: Date;
  pnl: number;
  commission: number;
  swap: number;
  setup: string;
  notes: string;
  psychology: PsychologyData;
  images: string[];
  customFields: Record<string, any>;
}
```

### Creating and Updating Trades

```typescript
// Create new trade
const newTrade = await this.plugin.tradeService.createTrade({
  symbol: "EURUSD",
  direction: "long",
  entryPrice: 1.0850,
  exitPrice: 1.0900,
  quantity: 10000,
  entryTime: new Date(),
  exitTime: new Date(),
  setup: "breakout",
  notes: "Clean breakout setup"
});

// Update existing trade
const updatedTrade = await this.plugin.tradeService.updateTrade(
  tradeId, 
  updatedData
);

// Delete trade
await this.plugin.tradeService.deleteTrade(tradeId);
```

## 💰 Account Management API

### Account Operations

```typescript
// Get all accounts
const accounts = await this.plugin.accountService.getAllAccounts();

// Create new account
const newAccount = await this.plugin.accountService.createAccount({
  name: "Demo Account",
  startingBalance: 10000,
  currency: "USD",
  type: "demo"
});

// Update account balance
await this.plugin.accountService.updateBalance(
  accountId, 
  newBalance, 
  "deposit"
);
```

### Account Object Structure

```typescript
interface Account {
  id: string;
  name: string;
  startingBalance: number;
  currentBalance: number;
  currency: string;
  type: 'live' | 'demo' | 'paper';
  broker: string;
  accountNumber?: string;
  isActive: boolean;
  createdAt: Date;
  updatedAt: Date;
}
```

## 📈 Analytics API

### Performance Calculations

```typescript
// Calculate basic metrics
const metrics = await this.plugin.analyticsService.calculateMetrics({
  accountId: "account-123",
  startDate: new Date("2024-01-01"),
  endDate: new Date("2024-12-31")
});

// Get win rate
const winRate = await this.plugin.analyticsService.getWinRate(
  trades, 
  filters?
);

// Calculate Sharpe ratio
const sharpeRatio = await this.plugin.analyticsService.getSharpeRatio(
  returns,
  riskFreeRate?
);
```

### Custom Metric Creation

```typescript
// Register custom metric
this.plugin.analyticsService.registerMetric({
  name: "customRisk",
  displayName: "Custom Risk Metric",
  calculation: (trades: Trade[]) => {
    // Your custom calculation logic
    return customValue;
  },
  format: "percentage"
});
```

## ⚙️ Settings API

### Managing Settings

```typescript
// Get plugin settings
const settings = this.plugin.settings;

// Update specific setting
await this.plugin.saveSettings({
  ...this.plugin.settings,
  customSetting: newValue
});

// Register new setting
this.plugin.registerSetting({
  id: "myCustomSetting",
  name: "My Custom Setting",
  desc: "Description of the setting",
  type: "text",
  default: "defaultValue"
});
```

## 🔔 Event API

### Event Listeners

```typescript
// Listen to trade events
this.plugin.on('trade:created', (trade: Trade) => {
  console.log('New trade created:', trade);
});

this.plugin.on('trade:updated', (trade: Trade, oldTrade: Trade) => {
  console.log('Trade updated:', trade);
});

this.plugin.on('account:balance-changed', (account: Account) => {
  console.log('Account balance changed:', account);
});
```

### Custom Events

```typescript
// Emit custom event
this.plugin.trigger('custom:event', {
  data: 'custom data',
  timestamp: new Date()
});

// Listen to custom event
this.plugin.on('custom:event', (data) => {
  // Handle custom event
});
```

## 🔌 External Integrations

### Webhook API

```typescript
// Register webhook endpoint
this.plugin.webhookService.register({
  name: "tradingview-alerts",
  url: "https://api.yourservice.com/webhook",
  events: ['trade:created', 'trade:closed'],
  authentication: {
    type: "bearer",
    token: "your-api-key"
  }
});
```

### CSV Export API

```typescript
// Custom CSV export
const csvData = await this.plugin.exportService.toCSV({
  trades: filteredTrades,
  fields: ['symbol', 'pnl', 'entryTime', 'exitTime'],
  customFields: true
});

// Save to file
await this.plugin.saveFile(csvData, 'custom-export.csv');
```

## 🎨 UI Extension API

### Custom Components

```typescript
// Register custom widget for dashboard
this.plugin.registerWidget({
  name: "customWidget",
  title: "My Custom Widget",
  component: MyCustomComponent,
  defaultSize: { width: 4, height: 3 },
  settings: {
    // Widget-specific settings
  }
});
```

### Custom Trade Fields

```typescript
// Add custom field to trade form
this.plugin.registerTradeField({
  name: "marketCondition",
  label: "Market Condition",
  type: "select",
  options: ["trending", "ranging", "volatile"],
  required: false,
  validation: (value) => {
    // Custom validation logic
    return true;
  }
});
```

## 📦 Plugin Development

### Plugin Structure

```
my-journalit-extension/
├── manifest.json
├── main.ts
├── src/
│   ├── api/
│   ├── components/
│   └── services/
└── package.json
```

### Example Plugin

```typescript
import { Plugin } from 'obsidian';
import { JournalitPlugin } from 'journalit';

export default class MyExtension extends Plugin {
  journalit: JournalitPlugin;

  async onload() {
    // Wait for Journalit to load
    this.journalit = this.app.plugins.plugins['journalit'];
    
    if (!this.journalit) {
      console.error('Journalit plugin not found');
      return;
    }

    // Register custom functionality
    this.journalit.registerWidget({
      name: "myWidget",
      component: MyWidgetComponent
    });

    // Listen to events
    this.journalit.on('trade:created', this.onTradeCreated.bind(this));
  }

  onTradeCreated(trade: Trade) {
    // Custom logic when trade is created
  }
}
```

## 🔒 Authentication API

### API Key Management

```typescript
// For external integrations requiring API access
const apiKey = await this.plugin.authService.generateAPIKey({
  name: "My Integration",
  permissions: ['read:trades', 'write:trades'],
  expiresIn: '30d'
});

// Validate API key
const isValid = await this.plugin.authService.validateAPIKey(apiKey);
```

## 📊 Data Export API

### Custom Export Formats

```typescript
// Register custom export format
this.plugin.registerExportFormat({
  name: "myCustomFormat",
  extension: "mcf",
  mimeType: "application/x-my-custom-format",
  exporter: async (trades: Trade[]) => {
    // Custom export logic
    return customFormattedData;
  }
});
```

### Bulk Data Operations

```typescript
// Bulk import trades
const importResult = await this.plugin.dataService.bulkImport({
  trades: tradeArray,
  validation: true,
  duplicateHandling: "skip"
});

// Bulk export
const exportData = await this.plugin.dataService.bulkExport({
  format: "json",
  dateRange: { start: startDate, end: endDate },
  includeImages: false
});
```

## 🧪 Testing API

### Mock Data Generation

```typescript
// Generate mock trades for testing
const mockTrades = this.plugin.testUtils.generateMockTrades({
  count: 100,
  dateRange: { 
    start: new Date("2024-01-01"),
    end: new Date("2024-12-31")
  },
  symbols: ["EURUSD", "GBPUSD", "USDJPY"]
});
```

## 📱 Mobile API

### Mobile-Specific Functions

```typescript
// Check if running on mobile
const isMobile = this.plugin.platform.isMobile;

// Mobile-optimized operations
if (isMobile) {
  // Use touch-friendly UI
  // Limit data processing
  // Enable offline mode
}
```

## 🆘 Error Handling

### API Error Types

```typescript
interface JournalitAPIError {
  code: string;
  message: string;
  details?: any;
}

// Error codes
enum ErrorCodes {
  TRADE_NOT_FOUND = "TRADE_NOT_FOUND",
  INVALID_DATA = "INVALID_DATA",
  PERMISSION_DENIED = "PERMISSION_DENIED",
  RATE_LIMITED = "RATE_LIMITED",
  SERVICE_UNAVAILABLE = "SERVICE_UNAVAILABLE"
}
```

### Error Handling Best Practices

```typescript
try {
  const trade = await this.plugin.tradeService.getTrade(tradeId);
} catch (error) {
  if (error.code === ErrorCodes.TRADE_NOT_FOUND) {
    // Handle trade not found
  } else if (error.code === ErrorCodes.PERMISSION_DENIED) {
    // Handle permission error
  } else {
    // Handle generic error
    console.error('Unexpected error:', error);
  }
}
```

## 📚 Code Examples

### Complete Integration Example

```typescript
// Complete example: Custom strategy analyzer
class StrategyAnalyzer {
  constructor(private plugin: JournalitPlugin) {}

  async analyzeStrategy(strategyName: string) {
    // Get trades for strategy
    const trades = await this.plugin.tradeService.getTradesBySetup(strategyName);
    
    // Calculate custom metrics
    const winRate = trades.filter(t => t.pnl > 0).length / trades.length;
    const avgWin = this.calculateAverageWin(trades);
    const avgLoss = this.calculateAverageLoss(trades);
    
    // Create custom report
    const report = {
      strategy: strategyName,
      totalTrades: trades.length,
      winRate: winRate * 100,
      profitFactor: avgWin / Math.abs(avgLoss),
      recommendations: this.generateRecommendations(trades)
    };
    
    // Save report
    await this.plugin.saveFile(
      JSON.stringify(report, null, 2),
      `strategy-analysis-${strategyName}.json`
    );
    
    return report;
  }
}
```

## 🔗 Resources

### Documentation Links
- **Plugin Development Guide**: In-depth plugin creation tutorial
- **API Changelog**: Track API changes and updates  
- **Code Examples Repository**: Complete example implementations
- **Community Plugins**: Browse community-created extensions

### Support Channels
- **Developer Discord**: #api-development channel
- **GitHub Issues**: Report API bugs and request features
- **API Documentation**: Always up-to-date API docs
- **Stack Overflow**: Tag questions with `journalit-api`

---

**Ready to build amazing integrations?** 🛠️

Join our [Discord developer community](https://discord.gg/AkSw3D9h8b) for API support and collaboration!