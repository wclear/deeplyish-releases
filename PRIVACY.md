# deeplyish verifier: privacy policy

The deeplyish verifier browser extension does not collect, store on any server, sell or share any
personal data.

**What it does on your device.** It looks at the scripts, stylesheets, service worker and security
policy that deeplyish.com sends your browser, computes their hashes and compares them with the
public, signed list of releases in this repository. The hashes and the result stay in your browser.
It keeps the last list it fetched and the state of open deeplyish.com tabs in the browser's extension
storage, which you can clear by removing the extension.

**What it sends.** It fetches the release list and its signature from GitHub
(raw.githubusercontent.com) about every 30 minutes. That request carries nothing about you beyond
what any web request does (your IP address and browser, seen by GitHub).

**Saving to deeplyish.** When you choose Save to deeplyish, the selection, link, picture or page you
chose is handed to deeplyish.com's own share page in your browser, where you decide what to do with
it. It reaches deeplyish only as part of your own account, encrypted by the site, like anything you
write there. Pictures from other sites are read only if you grant the optional permission for that.

**Side panel (Chrome).** It shows deeplyish.com's own `/panel` page, with your to-do lists and a box
for a note. What you do there is the same as doing it on deeplyish.com.

The extension contains no analytics, no advertising and no third-party code.

Last changed: 30 November 2026.
