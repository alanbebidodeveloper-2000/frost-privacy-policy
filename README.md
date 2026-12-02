# Frost privacy policy

Static website for Frost (com.alandev.frost).

## Deploy

1. Create a public repository named `frost-privacy-policy` on GitHub.
2. Upload `index.html` and `.nojekyll` to the root of the `main` branch.
3. In Settings → Pages, select Deploy from a branch, `main`, `/ (root)`, and Save.
4. Use the actual HTTPS URL shown by GitHub Pages. Typical URL: `https://YOUR-USERNAME.github.io/frost-privacy-policy/`. Verify in a private browser.
5. Set the same URL in Play Console and in `app/src/main/res/values/strings.xml` (`privacy_policy_url`), then rebuild and test.

## Before publishing

Confirm the publisher name and monitored email copied from the supplied HTML match the Play listing. Review the policy against the exact signed release. The audit did not inspect a signed AAB or verify network traffic; Android backup is enabled. Confirm final SDKs, backup settings, audience and Data safety answers. If data practices change, update this page. Keep the internal audit and Data safety worksheet out of this public repository.
