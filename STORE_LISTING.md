# Store listing copy — Social Media Redirector

Paste-ready English text for the Chrome Web Store (listing and Privacy tab), Microsoft Edge Add-ons and Firefox AMO.
Only the short fields differ per store; the long description is shared by all three.

Keep this file in sync with the shipped extension: `DEFAULT_INSTANCES` in `Extension/background.js`,
`INSTANCE_INFO` in `Extension/popup.js`, and the permissions and host access in `Extension/manifest.json`.
Update it whenever defaults, front-ends, features or permissions change. Last written for 1.2.3.

## Short description

### Chrome Web Store summary / Firefox AMO summary

```
Browse Instagram, X, TikTok and Threads without an account — every page opens on an alternative front-end.
```

(If the Chrome form does not let you edit the summary, the current manifest description is fine:
`Redirects Instagram, X, TikTok, Threads to alternative front-ends.`)

### Microsoft Edge Add-ons short description (limit 268 characters)

```
Redirects Instagram, X, TikTok and Threads pages to alternative front-ends that open without an account. One switch per platform, default or your own instance. No data collected, no tracking, no remote code.
```

## Long description (Chrome Web Store / Edge Add-ons / Firefox AMO)

```
Social Media Redirector opens Instagram, X, TikTok and Threads links on alternative front-ends that serve the same posts, profiles and videos without asking you to log in. No account needed.

HOW IT WORKS
• One switch per platform. Turn a platform on and its pages are redirected automatically through the browser's built-in declarativeNetRequest rules. The rules are rebuilt whenever you change a switch or an instance, so the original page never renders.
• Turn a switch off and that site opens untouched — nothing is rewritten.
• Login redirects are handled. Instagram's ?next= and X's redirect_after_login targets are followed to the real page instead of stopping on a login screen.
• In-page navigation is handled too. When a site changes the URL without a full page load (for example, a TikTok video opened from a profile), the extension notices and moves the tab to the matching front-end page.

DEFAULT FRONT-ENDS
• Instagram — kittygr.am (a kittygram instance). Enter any other kittygram instance host with the gear next to Instagram.
• X — xnotme.com (a shitter / teapawt instance). Enter any other compatible instance host with the gear next to X.
• TikTok — exporttok.com by default. Switch between exporttok.com, tikvib.com and viewtikstories.com with the gear next to TikTok. Each front-end has its own URL layout, so profiles, videos, tabs and playlists are mapped per front-end.
• Threads — shoelace.mint.lgbt.

Your choices are saved locally in the browser. If a public instance goes down, pick another one from the instance links shown in the popup.

PRIVACY
• No data is collected, transmitted or shared.
• No analytics, no telemetry, no remote code.
• The extension makes no network requests of its own — redirect logic runs entirely in your browser.
• Permissions: declarativeNetRequest and declarativeNetRequestWithHostAccess rewrite URLs locally; storage remembers your switches and instance choices; webNavigation catches login redirects and in-page URL changes.

NO EXTENSION? The landing page also generates a bookmarklet for the default front-ends.

The front-ends are independent third-party services; this extension is not affiliated with them, and their availability and privacy practices are outside our control.

Open source under the MIT license: https://github.com/karayelxyz/social-media-redirector
Landing page: https://karayelxyz.github.io/social-media-redirector
Privacy policy: https://karayelxyz.github.io/social-media-redirector/PRIVACY_POLICY.html
```

## Chrome Web Store — Privacy tab

Paste-ready text for the Chrome Web Store "Privacy" tab. Character counts include spaces and
newlines and are within the 1000-character limit.

### Single purpose (178/1000)

```
Redirect social media pages (Instagram, X, TikTok, Threads) to privacy-respecting alternative front-ends (kittygram, shitter, exporttok, shoelace) using browser-native DNR rules.
```

Optional wording naming the X front-end variants explicitly (188/1000):

```
Redirect social media pages (Instagram, X, TikTok, Threads) to privacy-respecting alternative front-ends (kittygram, shitter / teapawt, exporttok, shoelace) using browser-native DNR rules.
```

### declarativeNetRequest justification (369/1000)

```
Redirects supported pages with Chrome's native DNR engine. Rules are built at runtime by the service worker (declarativeNetRequest.updateDynamicRules) from a small table: 10 to 14 dynamic rules with all platforms on, fewer for each switch turned off. Rules only match main_frame and sub_frame requests; the extension never reads, intercepts or inspects network traffic.
```

### declarativeNetRequestWithHostAccess justification (326/1000)

```
Required alongside declarativeNetRequest so the rules can act on the hosts in host_permissions: the four source sites (instagram.com, x.com, tiktok.com, threads.com) and the four default front-ends users are sent to (exporttok.com, kittygr.am, xnotme.com, shoelace.mint.lgbt). Without it, redirects cannot fire on these hosts.
```

### storage justification (437/1000)

```
Stores the four platform toggles (instagram, x, tiktok, threads) and the chosen front-end hostnames for X, Instagram and TikTok in chrome.storage.local. storage.session holds a transient tabId to URL map (lastTabs, bounded and removed when a tab closes) and a navigation-receipt nonce; session storage is cleared when the browser closes. Everything stays in chrome.storage on the user's machine; nothing is synced, transmitted or shared.
```

### webNavigation justification (834/1000)

```
Observes main-frame navigations (frameId 0 only) on supported sites:
1. Login capture: when Instagram commits /accounts/login?next=... or X commits /i/flow or /i/jf/onboarding?redirect_after_login=..., reads the target parameter and forwards to the matching front-end URL.
2. In-page navigation: onHistoryStateUpdated fires when a site changes the URL without a full load (history.pushState, e.g. opening a TikTok video) and forwards the tab to the matching front-end page.
3. Documents DNR missed: if a supported page commits anyway (for example a response served by the site's own service worker), onCommitted forwards the tab immediately.
4. Tab memory: onCommitted keeps a bounded tabId to URL map for supported sites in storage.session so flipping a switch on can redirect the tab the user is already on.
No page content is read.
```

### Host permission justification (501/1000)

```
Each pattern matches a site the extension redirects from or sends the user to.

Sources (redirect FROM): *://*.instagram.com/*, *://instagram.com/*, *://*.x.com/*, *://x.com/*, *://*.tiktok.com/*, *://tiktok.com/*, *://www.threads.com/*, *://threads.com/*

Front-ends (redirect TO): *://exporttok.com/*, *://kittygr.am/*, *://xnotme.com/*, *://shoelace.mint.lgbt/* — declared because Firefox refuses a redirect to a host the extension has no permission for, and the same manifest ships to both stores.
```

### Data usage and certifications

Unchanged: no data-collection checkboxes are selected, all three certification checkboxes are
ticked, and the privacy policy URL stays
`https://karayelxyz.github.io/social-media-redirector/PRIVACY_POLICY.html`.
