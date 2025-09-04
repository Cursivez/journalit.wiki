# Frequently Asked Questions

Get quick answers to the most common questions about Journalit.

## Getting Started

### Q: Is Journalit free?
**A:** Journalit is currently in beta testing. Beta testers get free access during testing and a 50% lifetime discount when we launch. We're accepting 100 beta testers. And don't worry, pretty much all features for Journalit will remain free when we launch. Only features which require a lot of maintenance or need to be hosted in our servers will require a subscription.

### Q: Do I need to know how to code?
**A:** No! Journalit is designed for traders, not developers. Everything is point-and-click with an intuitive interface.

### Q: Can I use Journalit offline?
**A:** Yes! Journalit is local-first, all your data stays in your Obsidian vault and works completely offline. The only features which will not work offline are the ones which require a subscription.

### Q: What's the difference between disconnected and connected mode?
**A:** 
- **Disconnected Mode**: All data stays in your vault, basic analytics, works offline
- **Connected Mode**: Automatic trade sync and more features coming soon

---

## Data & Privacy

### Q: Where is my trading data stored?
**A:** Your primary data is always stored locally in your Obsidian vault. If you enable trade sync, only your synced trades are stored in our secure servers.

### Q: Is my trading data secure?
**A:** Yes! We use:
- Local-first architecture (data stays on your device)
- End-to-end encryption for any synced data
- No access to your broker accounts or passwords
- GDPR-compliant data handling

### Q: Can you see my trading strategies?
**A:** No. We do not have access to any of your trading strategies.

### Q: What data does Journalit actually send to your servers?
**A:** Only two types of data are sent to our servers:
- **Onboarding information** - Only if you agree to send it at the end of the setup process
- **Trade sync data** - Raw broker reports that need parsing (only when you use trade sync feature)

We collect **no usage analytics, crash reports, or telemetry**. Everything else stays completely local in your vault.

### Q: Can I verify what network requests Journalit makes?
**A:** Absolutely! We recommend:
- **Network monitoring** with tools like Wireshark to see exactly what data is sent
- **Separate vault** with internet access blocked (works perfectly for offline use)
- **Firewall rules** to block specific domains if you want granular control

If you use trade sync, you'll only see requests to our parsing server and back - no other external connections.

### Q: What file permissions does Journalit have?
**A:** Like all Obsidian plugins, Journalit has access to:
- **File system operations** - Can read/write files in your vault
- **Network capabilities** - Can make external requests
- **Full vault access** - This is how Obsidian's permission model works

However, Journalit only accesses files with specific frontmatter properties (trade notes, review notes, etc.). Unfortunately, there's no way to verify this without source code review.

### Q: How can I use Journalit privately?
**A:** Several approaches work perfectly:
- **Offline mode** - Use everything except trade sync without internet
- **Separate vault** - Create dedicated vault with blocked internet access
- **Network monitoring** - Monitor traffic to verify no unexpected connections
- **Firewall blocking** - Block specific domains while allowing others

### Q: Will the source code ever be available for review?
**A:** When Journalit is published to the official Obsidian plugin directory, the Obsidian team will review the source code for malicious behaviour. This provides some third-party verification.

We understand the privacy concerns with closed-source plugins, and we're exploring options for increased transparency whilst protecting our business model.

### Q: What about future AI features?
**A:** Any AI features will be:
- **Completely opt-in** with clear warnings about what data gets sent where
- **Explicitly documented** in terms of privacy implications
- **Optional** - never required for core functionality

### Q: What happens if I stop using the plugin?
**A:** Your data remains in your Obsidian vault as standard markdown files. You can export or continue using your trade notes without the plugin. The great thing about this is that means you can use this with any plugin inside of obsidian!

---

## Technical Questions

### Q: Which version of Obsidian do I need?
**A:** Journalit requires Obsidian 0.15.0 or later. We recommend using the latest version for the best experience.

