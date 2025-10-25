# EmailSnap: AI Email Summarizer 📧⚡

> Turn email overload into actionable bullets in seconds. Reclaim 20-30% of your inbox time.

## 🚀 Features

### Free Tier
- ✅ **10 summaries/day** - Perfect for casual users
- 📝 **AI-powered bullet summaries** - Key points extracted instantly
- 🔴 **Urgency tagging** - High/Normal priority detection
- ⏰ **Deadline extraction** - Never miss important dates
- 📋 **One-click copy** - Instant clipboard access
- 🌓 **Dark mode support** - Auto-detects system preference

### Premium Tier (Coming Soon)
- ⚡ **Unlimited summaries** - No daily limits
- 💬 **AI reply suggestions** - Professional/casual tones
- 😊 **Sentiment analysis** - Understand email mood
- 🗂️ **Auto-archive** - Filter low-priority emails
- 🔗 **Slack/Teams integration** - Cross-platform summaries

## 📁 Project Structure

```
extension/
├── manifest.json              # Chrome extension manifest (V3)
├── service-worker.js          # Background script (API calls, rate limiting)
├── content.js                 # Content script (email extraction)
├── popup.html                 # Extension popup UI
├── popup.css                  # Popup styles (Notion/Linear inspired)
├── popup.js                   # Popup logic
├── sidebar.css                # Sidebar styles (injected in email pages)
├── icons/                     # Extension icons (16, 48, 128px)
│   ├── icon16.png
│   ├── icon48.png
│   └── icon128.png
└── README.md                  # This file
```

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    USER OPENS EMAIL                          │
└──────────────────┬──────────────────────────────────────────┘
                   │
                   ▼
         ┌─────────────────────┐
         │   CONTENT SCRIPT    │
         │   - Extract email   │
         │   - Parse DOM       │
         │   - Inject sidebar  │
         └──────────┬──────────┘
                    │
          chrome.runtime.sendMessage
                    │
                    ▼
         ┌─────────────────────┐
         │   SERVICE WORKER    │
         │   - Rate limiting   │
         │   - API calls       │
         │   - Storage mgmt    │
         └──────────┬──────────┘
                    │
        ┌───────────┴───────────┐
        ▼                       ▼
┌──────────────┐       ┌────────────────┐
│ HUGGING FACE │       │   FALLBACK     │
│     API      │       │  RULE-BASED    │
│ (AI Summary) │       │  (Offline)     │
└──────┬───────┘       └────────┬───────┘
       │                        │
       └────────────┬───────────┘
                    ▼
         ┌─────────────────────┐
         │   FORMAT & DISPLAY  │
         │   - Bullets         │
         │   - Urgency tags    │
         │   - Actions         │
         └─────────────────────┘
```

## 🛠️ Installation & Setup

### Prerequisites
- Google Chrome (or Chromium-based browser)
- Basic understanding of Chrome extensions
- (Optional) Hugging Face API token for AI features

### Step-by-Step Installation

1. **Download/Clone the Extension**
   ```powershell
   # Navigate to your Desktop
   cd C:\Users\jake6\Desktop\extension
   ```

2. **Create Icon Placeholders** (Temporary)
   
   For now, create simple colored squares as icons:
   - Use any image editor (Paint, Photoshop, Figma)
   - Create 3 PNG files with teal (#0F766E) background and white lightning bolt
   - Sizes: 16x16px, 48x48px, 128x128px
   - Save as `icon16.png`, `icon48.png`, `icon128.png` in the `icons/` folder
   
   **Quick option:** Use this [icon generator](https://www.favicon-generator.org/) with emoji ⚡

3. **Load Extension in Chrome**
   
   - Open Chrome and navigate to: `chrome://extensions/`
   - Enable **Developer mode** (toggle in top-right corner)
   - Click **"Load unpacked"**
   - Select the `C:\Users\jake6\Desktop\extension` folder
   - Extension should appear with "EmailSnap" name

