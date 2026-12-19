🇺🇸 **English** | 🇩🇪 [Deutsch](FAQ_de.md) | 🇪🇸 [Español](FAQ_es.md) | 🇫🇷 [Français](FAQ_fr.md) | 🇮🇹 [Italiano](FAQ_it.md) | 🇯🇵 [日本語](FAQ_ja.md) | 🇰🇷 [한국어](FAQ_ko.md) | 🇨🇳 [简体中文](FAQ_zh-Hans.md) | 🇹🇼 [繁體中文](FAQ_zh-Hant.md)

# Trackless Links FAQ

**Frequently Asked Questions & User Guide**

Welcome! This guide will help you get the most out of Trackless Links and answer common questions.

---

## Background: Why Clean URLs Matter

When Tim Berners-Lee invented the World Wide Web in 1989, URLs were designed to be simple addresses: a way to find a document on a server. A URL like `shop.com/shoes` told you exactly where you were going.

Today, URLs have become surveillance tools.

### The Hidden Economy of Your Clicks

Every time you click a link in an email, tap a post on social media, or follow a search result, extra code gets attached to the URL. These tracking parameters turn a simple address into a detailed report about you:

```
shop.com/shoes?utm_source=newsletter&utm_campaign=spring_sale&utm_medium=email&fbclid=IwAR3x...&mc_eid=abc123
```

This single URL tells multiple companies:
- You came from an email newsletter (not the website directly)
- You responded to the "spring sale" campaign
- Facebook knows you clicked this specific link
- The email marketing platform logged your unique subscriber ID

None of this affects what page you see. It only affects what companies learn about you.

### How Tracking Parameters Work

The question mark (?) in a URL separates the page address from its parameters. Everything after the question mark is metadata, and companies have standardized this into a surveillance system:

| Parameter | Who uses it | What it reveals |
|-----------|-------------|-----------------|
| `utm_source` | Marketers everywhere | Which website or platform sent you |
| `utm_campaign` | Marketers everywhere | Which specific ad or email you clicked |
| `fbclid` | Facebook/Meta | Your Facebook user ID and click behavior |
| `gclid` | Google | Your Google advertising profile |
| `mc_eid` | Mailchimp | Your email subscriber identity |
| `ttclid` | TikTok | Your TikTok advertising profile |
| `msclkid` | Microsoft/Bing | Your Microsoft advertising profile |

When you share a link with friends, you often share these parameters too, letting companies track not just you, but everyone who clicks the link you forwarded.

### The Privacy Cost

This tracking happens invisibly, but the consequences are real:

**Cross-site profiling**: Companies like Facebook and Google see your activity across millions of websites, building detailed profiles of your interests, purchases, and habits.

**Price discrimination**: Some retailers use tracking data to show different prices to different users based on their perceived willingness to pay.

**Filter bubbles**: Ad platforms use your click history to decide what content you see, potentially limiting your exposure to diverse viewpoints.

**Data breaches**: Every company storing your tracking data is a potential breach target. The less data collected, the less can be stolen.

### What Trackless Links Does

Trackless Links intercepts URLs before they load and strips out tracking parameters. The cleaned URL still takes you to the same page, but without broadcasting your digital fingerprint.

Before: `amazon.com/dp/1119737281?tag=influencer-20&ref=pd_sl_abc&utm_source=instagram`

After: `amazon.com/dp/1119737281`

This happens automatically for every link in Safari, restoring URLs to what they were meant to be: simple addresses, nothing more.

---

## Getting Started

### Which version do I need?

**Trackless Links Pro** runs on iPhone, iPad and Mac. One purchase covers all three.

**Trackless Links** works on iPhone and iPad only. For everyday use, one app is enough.