### Q: Does Journalit work on mobile?
**A:** We have not thoroughly tested mobile as we are focusing on the desktop experience first. But we have made most of the plugin responsive so at least a few features should work on mobile. If you use it on mobile, please reach out to us on [Discord](https://discord.gg/AkSw3D9h8b) and let us know your experience and feedback!

### Q: Can I import data from other trading journals?
**A:** We do offer custom migrations for beta testers, if you have some data you want migrated that isn't from MT5 (as we offer automatic sync for it already) we can look into it and make a custom migration script for you. *NOTE: this is ONLY available during beta*

### Q: How do I backup my data?
**A:** Your data is saved in your Obsidian vault. Additional options:
- Use Obsidian Sync or any file sync service

---

## Trading Features

### Q: Which asset classes does Journalit support?
**A:** Journalit supports all major asset classes:
- **Forex** (currency pairs)
- **Stocks** (equities)
- **Cryptocurrency**
- **Futures & Commodities**
- **Options** (basic support)
- **CFDs** and other derivatives

### Q: Can I track multiple trading accounts?
**A:** Yes! You can add unlimited trading accounts and view them individually or as a combined portfolio.

### Q: How many trades can I have on my free account?
**A:** Unlimited! As long as your device has storage (trade notes take up little to no storage space) you can have as many trades as you want.

### Q: Does Journalit integrate with my broker?
**A:** Currently, we support:
- **MetaTrader 5** via FTP sync
- **Manual import**
- Other brokers and trading platforms are planned

We're working on direct API integrations with popular brokers.

---

## Pricing & Beta Program

### Q: How much will Journalit cost after beta?
**A:** Final pricing hasn't been announced, but beta testers get 50% off for life. Pricing will be around $18USD/month, so for beta testers it will be $9USD/month when we launch. NOTE: only features which require a lot of maintenance or need to be hosted in our servers will require a subscription. The rest will remain free.

### Q: What do I get as a beta tester?
- Free access during beta period (4+ weeks)
- 50% lifetime discount
- Direct input on feature development
- Personal migration assistance
- Early access to new features

### Q: How do I become a beta tester?
1. Install via BRAT (see [Installation Guide](Installation))
2. Join our [Discord server](https://discord.gg/AkSw3D9h8b)
3. Commit to 4+ weeks of testing with weekly feedback

### Q: Will my beta data transfer to the full version?
**A:** Yes! All your beta data will seamlessly transfer when we launch. No data loss or migration needed.

---

## Integrations

### Q: Does Journalit work with TradingView?
**A:** Not directly, but you can:
- Screenshot TradingView charts and attach them to trades

We plan to add better integration with TradingView in the future. Please let us know in the [Discord](https://discord.gg/AkSw3D9h8b) if you have any ideas!

### Q: Can I connect to MetaTrader 4?
**A:** MT4 support is planned for a future update. Currently, we only support MetaTrader 5.

### Q: Does it work with other Obsidian plugins?
**A:** Yes! Journalit is designed to work alongside other plugins:
- **Dataview** - Query your trading data
- **Calendar** - View trades by date
- **Kanban** - Organize trade ideas
- **Templater** - Create custom trade templates
- And any other plugin of your choice! This is what makes Journalit special, we do not limit your creativity/workflow. Add whatever plugins you need to help make the journal experience your OWN.

---

## Customisation

### Q: Can I customise the dashboard?
**A:** Absolutely! You can:
- Drag and drop widgets
- Resize and rearrange components
- Choose from multiple themes
- Create custom layouts
- Show/hide specific metrics

### Q: Can I create custom trade templates?
**A:** Yes! Create templates for:
- Review sections
- Preparation Sections
- Loss Reviews

### Q: Can I change the appearance?
**A:** Yes, through:
- Built-in theme options
- Custom CSS (advanced users)
- Color scheme preferences
- Layout customisation
- Widget styling

---

## Learning & Support

### Q: Is there training available?
**A:** Yes! We provide:
- Complete documentation (this wiki)
- Video tutorials (coming soon)
- Discord community support
- One-on-one onboarding for beta testers

### Q: How do I get help?
**Multiple support channels:**
- **Discord**: [Join our server](https://discord.gg/AkSw3D9h8b) for real-time help
- **Email**: contact@journalit.co
- **GitHub**: [Report bugs](https://github.com/Cursivez/journalit/issues)
- **Documentation**: This wiki

### Q: Can I request features?
**A:** Absolutely! As a beta tester:
- Your feedback directly influences development
- Join [Discord](https://discord.gg/AkSw3D9h8b) discussions about new features
- Submit feature requests via the Discord
- Participate in feature voting

---

## Migration & Import

### Q: Can I import from Excel/Google Sheets?
**A:** We do not currently support direct imports from Excel/Google Sheets but it is planned. For now you can reach out to us via Discord for custom migration.

### Q: How do I migrate from other trading journals?
**A:** We provide migration assistance for:
- **Custom solutions** - Contact us for help
- In the future we will make this more seamless.

### Q: What if my broker doesn't export to CSV?
**A:** Options:
- Many brokers offer CSV export (check account statements)
- Use broker's API (if available)
- Manual entry with quick templates
- Contact us, we may be able to help

---

**Still have questions?** Join our [Discord community](https://discord.gg/AkSw3D9h8b) where experienced traders and our team provide real-time support!