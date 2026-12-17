# Garda 5.7.79 offline interface checks

On 17 December 2026, headless Chromium ran the public [plugin bundle](../../../main.js) and [stylesheet](../../../styles.css) at two viewport widths. Playwright drove the controls. A local stand-in supplied Obsidian components, an in-memory vault, command dispatch and a temporary clipboard. The screenshots show plugin content with simplified host styling. All offers and results are synthetic.

## Screenshots

| State | 820 px | 390 px |
| --- | --- | --- |
| Signed-out account | [Wide](wide/01-account.png) | [Narrow](narrow/01-account.png) |
| Expanded recovery and allowance guidance | [Wide](wide/02-guidance.png) | [Narrow](narrow/02-guidance.png) |
| Everyday settings and connection test | [Wide](wide/03-connection.png) | [Narrow](narrow/03-connection.png) |
| Advanced diagnostics | [Wide](wide/04-diagnostics.png) | [Narrow](narrow/04-diagnostics.png) |
| Expanded Help | [Wide](wide/05-help.png) | [Narrow](narrow/05-help.png) |
| Signed-out offers and invalid pack | [Wide](wide/06-offers.png) | [Narrow](narrow/06-offers.png) |
| Pending purchase with recovery actions | [Wide](wide/07-pending.png) | [Narrow](narrow/07-pending.png) |
| One cached success and one uncached failure | [Wide](wide/08-batch.png) | [Narrow](narrow/08-batch.png) |
| Retry of the failed file only | [Wide](wide/09-retry.png) | [Narrow](narrow/09-retry.png) |
| Overlapping selection with two cached results | [Wide](wide/10-selection.png) | [Narrow](narrow/10-selection.png) |

## Regression cases

- Put the cursor inside a literal percent wiki embed or an encoded Markdown link. Both resolved to the sample image. Moving outside the embed prevented replacement.
- Hold the initial attachment read, request another operation, cancel the first and finish the read. Garda rejected concurrent work and created no note.
- Supply cached text to each destination. Copy, append, replace and new note worked. Repeating new note preserved the first file and added a numeric suffix. A page flagged for review left the embed intact. A changed source or edited embed stopped the corresponding output.
- Select a folder together with its files. Each eligible attachment appeared once. Retry included only the failed attachment. Turning automatic windows off kept the completion notice without opening a dialog.
- Try an empty email, a missing password and an unavailable account service. Each produced guidance. Signed-out refresh requested a connection. With a simulated linked account, choosing another offer during a pending checkout produced a warning.
- Switch between Simple and Advanced, open Help and copy diagnostics. The settings footer and copied diagnostics matched the [manifest](../../../manifest.json) version.

## Limits

The host blocked external requests. Cached pages bypassed decoding, recognition and credit consumption. The checks did not establish native Obsidian behavior, mobile keyboard or touch handling, live authentication, email delivery, payment settlement, analytics delivery or OCR accuracy. The [earlier desktop record](../2026-11-24-public-release/README.md) covers a different version.
