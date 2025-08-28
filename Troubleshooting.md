# Troubleshooting Guide

Solve common issues and get back to trading quickly with our comprehensive troubleshooting guide.

## 🚀 Quick Fixes

### Plugin Won't Load
**Try these steps in order:**

1. **Restart Obsidian** completely
2. **Check plugin is enabled**: Settings → Community Plugins → Journalit (toggle on)
3. **Update Obsidian**: Help → Check for updates
4. **Reinstall plugin**: Disable → Delete → Reinstall via BRAT
5. **Check console errors**: Press `F12` → Console tab → Look for red errors

### Dashboard Is Empty
**Most common causes:**

- **No trades logged**: Create at least one trade
- **Date filter too narrow**: Expand date range in dashboard settings
- **Wrong account selected**: Check account filter dropdown
- **Cache issue**: Settings → Journalit → Advanced → Clear Cache

### Authentication Issues
**Connection problems:**

1. **Check internet connection**
2. **Verify email address** is correct
3. **Check spam folder** for verification code
4. **Try incognito mode** to rule out browser extensions
5. **Disable VPN temporarily**

---

## 🔧 Installation Issues

### BRAT Installation Problems

**"Repository not found" error:**
```
Solution:
1. Verify repository URL: Cursivez/journalit
2. Check internet connection
3. Try again in a few minutes (GitHub API limits)
4. Try manual installation instead
```

**BRAT plugin not working:**
```
Solution:
1. Update BRAT to latest version
2. Restart Obsidian
3. Try: Settings → BRAT → Reload Plugin List
4. Contact BRAT support if persistent
```

### Manual Installation Issues

**Files in wrong location:**
```
Correct structure:
.obsidian/plugins/journalit/
├── main.js
├── main.css
└── manifest.json

Common mistake: Files in journalit folder inside another folder
```

**Plugin won't enable:**
```
Causes:
- Missing manifest.json file
- Corrupted download files
- Insufficient file permissions
- Outdated Obsidian version

Solution: Re-download files and check permissions
```

---

## 📊 Dashboard Problems

### Charts Not Loading

**Blank or broken charts:**
```
Check:
✓ At least one trade exists
✓ Trades have valid dates
✓ Account is properly selected
✓ Date range includes your trades
✓ Browser supports HTML5 Canvas

Fix:
1. Hard refresh: Ctrl/Cmd + Shift + R
2. Clear browser cache
3. Disable other plugins temporarily
4. Try different browser (if using external)
```

**Slow chart rendering:**
```
Performance issues:
- Too many data points
- Large date ranges
- Multiple accounts selected
- Other plugins interfering

Solutions:
1. Limit date range to 3-6 months
2. Filter to specific accounts
3. Reduce number of dashboard widgets
4. Disable animations in settings
```

### Widget Issues

**Widgets won't resize or move:**
```
Common causes:
- CSS conflicts with theme
- Other plugins interfering
- Browser compatibility

Solutions:
1. Try default Obsidian theme
2. Disable other plugins
3. Clear browser cache
4. Reset dashboard layout
```

**Missing widgets:**
```
If widgets disappeared:
1. Settings → Journalit → Dashboard
2. Check widget visibility settings
3. Reset to default layout
4. Manually re-add widgets
```

---

## 💾 Data Issues

### Trades Not Saving

**Form submission problems:**
```
Required field validation:
- Symbol (e.g., EURUSD, AAPL)
- Entry price (must be number)
- Exit price (must be number)
- Quantity (positive number)
- Direction (Long/Short)

Common mistakes:
× Using commas in numbers: 1,234.56
✓ Use dots for decimals: 1234.56
× Empty required fields
× Invalid date formats
```

**Data corruption:**
```
Signs of corruption:
- Trades appear then disappear
- Incorrect calculations
- Error messages when viewing trades

Recovery steps:
1. Export data: Settings → Export → CSV
2. Clear plugin data: Settings → Advanced → Clear All Data
3. Restart Obsidian
4. Re-import trades
5. Contact support if data loss occurs
```

### Sync Issues

**Cloud sync not working:**
```
Authentication required:
1. Settings → Journalit → Authentication
2. Verify "Connected" status
3. Check last sync timestamp
4. Try manual sync
5. Re-authenticate if needed

Connection troubleshooting:
- Check internet connection
- Verify firewall/antivirus isn't blocking
- Try different network
- Disable VPN temporarily
```

**MT5 sync problems:**
```
FTP connection issues:
1. Verify FTP credentials are correct
2. Check MT5 terminal is running
3. Confirm FTP is enabled in MT5
4. Test FTP connection manually
5. Check for firewall blocking

Data sync issues:
1. Move report files to trigger processing
2. Check file permissions
3. Verify report format is supported
4. Contact support with sample files
```

---

## 🎨 Display Problems

### Styling Issues

**Interface looks broken:**
```
CSS conflicts:
1. Try default Obsidian theme
2. Disable other plugins one by one
3. Clear CSS cache
4. Update to latest plugin version

Common conflicting plugins:
- Custom CSS plugins
- Theme switchers
- Style settings plugins
```

**Text too small/large:**
```
Font scaling issues:
1. Settings → Journalit → Display
2. Adjust font size multiplier
3. Check Obsidian zoom level
4. Verify OS display scaling
```

