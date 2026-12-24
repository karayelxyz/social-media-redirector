# Store listing copy — Social Media Redirector

Paste-ready English text for the Chrome Web Store, Microsoft Edge Add-ons and Firefox AMO.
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
