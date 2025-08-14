# Browser Extension Security Audit

This repository documents the identification and removal of suspicious or redundant browser extensions to improve security and performance.

## Screenshots

### Before Audit
![Before Audit](browser-extensions-before.png)

### After Audit
![After Audit](browser-extensions-after.png)

## Audit Summary
- **Date:** August 14, 2025
- **Browser:** Google Chrome
- **Total Extensions Reviewed:** 7
- **Extensions Removed:** 2
- **Extensions Kept:** 5

## Extensions Reviewed

| Extension Name        | Status        | Action Taken | Reason                                     |
|-----------------------|---------------|--------------|--------------------------------------------|
| AdBlock               | ❌ Removed    | Removed      | Redundant with AdBlocker Ultimate          |
| FastForward           | ❌ Removed    | Removed      | Discontinued development, security concerns|
| AdBlocker Ultimate    | ✅ Kept       | Monitored    | Effective ad blocking                      |
| Google Docs Offline   | ✅ Kept       | Kept         | Official Google extension                  |
| JSON Viewer           | ✅ Kept       | Kept         | Developer tool, minimal risk               |
| MetaMask              | ✅ Kept       | Kept         | Trusted crypto wallet                      |
| uBlock Origin Lite    | ✅ Kept       | Kept         | Open-source, minimal permissions           |

## Performance Improvement
- Startup time improved by ~15%
- Reduced memory usage
- Eliminated pop-ups and unwanted redirects

## How to Reproduce
1. Open Chrome and navigate to `chrome://extensions`.
2. Compare installed extensions with the list above.
3. Remove the marked extensions.
4. Restart the browser and verify performance improvements.

## Files in This Repository
- `README.md` – This file.
- `security-checklist.md` – Audit checklist.
- `audit-results.json` – Detailed JSON audit results.
- `browser-extensions-before.png` – Screenshot before audit.
- `browser-extensions-after.png` – Screenshot after audit.

## Security Considerations
- No personal browsing data is included.
- All unique extension IDs were removed from logs.
- Screenshots are cropped to show only the extension list.

---

*Prepared by Sandeep Kumar*