If you already own Trackless Links and want to switch to Pro for Mac support, open the [Upgrade Bundle](https://apps.apple.com/app-bundle/id1850924833) in the App Store. Apple calculates your price based on eligible past purchases. Check the amount shown before you confirm.

Before deleting Trackless Links from your iPhone or iPad, open Pro on the same device and check your settings, including the archive services you use.

If both are installed, **Open app** in each app's Safari extension opens that app.

### How do I enable the Safari extension?

After installation, open the app once. Each app has its own Safari extension. If you have both apps, turn on only the extension for the one you want to use.

- **iPhone or iPad:** Go to **Settings → Apps → Safari → Extensions** and turn on **Trackless Links** or **Trackless Links Pro**, depending on which app you use. On iOS or iPadOS 17 or earlier, go to **Settings → Safari → Extensions** instead.
- **Mac:** In Safari, choose **Safari → Settings → Extensions** and select the checkbox next to **Trackless Links Pro**.

Allow the extension to access page content on the websites where you want it to clean links.

### Why isn't the extension working?

Check that the extension for the app you use is on and has permission to access this website. If you just changed either setting, reload the page in Safari.

### Do I need to configure anything to start using it?

No. Trackless Links works out of the box with sensible defaults:
- Tracking parameters are automatically removed
- 20+ predefined redirects are ready to use (you can enable the ones you want)
- All tweaks are opt-in, so enable only what you need

---

## Privacy & Tracking Filters

### What tracking parameters does it remove?

Trackless Links removes common tracking codes like:
- `utm_source`, `utm_medium`, `utm_campaign` (marketing attribution)
- `fbclid` (Facebook click identifier)
- `gclid` (Google click identifier)
- `msclkid` (Microsoft/Bing click identifier)
- And dozens more

You can view the full list in the **Filters** tab and add your own custom parameters.

### How do I add a custom tracking parameter?

1. Open the Trackless Links app
2. Go to the **Filters** tab
3. Tap the **+** button
4. Enter the parameter name (e.g., `my_tracker`)
5. Tap **Save**

The next time you visit a URL with that parameter, it will be automatically removed.

### Can I temporarily disable tracking removal?

Yes. In the **Filters** tab, you can toggle individual filters on or off. You can also disable all tracking removal by turning off all filters.

The quickest way to switch Trackless Links off for a single site is **Pause on this site** in the Trackless Links menu in Safari. See **A website does not work properly with Trackless Links**.

### Why does `si=` stay in YouTube links?

Parameters like `si` (YouTube, Spotify), `igsh` (Instagram), or `s`, `t`, and `a` (X) are share IDs: the platform adds them when someone shares a link, so it can see which share a click came from. Other websites use the same short names for unrelated purposes, so Trackless Links does not remove them everywhere. In the app, turn on **Tweaks** → **Privacy & Clean-up** → **Remove share IDs** to remove them on YouTube, Spotify, Instagram, TikTok, and X.

---

## Redirects

### What are redirects and why would I use them?

Many popular websites collect extensive data about their users. Redirects let you automatically route yourself to privacy-respecting alternatives that provide the same content without the surveillance.

**Privacy-focused frontends**: Projects like Nitter (for Twitter/X), Invidious (for YouTube), and Libreddit (for Reddit) display content from major platforms without logging you in or tracking your behavior. You get the content, they don't get your data.

**Interface preferences**: Reddit's old.reddit.com provides the classic interface many users prefer. Some news sites have cleaner mobile versions. Redirects let you always land on your preferred version.

**Regional routing**: Automatically redirect international domains to your local version, or vice versa.

### How do I enable a predefined redirect?

1. Open the app and go to **Redirects**
2. Browse the list of predefined rules
3. Toggle the switch next to any rule to enable it
4. The redirect is active immediately, no restart needed

### How do I create a custom redirect?

1. Go to **Redirects** tab
2. Tap the **+** button
3. Enter:
   - **Pattern**: The URL you want to redirect FROM (e.g., `reddit.com`)
   - **Replacement**: Where to redirect TO (e.g., `old.reddit.com`)
   - **Title** (optional): A friendly name for this rule
4. Tap **Save**

You can use exact matches or regular expressions (regex) for advanced patterns.

### Can I use regex capture groups and variables?

Yes. Wrap any part of the pattern you want to keep in parentheses `()` and reference it in the replacement with `$1`, `$2`, etc.

**Example: open work links in Microsoft Edge**

- Pattern: `(https?://.*myworkdomain.*)`
- Replacement: `microsoft-edge:$1`

This captures the entire matched URL into group 1 and pastes it after `microsoft-edge:`, so the link opens in Edge instead of Safari.

**Example: force the German Amazon domain**

- Pattern: `https://www\.amazon\.com/(.*)`
- Replacement: `https://www.amazon.de/$1`

You can use multiple capture groups in the same rule (`$1`, `$2`, ...). This makes Trackless Links work like Velja for per-domain browser/app routing.

### Can I reorder my redirect rules?

Yes. Order matters because the first matching rule wins. To reorder:

1. Go to **Redirects**
2. Long-press and drag rules to rearrange them
3. Your priority is saved automatically

### My redirect is not working. What is wrong?

Check these common issues:

- Is the rule **enabled**? (toggle switch is on)
- Is the pattern correct? (test with a simple exact match first)
- Is another rule matching first? (check rule order)
- Are you testing in Safari? (the extension only works in Safari, not other browsers)

---

## Tweaks

### What are tweaks?

Modern websites often restrict what you can do in your own browser. They disable text selection to prevent copying, autoplay videos to boost engagement metrics, and show intrusive popups to keep you from leaving.

Tweaks restore control to you. Trackless Links includes over 20 sophisticated browser modifications organized into six categories.

All tweaks are opt-in, so you control which ones to enable.

### Complete List of Tweaks

#### Reading & Interaction

| Tweak | What it does |
|-------|--------------|
| **Disable "Are you sure you want to leave?" dialogs** | Prevents annoying "Are you sure you want to leave?" prompts when you navigate away or close a tab. |
| **Disable forced new tabs (target=_blank)** | Stops sites from forcing links to open in new tabs (target="_blank"). Links open in the same tab by default. |
| **Ignore #:~:text fragments** | Removes Chrome-style #:~:text= fragments from URLs so pages do not auto-scroll to highlighted text. |

#### Cookie & Consent Banner Blocking

See the dedicated [Cookie & Consent Banner Blocking](#cookie--consent-banner-blocking) section below for full details on modes, how it works, and troubleshooting.

| Tweak | What it does |
|-------|--------------|
| **Block browser & app nags** | Hides "Get Chrome", "Switch to Edge", and "Open in App" banners, including the "Open App" buttons on Reddit, YouTube, Instagram, LinkedIn, and Google. |

#### Media Controls

| Tweak | What it does |
|-------|--------------|
| **Always show play/pause controls** | Forces native browser controls on audio and video players, even when sites hide them. |
| **Block autoplay** | Stops video and audio that start without your interaction, including players that a page starts from a script. Media you start yourself plays normally. |
| **Apply default speed** | Sets all media to your preferred playback speed (0.5x to 3.0x). |
| **Keep speed during session** | If the site or player changes the speed, Trackless Links sets it back to your default. |
| **Pause all media on page load** | Pauses every audio and video element when a page loads. |
| **Enable Picture-in-Picture** | Restores PiP functionality on sites that try to disable it. Adds a direct 1-tap PiP button inside YouTube's player and a universal **Picture in Picture** action inside the Trackless Safari popover on any video page. On YouTube, you can also swipe up, lock your device, or long-press the video. |

#### Privacy & Clean-up

| Tweak | What it does |
|-------|--------------|
| **Clean URLs you copy** | Removes tracking parameters from links in text you select and copy on a web page. Safari's own **Copy Link** in the context menu is not covered; use **Clean & Copy** in the Share Sheet for that. |
| **Bypass common redirectors** | Resolves links that carry their destination inside the URL (Facebook, Reddit, Google, Outlook Safe Links, AWS click tracking including `/L0/` and `/CL0/`) and goes straight there - in Safari, the Share Sheet, and Shortcuts. Opaque shorteners like t.co or bit.ly are not resolved automatically, because that would require contacting the shortener before you do; in the Share Sheet, you can resolve them on tap with **Resolve**. |
| **Remove share IDs** | Removes the share IDs that YouTube, Spotify, Instagram, TikTok, and X add to links when you share them, such as `si` or `igsh`. Only applied on those sites, because the same short names mean something else elsewhere. Off by default. Applies in Safari, the Share Sheet, and Shortcuts. |
| **Keep links in Safari** | Forces links from the configured domains to open inside Safari instead of jumping into the installed app. Includes a per-domain list with Instagram, X (Twitter), YouTube, TikTok, Reddit, LinkedIn, Pinterest, and Spotify. All entries are off by default. You can also add custom domains. |

#### Extra Tweaks

| Tweak | What it does |
|-------|--------------|
| **Disable page zoom limits** | Removes restrictions on zooming in and out on mobile-unfriendly sites. |
| **Force dark mode** | Applies intelligent color inversion to create dark themes on any website. Preserves images and videos while transforming text and backgrounds. |
| **Disable animations** | Reduces or removes CSS animations and transitions. Helpful for accessibility and focus. |

#### Advanced (may break some sites)

In the app, this section is collapsed. When any of its switches is on, it shows how many.

| Tweak | What it does |
|-------|--------------|
| **Allow text selection & copy (bypass site blocks)** | Re-enables selection, copy, paste, and the context menu on sites that try to block them. If a web app's menus misbehave with it on, pause Trackless Links on that site. |
| **Allow drag & drop / text dragging** | Restores default text dragging and drag-and-drop behavior on sites that block it. |
| **Force visible scrollbars** | Makes scrollbars always visible instead of auto-hiding. May conflict with some layouts. |
| **Block window.close()** | Prevents websites from closing your tab or window via JavaScript. |

### How do I enable tweaks?

1. Go to the **Tweaks** tab
2. Browse the available options
3. Toggle any tweak on or off
4. Changes apply immediately

The switches that can break some sites are in the **Advanced (may break some sites)** section near the bottom. It is collapsed; tap it to show them. **Restore Defaults** at the very bottom resets all tweaks (see **How do I reset all tweaks?**).

### How do I reset all tweaks?

At the bottom of the **Tweaks** tab, tap **Restore Defaults** and confirm. Every tweak is turned off, including cookie banner handling, and the default speed goes back to 1.0×. Archive Search is turned back on. Filters, redirects, archive services, and Open in Safari domains are not changed.

### Why doesn't a tweak work on a specific site?

Some websites actively fight against modifications. If a tweak does not work:

- The site may be using aggressive anti-modification techniques
- Try disabling other extensions to rule out conflicts
- If Trackless Links breaks the site, pause it there (see **A website does not work properly with Trackless Links** under Troubleshooting)
- Report the issue on GitHub. We are always improving compatibility.

### What is the difference between "Always show play/pause controls" and "Block autoplay"?

- **Always show play/pause controls**: Shows the standard video and audio controls even if the site hides them
- **Block autoplay**: Stops video and audio that start without your interaction

You can use them together for maximum control.

### How do I use Picture-in-Picture on YouTube and in Safari?

With **Tweaks** → **Media Controls** → **Enable Picture-in-Picture** turned on (opt-in, off by default), Trackless Links makes Picture-in-Picture available with one tap across YouTube and other video pages in Safari:

- **Direct YouTube player button**: tap the new Picture-in-Picture button right inside YouTube's player controls on iPhone, iPad, or Mac.
- **Universal Safari popover button**: on any web page with a video, open the Trackless Links popover in Safari and tap **Picture in Picture** (or **Exit Picture in Picture**).

On YouTube, you can also swipe up to the Home Screen or lock your device for automatic Picture-in-Picture, or touch and hold the video for about half a second.

---

## Source Credibility

### What is Source Credibility?

Source Credibility is an optional warning system that helps you identify websites known for misinformation, fake news, or conspiracy theories before you spend time on them.

Trackless Links uses **[CRED-1](https://github.com/aloth/cred-1)**, an open research dataset of flagged domains from academic work on misinformation ([paper](https://doi.org/10.2139/ssrn.6448466)). When enabled, Safari can show a warning banner before or while you browse those sites.

### Is Source Credibility enabled by default?

No. Source Credibility is **off by default**.

You can enable it in the **Credibility** tab whenever you want. The optional **CRED-1 auto-update** feature is also off by default and must be enabled separately.

### How do CRED-1 auto-updates work?

If you turn on CRED-1 auto-updates, Trackless Links will periodically check for the latest published CRED-1 release and update the on-device dataset.

Important details:
- Auto-updates are **opt-in**
- The app still includes a bundled CRED-1 dataset so Source Credibility works without an initial download
- Checks and lookups stay **on-device** during normal browsing; Trackless Links does not send your browsing history anywhere
- You can turn auto-updates off again at any time in the **Credibility** tab

## Archive Search

### What is Archive Search?

The web is not permanent. Pages get deleted, articles get edited, and entire websites disappear. The Internet Archive's Wayback Machine and similar services preserve snapshots of the web, creating a historical record of what existed at any given time.

Archive Search gives you instant access to these preserved versions:

- Find deleted content or see what a page looked like before it was changed
- Access pages when a site is temporarily down
- Research how websites and their claims have evolved over time
- Verify quotes and citations that may have been altered

### How do I search an archive?

**From Safari:**
1. Open the page menu in Safari’s address bar. On Mac, use the Safari toolbar.
2. Select **Trackless Links** or **Trackless Links Pro**.
3. Tap the archive service you want (e.g., Wayback Machine)
4. The current page will be searched in that archive

**From any app (Share Sheet):**
1. Share a link from any app
2. Tap **Trackless Links**
3. Tap **Open in Wayback Machine** or another archive service you have enabled

### Can I add more archive services?

Yes. You can add custom archive services:

1. Go to **Tweaks** then **Archive Search** then **Configure Services**
2. Tap **+** to add a service
3. Enter the archive service URL pattern
4. The service is now available in the popup

### Should I enable "Strip Query Parameters"?

Recommended: Yes. This option removes tracking codes and other parameters before searching archives, which often leads to better matches. Disable it only if you need to search for a URL with specific parameters intact.

---

## Siri Shortcuts & Action Button

### What Siri Shortcuts are available?

Trackless Links includes five ready-to-use Shortcuts actions:

| Action | What it does |
|--------|--------------|
| **Clean URL** | Strips tracking parameters from a URL |
| **Check Credibility** | Looks up a domain in the CRED-1 dataset |
| **Clean & Check** | Cleans the URL and checks credibility in one step |
| **Clean All Links** | Cleans multiple URLs at once |
| **Open in Archive** | Searches the current page in a web archive service |

For automation in Shortcuts, use **Clean All Links in Text** to clean links in a message. The action returns the edited text.

### How can I open the link checker or QR scanner faster?

On supported devices running iOS or iPadOS 18 or later, add **Check Link** or **Safe QR Scanner** to Control Center or the Lock Screen, or assign either control to the Action button.

### How do I set up the Action Button?

To run a shortcut on an iPhone with an Action button:

1. Open **Settings → Action Button**
2. Scroll to **Shortcut**
3. Select any Trackless Links action (e.g., "Clean URL")
4. Press the Action Button to trigger it instantly

### Can I build custom workflows with Shortcuts?

Yes. All five actions are available in Apple's Shortcuts app. You can combine them with other apps to create automations - for example, clean a URL and then send it via Messages, or batch-clean your clipboard every morning.

### Do Shortcuts work without opening the app?

A shortcut can clean a URL in the background. The **Check Link** and **Safe QR Scanner** controls open the app so you can review the result yourself.

---

## Cookie & Consent Banner Blocking

### How does cookie banner blocking work?

Trackless Links uses a dual-layer approach:

1. **Native Content Blocker** - Safari hides banners at the rendering layer before the page finishes loading. No JavaScript overhead.
2. **JavaScript fallback** - For banners the Content Blocker misses, a lightweight script detects and removes them after page load.

This combination covers hundreds of cookie and consent banners across the web.

### What are the three modes?

| Mode | Behavior |
|------|----------|
| **Off** | No cookie banner interference |
| **Hide only** | Visually hides cookie banners without clicking anything |
| **Auto-reject** | Automatically clicks "Reject All" or "Essential only" buttons, then hides any remaining banners |

### Does this slow down page loading?

No. The native Content Blocker works at Safari's rendering layer - it is faster than JavaScript-based solutions because banners are hidden before they appear. There is no performance penalty.

### A cookie banner is not being blocked. What can I do?

Some banners use unusual implementations. You can:

- Make sure Cookie Banner Handling is **enabled** (check the Tweaks tab)
- Try switching to **Auto-reject** mode if you are using "Hide only"
- Report the site on GitHub - we regularly update the blocking rules

### Is this the same as "Experimental" cookie blocking from older versions?

This feature was labeled "Experimental" in earlier releases. It has since been significantly improved with a native Content Blocker engine and is now a stable, fully supported feature.

---

## Link Safety & Safe QR Codes

### How do I check a link without opening it?

On iPhone or iPad, go to **Overview** → **Check Link**. Copy a web address, a message with links, or an image of a QR code and tap **Paste & Check**. Review the address before deciding whether to open it.

Link cleaning and phishing checks run on your device. On iPhone and iPad, **Check Link** reads the clipboard only when you choose to paste.

### How do I keep a parameter for just one link?

On iPhone and iPad, compare the original link with the cleaned one. Expand **Link Details** to see what was removed and what stayed, like a video timestamp. Tap **Keep Once** next to a removed parameter to restore it for this link without changing your filters.

### Can I clean several links without rewriting my message?

Yes. Paste the whole message into **Check Link** on iPhone or iPad. Review each link separately, then tap **Copy Text**. The surrounding text and line breaks stay intact.

### How does the on-device link safety check work?

Whenever you inspect a link in the Share Sheet, scan a QR code, or test a URL inside Trackless Links (on iPhone, iPad, or Mac), the app automatically analyzes the destination directly on your device for common phishing signals:

- **Brand impersonation** on unrelated domains
- **Deceptive lookalike / Punycode domains** (`xn--...`), while accurately allowing legitimate international web addresses
- **Direct IP-address URLs** instead of normal domain names
- **Login-prefix tricks** (`https://trusted.com@evil.example`)
- **Suspicious top-level domains** frequently abused in phishing campaigns
- **Unencrypted HTTP** connections

The check runs on your device and warns you about signs of phishing. A link can still be unsafe even if you see no warning. For a single short link, **Resolve** contacts the shortener without cookies. Short links within a message are not looked up.

### How do I scan a QR code or screenshot safely?

To prevent QR phishing ("quishing"), Trackless Links lets you inspect any QR code before Safari opens it:

1. **Camera (iPhone & iPad):** Open **Overview** and tap **Safe QR Scanner** to scan a QR code directly
2. **Photos or screenshots (iPhone & iPad):** Tap **Share** on any photo or screenshot containing a QR code and choose **Trackless Links**
3. **Mac (Trackless Links Pro):** Drop or open a QR screenshot directly from **Overview**

Trackless Links decodes the QR code on-device, shows the real destination, runs the link safety check, lets you resolve short links on tap, and strips tracking parameters before you choose **Clean & Copy** or **Clean & Open in Safari**.

### How do I share a link as a Clean QR code?

When sharing a link from any app on iPhone, iPad, or Mac (Trackless Links Pro), open the Share menu, choose **Trackless Links**, and select **Share as Clean QR**. On Mac, you can also create Clean QR codes directly from **Overview**. Trackless Links generates a static, tracker-free QR code locally on your device that you can display or copy as an image in one tap.

---

## Share Sheet Integration

### How do I use the Share Sheet to clean links?

When you share links from other apps, tracking parameters come along for the ride. The Share Sheet extension lets you clean links before sharing them:

1. In any app (Safari, Reddit, X, etc.), tap the **Share** button
2. Tap **Trackless Links** (or **Trackless Links Pro**) in the row of apps. If it is not there, tap **More** and turn it on
3. Tap **Clean & Copy** to put the cleaned link on your clipboard, or **Clean & Open in Safari** to open it without trackers

Above the buttons, one line tells you what Trackless Links found: the trackers it removes, that the link is already clean, or that a short link such as t.co or bit.ly hides its destination. If the link only carries a share ID and **Remove share IDs** is off, the line says so. For short links, see **Can Trackless Links show where a short link leads?**

If you share text with several links, such as a message or a note, tap **Clean & Copy Text**. Every link in it is cleaned, and the text itself stays exactly as it was.

Now you can share a clean link that does not reveal where you found it or track everyone who clicks it. If **Remove share IDs** is on, IDs like `si` or `igsh` are removed as well.

The Share Sheet extension is available on iPhone, iPad, and Mac (with Trackless Links Pro, directly from Mail, Messages, Notes, and other Mac apps). On Mac, enable it once under **System Settings → Login Items & Extensions → Sharing** if needed.

### Can Trackless Links show where a short link leads?

Yes, in the Share Sheet on iPhone, iPad, and Mac, and on demand in the Mac Link Inspector (Trackless Links Pro). Share a t.co, bit.ly, TikTok (vm.tiktok.com) or Reddit share link to Trackless Links and tap **Resolve**. Trackless Links asks the shortener once where the link leads, without cookies, and shows the destination with its trackers removed. The destination site is not contacted until you open it. **Clean & Copy** and **Clean & Open in Safari** then use the destination.

If there is no connection, the short link stays as it is and you can tap **Try Again**.

After the first time, Trackless Links asks whether to resolve short links automatically. You can change this later under **Tweaks** → **Privacy & Clean-up** → **Short links**. It applies to the Share Sheet and Shortcuts only.

The Safari extension never resolves short links. Looking up every short link on a page in advance would tell the shortener about links you never open.

### Can I share to archives from other apps?

Yes. Use the same Share Sheet:

1. Tap **Share** on any link
2. Tap **Trackless Links**
3. Under **Or open in**, tap **Open in Wayback Machine** or another archive service you have enabled
4. Safari opens the archive's results for that link

---

## iCloud Sync

### How does iCloud sync work?

Your privacy settings travel with you. When you enable iCloud sync, your configuration syncs automatically across iPhone, iPad, and Mac via your personal iCloud account:

- **Filters** (tracking parameters)
- **Redirects** (custom rules and enabled state)
- **Tweaks** (all settings)
- **Archive services** (your configured services)

Privacy statistics (like your blocked tracker count) remain device-specific and do not sync. Paused sites also stay on the device where you paused them.

### Do I need to enable iCloud sync?

It is optional. iCloud sync is disabled by default. To enable it:

1. Go to **Settings** in the app
2. Find **iCloud Sync**
3. Toggle it **on**

Your settings will now sync across all devices signed into the same iCloud account.

### My changes are not syncing between devices. What is wrong?

Check these:

- Is iCloud sync **enabled** on both devices?
- Are both devices signed into the **same iCloud account**?
- Is iCloud Drive enabled in **System Settings** (Mac) or **Settings** (iOS)?
- Are both devices connected to the internet?
- Try force-quitting and reopening the app

If sync still does not work, try toggling iCloud sync off and back on.

### Can I use Trackless Links without iCloud?

Yes. iCloud sync is completely optional. The app works perfectly fine storing all settings locally on each device.

---

## Tips & Tricks

### How can I see what tracking parameters were removed?

Check the **Statistics** on the main dashboard. It shows:
- Total URLs cleaned
- Redirects applied

When you share a link to Trackless Links, the line above the buttons names the trackers it removes.

In Safari on iPhone or iPad, open the Trackless Links menu to see how many parameters match your filters. Tap **Copy Clean Link** to copy the result when the link changes.

### Can I export my settings?

Settings stay on your device unless you enable sync through your personal iCloud account.

### Does Trackless Links slow down browsing?

No. The extension is extremely lightweight and processes URLs in milliseconds before pages finish loading. You will not notice any performance impact.

### Can I use Trackless Links with other Safari extensions?

Yes. Trackless Links is designed to work alongside other extensions. If you experience conflicts, try adjusting the execution order in Safari's extension settings.

### What is the difference between Trackless Links and Trackless Links Pro?

| Feature | Trackless Links | Trackless Links Pro |
|---------|----------------|---------------------|
| iPhone and iPad | Yes | Yes |
| Mac app | No | Yes |
| iCloud sync | Yes | Yes |
| Pricing | One-time purchase (iOS only) | Universal purchase (all platforms) |

Trackless Links Pro is a universal purchase. Buy once and use on iPhone, iPad, and Mac.

---

## Troubleshooting

### I cannot find the extension in Safari

Make sure:
- You have installed the app from the App Store
- You have opened the app at least once
- You’re looking for the name of the app you installed: **Trackless Links** or **Trackless Links Pro**

### Links are not being cleaned

Check:
- Is the extension **enabled** in Safari?
- Did you grant the necessary permissions?
- Are there any filters **enabled** in the Filters tab?
- Is Trackless Links paused on this site? In Safari, open Trackless Links and tap **Resume on this site**, or in the app go to **Settings** → **Paused Sites** and tap **Resume**

### My custom redirect is not working

- Double-check the pattern syntax (try an exact match first)
- Make sure the rule is **enabled**
- Check that no other rule is matching first (rule order matters)

### A website does not work properly with Trackless Links

Pause Trackless Links on that site:

1. Open the site in Safari
2. Open the page menu in Safari’s address bar. On Mac, use the Safari toolbar. Select **Trackless Links** or **Trackless Links Pro**.
3. Tap **Pause on this site**. The page reloads

On a paused site, Trackless Links does not clean links, apply tweaks, or hide banners. The pause also covers the site's subdomains. To undo it, tap **Resume on this site** in the same place, or in the app go to **Settings** → **Paused Sites** and tap **Resume**.

Paused sites are kept on each device and are not synced through iCloud. The source credibility warning still appears on paused sites, because it only warns and does not change the page.

If you know which tweak causes the problem, you can also turn off just that tweak in the **Tweaks** tab.