### Mobile Display Issues

**Interface doesn't fit screen:**
```
Mobile optimization:
1. Use portrait orientation
2. Enable mobile layout mode
3. Hide unnecessary widgets
4. Use simplified theme
```

**Touch controls not working:**
```
Touch interaction problems:
1. Update Obsidian mobile app
2. Restart the app
3. Check for plugin conflicts
4. Try simple touch gestures first
```

---

## 🔐 Authentication Problems

### Login Issues

**Verification code problems:**
```
Code not received:
- Check spam/junk folders
- Wait 60 seconds before requesting new code
- Try different email address
- Check email provider blocks

Code not working:
- Code expires in 10 minutes
- Enter exactly as received (no spaces)
- Request new code if expired
- Check for typing errors
```

**Token expiry:**
```
"Session expired" messages:
1. Settings → Journalit → Authentication
2. Click "Sign Out"
3. Click "Authenticate" to login again
4. Complete email verification

Frequent expiry causes:
- System clock incorrect
- Network connectivity issues
- Server maintenance
```

### Sync Authorization

**"Unauthorized" errors:**
```
Permission issues:
1. Re-authenticate account
2. Check subscription status
3. Verify account permissions
4. Contact support if persistent

Beta tester access:
- Confirm beta tester status
- Check Discord for announcements
- Verify account email matches registration
```

---

## 🔄 Import/Export Issues

### CSV Import Problems

**File format errors:**
```
Required CSV format:
- First row must contain headers
- Common headers: Symbol, Entry, Exit, Quantity, Date
- Use UTF-8 encoding
- Avoid special characters in symbols

Common issues:
× Date format mismatches
× Mixed currency symbols
× Missing required columns
× Invalid numeric formats
```

**Data validation errors:**
```
Import validation:
1. Check all required fields present
2. Verify data types match expectations
3. Remove empty rows
4. Fix date format inconsistencies
5. Validate numeric precision
```

### Export Issues

**Export fails:**
```
Large dataset problems:
1. Export smaller date ranges
2. Filter to specific accounts
3. Check available disk space
4. Try different export format

Permission errors:
- Choose different save location
- Check file system permissions
- Close file if open in other applications
```

---

## 🛠️ Advanced Troubleshooting

### Console Debugging

**Finding error messages:**
```
1. Open Developer Console: F12 (Windows/Linux) or Cmd+Opt+I (Mac)
2. Go to Console tab
3. Look for red error messages
4. Note any Journalit-related errors
5. Share errors with support team
```

**Common console errors:**
```
"Cannot read property of undefined": Data structure issue
"Network request failed": Connectivity problem  
"Permission denied": File access issue
"Invalid token": Authentication expired
```

### Plugin Conflicts

**Identifying conflicts:**
```
Testing process:
1. Disable all other plugins
2. Test if Journalit works
3. Enable plugins one by one
4. Note which plugin causes issues
5. Report conflicts to both plugin developers
```

**Known problematic plugins:**
- Some custom CSS plugins
- Certain calendar plugins
- Heavy data processing plugins
- Plugins that modify core Obsidian UI

### Data Recovery

**Backup locations:**
```
Local backups:
- .obsidian/plugins/journalit/data/
- Your vault's backup system
- OS-level file recovery

Cloud backups (if sync enabled):
- Automatic encrypted backups
- Contact support for data recovery
- Point-in-time restoration available
```

---

## 🆘 Getting Help

### Before Contacting Support

**Gather this information:**
- Obsidian version
- Journalit plugin version
- Operating system
- Error messages (exact text)
- Steps to reproduce the issue
- Screenshots of the problem

### Support Channels

**Discord Community** (Fastest)
- [Join our Discord](https://discord.gg/AkSw3D9h8b)
- #troubleshooting channel
- Real-time help from community
- Screen sharing available

**Email Support**
- support@journalit.com
- Include system information
- Attach screenshots/logs
- Response within 24 hours

**GitHub Issues**
- [Report bugs](https://github.com/Cursivez/journalit/issues)
- Technical issues and bugs
- Feature requests
- Public issue tracking

### Emergency Contacts

**Critical data loss:**
- Email: emergency@journalit.com
- Discord: @support team
- Include: account email, last sync time

**Security concerns:**
- Email: security@journalit.com
- Immediate response for security issues

---

## 📱 Platform-Specific Issues

### Windows Issues

**Common Windows problems:**
- Windows Defender blocking plugin files
- File permission restrictions
- Path length limitations
- Antivirus false positives

**Solutions:**
- Add Obsidian to antivirus exclusions
- Run Obsidian as administrator (temporarily)
- Use shorter vault paths
- Update Windows and Obsidian

### macOS Issues

**macOS-specific problems:**
- Gatekeeper blocking plugin
- Keychain access issues
- File permission restrictions

**Solutions:**
- Allow plugin in Security & Privacy
- Grant Obsidian file access permissions
- Reset keychain if authentication fails

### Linux Issues

**Linux considerations:**
- AppImage vs package installation
- File system permissions
- Library dependencies

**Solutions:**
- Use native package when available
- Check file permissions: chmod 755
- Install missing dependencies

---

**Still need help?** Join our [Discord community](https://discord.gg/AkSw3D9h8b) where our team and experienced traders provide real-time support! 💬