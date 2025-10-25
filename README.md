# Facebook Filter Extension

Take control of your Facebook experience by customizing what content appears on your feed. This lightweight browser extension helps minimize distractions and allows you to focus on what matters most.

<div align="center"><img src="Screenshot.png" width="300" alt="Extension Screenshot">
<br><i>Extension popup showing all available customization options</i>
</div>

---

## ✨ What Can You Do?

This extension provides a comprehensive set of controls to personalize your Facebook interface:

### Visual Controls
- **Grayscale Filter** - Apply a monochrome color scheme to reduce visual stimulation
- **Time Monitor** - Display a real-time counter tracking your daily Facebook usage (automatically resets every midnight)

### Content Filtering
- **Reels Section** - Toggle visibility of the Reels carousel
- **Stories Bar** - Show or hide Stories at the top of your feed
- **Sponsored Content** - Filter out advertisements and promoted posts
- **Suggested Posts** - Remove recommendations from pages you don't follow
- **Friend Suggestions** - Hide "People you may know" sections

### Navigation Elements
- **Marketplace Link** - Remove Marketplace from the sidebar
- **Watch Tab** - Hide the Watch video section
- **Gaming Tab** - Remove Gaming from navigation

All features can be individually enabled or disabled through a simple popup interface, giving you complete flexibility over your browsing experience.

---

## 🚀 Getting Started

### For Chromium-Based Browsers (Chrome, Edge, Brave, Opera)

1. Download this project by clicking the green **Code** button, then select **Download ZIP**
2. Unzip the downloaded file to a location on your computer
3. Navigate to your browser's extension management page:
   - Chrome: type `chrome://extensions/` in the address bar
   - Edge: type `edge://extensions/` in the address bar
   - Brave: type `brave://extensions/` in the address bar
   - Opera: type `opera://extensions/` in the address bar
4. Activate **Developer mode** using the toggle switch (usually in the top-right corner)
5. Click the **Load unpacked** button
6. Browse to and select the folder where you extracted the extension
7. The extension is now active! Visit Facebook.com and click the extension icon in your toolbar to configure your preferences

> **Tip:** You can disable Developer mode after installation if preferred.

### For Firefox

1. Download and extract the ZIP file (same as step 1-2 above)
2. Open Firefox and type `about:debugging#/runtime/this-firefox` in the address bar
3. Click **Load Temporary Add-on...**
4. Navigate to the extension folder and select the `manifest.json` file
5. The extension is now loaded! Configure it by clicking the icon in your toolbar

> **Note:** Temporary add-ons in Firefox are removed when you close the browser. For permanent installation, Firefox requires signed extensions.

### Important
After enabling or disabling any feature, refresh your Facebook page to see the changes take effect.

---

## 🔐 Privacy Information

**Your privacy is paramount.** This extension operates entirely on your device with zero external communication.

### Data Collection: None
- No personal information is ever collected
- No browsing activity is tracked or monitored
- No analytics or telemetry of any kind
- No connection to external servers
- Your Facebook credentials are never accessed

### Local Storage Only
The extension stores the following data exclusively on your device:
- Your feature preferences (which filters are active)
- Time tracking data for the daily usage counter
- Timestamp for the automatic midnight reset

This information never leaves your computer and can be cleared at any time by removing the extension.

### Required Permissions Explained
- **storage** - Saves your customization preferences locally on your device
- **activeTab** - Allows the extension to modify Facebook's appearance when you're on facebook.com
- **alarms** - Enables the automatic reset of the time tracker at midnight

**Bottom Line:** This extension respects your privacy completely. Everything happens locally on your machine.
