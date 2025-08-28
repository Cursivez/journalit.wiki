# Installation Guide

This guide will walk you through installing the Journalit plugin for Obsidian.

## Prerequisites

- **Obsidian** installed on your device ([Download here](https://obsidian.md/download))
- **Community plugins enabled** in your Obsidian settings
- An **active internet connection** for initial setup

## Method 1: BRAT Installation (Recommended)

BRAT (Beta Reviewers Auto-update Tool) is the easiest way to install and keep Journalit updated during beta.

### Step 1: Install BRAT Plugin

1. Open Obsidian and go to **Settings** (gear icon)
2. Navigate to **Community Plugins** → **Browse**
3. Search for **"BRAT"** and install the [BRAT plugin](https://github.com/TfTHacker/obsidian42-brat)
4. **Enable** the BRAT plugin

### Step 2: Add Journalit via BRAT

1. Go to **Settings** → **BRAT**
2. Click **"Add Beta Plugin"**
3. Enter the repository URL: `Cursivez/journalit`
4. Select **"Latest version"** 
5. Click **"Add Plugin"**

### Step 3: Enable Journalit

1. Go to **Settings** → **Community Plugins**
2. Find **"Journalit"** in the list
3. **Enable** the plugin by toggling it on

## Method 2: Manual Installation

For advanced users who prefer manual installation:

### Step 1: Download Release Files

Download the latest release files from our repository:
- `main.js`
- `main.css`
- `manifest.json`

### Step 2: Install Files

1. Navigate to your vault's `.obsidian/plugins/` directory
2. Create a new folder called `journalit`
3. Place the downloaded files in this folder:
   ```
   .obsidian/plugins/journalit/
   ├── main.js
   ├── main.css
   └── manifest.json
   ```

### Step 3: Enable Plugin

1. Restart Obsidian
2. Go to **Settings** → **Community Plugins**
3. Enable the **"Journalit"** plugin

## Post-Installation Setup

### Recommended Obsidian Settings

For the best experience with Journalit, configure these Obsidian settings:

1. **Settings** → **Editor** → **Display**
   - Set **"Properties in document"** to **Hidden**
   - This prevents trade metadata from cluttering your notes

2. **Settings** → **Files & Links**
   - Enable **"Automatically update internal links"**
   - This ensures trade note links stay valid

### Initial Configuration

1. After enabling the plugin, you'll see the Journalit icon in your ribbon
2. Click the icon to open the onboarding wizard
3. Follow the guided setup to configure your first trading account

## Verification

To verify your installation:

1. Check that the **Journalit ribbon icon** appears in your left sidebar
2. Go to **Settings** → **Journalit** to access plugin settings
3. Try creating a test trade note to ensure everything works

## Troubleshooting Installation

### BRAT Plugin Not Found
- Ensure Community Plugins are enabled
- Try refreshing the plugin browser
- Manually search for "BRAT" or "Beta Reviewers Auto-update Tool"

### Repository Not Found Error
- Double-check the repository URL: `Cursivez/journalit`
- Ensure you have an active internet connection
- Try again in a few minutes (temporary GitHub API issues)

### Plugin Won't Enable
- Restart Obsidian completely
- Check that all three files (main.js, main.css, manifest.json) are present
- Verify you have the latest version of Obsidian

### Missing Dependencies
- Update to the latest version of Obsidian (minimum version: 0.15.0)
- Clear Obsidian's cache by restarting the application

## Getting Help

If you encounter issues during installation:

- **Discord**: Join our [Discord server](https://discord.gg/AkSw3D9h8b) for real-time help
- **Email**: Contact support@journalit.com
- **GitHub**: [Report installation issues](https://github.com/Cursivez/journalit/issues)

## Next Steps

Once installed, continue with:
- [Quick Start Guide](Quick-Start) - Get your first trade logged in 5 minutes
- [Authentication Setup](Authentication) - Connect to Journalit services
- [Dashboard Overview](Dashboard) - Explore the analytics interface

---

**Installation complete!** 🎉 You're ready to start journaling your trades like a pro.