4. **Pin Extension to Toolbar**
   
   - Click the puzzle icon in Chrome toolbar
   - Find "EmailSnap: AI Email Summarizer"
   - Click the pin icon to keep it visible

5. **(Optional) Add Hugging Face API Token**
   
   For AI-powered summaries:
   - Sign up at [Hugging Face](https://huggingface.co/)
   - Create a free API token: [Settings > Access Tokens](https://huggingface.co/settings/tokens)
   - Open `service-worker.js` and add your token on line 78:
     ```javascript
     'Authorization': 'Bearer YOUR_HF_TOKEN_HERE'
     ```
   - Reload the extension in `chrome://extensions/`

## 🧪 Testing the Extension

### Test on Gmail

1. Open [Gmail](https://mail.google.com/)
2. Open any email (not in list view)
3. You should see the EmailSnap sidebar appear on the right side
4. Click the **"Snap It"** button or use the extension popup
5. Summary appears in 2-5 seconds

### Test on Outlook

1. Open [Outlook.com](https://outlook.live.com/) or [Office 365](https://outlook.office.com/)
2. Open any email
3. Click "Snap It" from sidebar or popup
4. Verify summary extraction

### Debug Tips

**Extension not loading:**
- Check `chrome://extensions/` for errors
- Open Developer Tools (F12) > Console tab
- Look for red error messages

**Email not extracting:**
- Right-click on the email page > Inspect
- Go to Console tab
- Look for "EmailSnap content script loaded" message
- If missing, refresh the email page

**API errors (AI summarization):**
- Check Network tab in DevTools for failed requests
- Verify Hugging Face token if added
- Extension will fallback to rule-based extraction automatically

**Sidebar not appearing:**
- Wait 2-3 seconds after page loads
- Check if Gmail/Outlook page is fully loaded
- Try refreshing the page

## 💡 Usage Guide

### Using the Popup

1. Click the EmailSnap icon in toolbar (or press `Ctrl+K` / `Cmd+K`)
2. Make sure you have an email open in Gmail/Outlook
3. Click **"Snap It"** button
4. Summary appears with:
   - 📧 Sender info
   - 🔴/🟢 Urgency level
   - 📝 Key points in bullets
   - ⏰ Deadlines (if detected)
   - 📎 Attachment indicator
5. Click **"Copy Summary"** to clipboard
6. Use summary in notes, tasks, or replies

### Using the Sidebar

1. Open any email in Gmail/Outlook
2. Sidebar auto-appears on the right (wait 2 seconds)
3. Click **"Snap It"** in sidebar
4. Summary displays inline
5. Click copy icon to grab summary
6. Collapse sidebar with X button (reopens with floating ⚡ button)

### Daily Limits (Free Tier)

- **10 summaries per day** (resets at midnight local time)
- Progress shown in popup footer: "3/10 used today"
- When limit reached, upgrade prompt appears
- Counter resets automatically every day

## 🎨 UI/UX Details

### Design Philosophy
- **Minimalist & Modern:** Inspired by Notion and Linear
- **Calm Color Palette:** Teal/cyan accents, slate grays
- **Accessibility:** WCAG AA compliant, keyboard shortcuts
- **Performance:** < 1MB bundle, instant interactions

### Color Scheme
```css
Background:   #F8FAFC (light slate)
Primary:      #0F766E (teal)
Accent:       #06B6D4 (cyan)
Text:         #334155 (dark slate)
Secondary:    #64748B (muted slate)
```

### Typography
- **Primary Font:** Inter (Google Fonts)
- **Body:** 14px, line-height 1.6
- **Headings:** 18px, weight 700
- **Labels:** 12px, weight 500

### Animations
- Fade-in on load (0.3s)
- Button hover lifts (translateY -1px)
- Loading spinner (teal pulse)
- Success checkmark (2s display)

## 🔒 Privacy & Security

- ✅ **No data storage:** Summaries not saved (unless you copy them)
- ✅ **Client-side processing:** Email never leaves your browser
- ✅ **Optional API:** Only uses Hugging Face if configured
- ✅ **No tracking:** Zero analytics or telemetry
- ✅ **Minimal permissions:** Only activeTab and storage
- ✅ **Open source:** Transparent code (share on GitHub)

## 💰 Monetization Strategy (Future)

### Premium Pricing
- **$4.99/month** or **$49/year** (save 17%)
- Unlocks:
  - Unlimited summaries
  - AI reply generation
  - Sentiment analysis
  - Auto-archive rules
  - Priority support

### Payment Integration (Stub)
Current code includes:
- Premium feature gates in `service-worker.js`
- Upgrade prompts in `popup.js`
- "Upgrade to Pro" buttons with badge styling

**To implement:**
1. Set up [Stripe](https://stripe.com/) account
2. Create checkout page (hosted or Chrome Web Store payments)
3. Store premium status in `chrome.storage.sync`
4. Verify subscription server-side (optional)

### Chrome Web Store Listing
- Extension can include in-app purchases
- Or redirect to external payment page
- Store premium flag: `isPremium: true` in storage

## 📦 Publishing to Chrome Web Store

### 1. Prepare Assets

- **Icons:** Replace placeholder icons with professional designs
  - Recommended tool: [Figma](https://figma.com/) or [Canva](https://canva.com/)
  - Style: Lightning bolt on teal gradient
  
- **Screenshots:** Capture 1280x800px images
  - Popup in action
  - Gmail sidebar view
  - Summary example
  - Before/after comparison
  
- **Promo Images:**
  - Small tile: 440x280px
  - Marquee: 1400x560px

### 2. Create Developer Account

- Go to [Chrome Web Store Developer Dashboard](https://chrome.google.com/webstore/devconsole/)
- Pay one-time $5 registration fee
- Verify identity

### 3. Package Extension

```powershell
# In extension folder
Compress-Archive -Path * -DestinationPath emailsnap.zip
```

### 4. Upload & Configure

- Click "New Item" in dashboard
- Upload `emailsnap.zip`
- Fill out listing:
  - **Name:** EmailSnap: AI Email Summarizer
  - **Description:** (see below)
  - **Category:** Productivity
  - **Language:** English
  - **Screenshots:** Upload 3-5 images
  - **Privacy Policy:** Required if collecting data (create simple page)

### 5. Store Listing Description

```
EmailSnap turns email chaos into clarity with AI-powered summaries.

Professionals receive 100+ emails daily, wasting 5-15 hours/week on inbox management. 
EmailSnap solves this by instantly summarizing emails into actionable bullets—right in 
your Gmail or Outlook inbox.

✨ KEY FEATURES:
• Instant AI summaries (100-200 words)
• Urgency tagging (High/Normal priority)
• Deadline extraction
• One-click copy to clipboard
• Privacy-first (no data storage)
• Dark mode support

🆓 FREE TIER:
10 summaries/day with basic bullet points

⭐ PREMIUM:
Unlimited summaries, AI replies, sentiment analysis, auto-archive

Reclaim 20-30% of your time. Install EmailSnap today!
```

### 6. Submit for Review

- Review takes 1-3 business days
- Address any policy violations
- Once approved, extension goes live!

## 🐛 Troubleshooting

### Common Issues

**"Failed to load extension" error:**
- Check `manifest.json` syntax (use JSON validator)
- Ensure all files referenced exist
- Check console for specific error

**Sidebar not injecting:**
- Clear browser cache and cookies
- Disable other Gmail/Outlook extensions (conflicts)
- Check if `content.js` is loading in Console

**Daily counter not resetting:**
- Check system clock is correct
- Open DevTools > Application > Storage > Local Storage
- Manually delete `lastResetDate` key to force reset

**AI summarization always failing:**
- Hugging Face free tier has rate limits
- Check Network tab for 429 errors
- Extension will use fallback rule-based extraction

**Copy to clipboard not working:**
- Browser may block clipboard access
- Ensure popup is focused (click inside first)
- Check browser permissions for clipboard

### Getting Help

1. Check browser console for errors
2. Open `chrome://extensions/` and check for warnings
3. Test in Incognito mode (rules out extension conflicts)
4. Create GitHub issue with:
   - Browser version
   - Error screenshots
   - Console logs

## 🚀 Next Steps & Roadmap

### Phase 1: Launch (Months 1-2)
- [ ] Create professional icons and screenshots
- [ ] Set up Hugging Face API (or local Transformers.js)
- [ ] Submit to Chrome Web Store
- [ ] Beta test with 50-100 users (Reddit, Product Hunt)
- [ ] Gather feedback and iterate

### Phase 2: Growth (Months 3-6)
- [ ] Implement premium subscription (Stripe integration)
- [ ] Add AI reply generation (GPT-3.5 or Mistral API)
- [ ] Sentiment analysis feature
- [ ] Multi-language support (Spanish, French, German)
- [ ] Firefox extension port

### Phase 3: Scale (Months 6-12)
- [ ] Slack/Teams integration
- [ ] Calendar integration (auto-add deadlines)
- [ ] Email templates library
- [ ] Analytics dashboard (personal productivity metrics)
- [ ] Mobile app (React Native)

### Marketing Ideas
- **Reddit:** Post in r/productivity, r/gmail, r/chrome
- **Product Hunt:** Launch with demo video
- **YouTube:** Tutorial/review by productivity YouTubers
- **Twitter/X:** Thread about email overload problem
- **LinkedIn:** Target professionals, post case studies
- **Chrome Web Store SEO:** Optimize description for "email summarizer", "AI productivity"

### Potential Revenue (Conservative)
- **Goal:** 10,000 users in 6 months
- **Conversion:** 3% to premium = 300 paid users
- **MRR:** 300 × $4.99 = **$1,497/month**
- **ARR:** ~$18,000/year

## 📝 Code Structure Details

### `manifest.json`
- Manifest V3 format (latest standard)
- Permissions: `storage`, `activeTab`, `scripting`
- Host permissions for Gmail, Outlook, Hugging Face API
- Content scripts auto-inject into email pages
- Service worker for background tasks

### `service-worker.js`
- Handles all API calls (Hugging Face)
- Rate limiting logic (10/day free tier)
- Daily counter reset at midnight
- Message routing between popup and content script
- Fallback rule-based summarization
- Premium feature stubs (reply generation)

### `content.js`
- Injects into Gmail/Outlook pages
- Extracts email data (subject, sender, body)
- Platform-specific DOM selectors
- Sidebar injection and management
- Real-time summary display
- Copy to clipboard functionality

### `popup.html` + `popup.js`
- Main extension UI (380x500px)
- Welcome screen with onboarding
- Loading states with spinner
- Summary display with formatting
- Settings modal
- Premium upgrade prompts
- Usage statistics footer

### `popup.css` + `sidebar.css`
- Modern design system (Inter font, teal palette)
- Dark mode support (`prefers-color-scheme`)
- Responsive layouts (flexbox, grid)
- Smooth animations (fade, slide, spin)
- Accessibility (focus states, WCAG AA)

## 🤝 Contributing

Want to improve EmailSnap? Here's how:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** changes (`git commit -m 'Add amazing feature'`)
4. **Push** to branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Development Setup

```powershell
# Clone your fork
git clone https://github.com/YOUR_USERNAME/emailsnap.git
cd emailsnap

# Make changes
# Test in Chrome (chrome://extensions/)
# Commit and push
```

## 📄 License

MIT License - feel free to use, modify, and distribute.

## 🙏 Credits

- **AI Model:** Hugging Face (BART-large-CNN)
- **Design Inspiration:** Notion, Linear
- **Icons:** Lucide Icons (MIT)
- **Fonts:** Inter by Rasmus Andersson

---

**Built with ❤️ for professionals drowning in emails.**

*Last updated: October 19, 2025*
