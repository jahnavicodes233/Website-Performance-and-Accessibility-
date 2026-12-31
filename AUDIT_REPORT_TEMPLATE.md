# Website Performance and Accessibility Audit Report

**Student:** [Your name]  
**Website:** [Your deployed portfolio URL]  
**GitHub repository:** [Your repository URL]  
**Date:** [Date]  
**Lighthouse device setting:** Mobile

## 1. Lighthouse results

Enter the real scores from Chrome DevTools. Use the same mobile setting before and after.

| Category | Before | After |
|---|---:|---:|
| Performance | [ ] | [ ] |
| Accessibility | [ ] | [ ] |
| Best Practices | [ ] | [ ] |
| SEO | [ ] | [ ] |

**Before screenshot:** [Insert screenshot]  
**After screenshot:** [Insert screenshot]

## 2. Issues found and explanations

Replace these examples with issues actually reported by your first Lighthouse run.

1. **Images were too large.** Large image files can take longer to download, especially on mobile connections.
2. **Images did not have explicit dimensions.** The browser may not reserve space before an image loads, which can cause layout movement.
3. **Below-the-fold images loaded immediately.** Lazy loading can delay off-screen images until they are closer to the viewport.
4. **Text contrast was too low.** Some visitors may find text difficult to read when foreground and background colours are too similar.
5. **The page title was missing or unclear.** A useful title helps users and search engines understand the page.
6. **The meta description was missing.** A concise description can explain the page in search results.

## 3. Fixes completed

Only mark a fix as complete after applying it to your own website.

| Issue | Change made | Verified? |
|---|---|---|
| Large images | Resized and compressed images; used WebP where suitable. | [Yes/No] |
| Missing dimensions | Added width and height attributes to images. | [Yes/No] |
| Off-screen images | Added loading="lazy" to suitable images below the fold. | [Yes/No] |
| Low contrast | Changed text/background colours and rechecked contrast. | [Yes/No] |
| Page title | Added a clear title element. | [Yes/No] |
| Meta description | Added a concise meta description. | [Yes/No] |

## 4. Keyboard navigation test

- [ ] I can move through interactive elements using Tab.
- [ ] Shift+Tab moves backwards.
- [ ] Focus is visible.
- [ ] Enter activates links.
- [ ] The skip link works, if present.

**Notes:** [Write what you observed.]

## 5. WAVE accessibility test

**WAVE page tested:** [URL]  
**Errors:** [Actual number]  
**Alerts:** [Actual number]  
**Contrast errors:** [Actual number]  
**What I fixed:** [Explain]  
**What I could not fix:** [Explain honestly, or write "None".]

## 6. Comparison and conclusion

After making the changes, I ran Lighthouse again using the same mobile setting. The scores changed from [before summary] to [after summary]. The main improvements were [mention actual improvements]. Remaining issues include [list remaining issues, or "None identified"].

## 7. Submission links

- Portfolio: [URL]
- GitHub repository: [URL]
- Google Docs report (if used): [Anyone with the link can view URL]
