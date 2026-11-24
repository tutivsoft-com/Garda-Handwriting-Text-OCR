# Garda 5.7.73 desktop acceptance

On 24 November 2026, the public Garda release ran in an isolated Obsidian Desktop 1.15.1 vault on Windows. The released plugin files came from GitHub. All three SHA-256 hashes matched the release digests, the tag, and public main at `0ffc074e16c1a4570784b61d7884d13bf9ff322d`. The release tag resolves to `ab212c33f99d9dea3b81efa89284a1b5cabe7962`. [Garda 5.7.73 release](https://github.com/tutivsoft-com/Garda-Handwriting-Text-OCR/releases/tag/5.7.73)

The vault used tiny synthetic handwriting images and a two-page synthetic PDF. The checks used Obsidian's editor, command palette, menus, settings, dialogs, and clipboard. Garda ran its normal local image and PDF preparation. Local fixtures supplied the account, billing, and predetermined recognition responses. Live OCR accuracy, email delivery, and payment fulfillment were outside the fixture coverage.

## Findings in 5.7.73

| Case | Observed result |
| --- | --- |
| Literal percent in a wiki embed | Replace rejected the link even with the cursor inside it. The percent sign remained in the original embed and Garda made zero OCR requests. An encoded Markdown link to an unchanged image replaced correctly. |
| PDF in a minimized window | With animation frames paused, the run stayed on page 1 for at least 12 seconds with zero recognition requests and zero fixture debit. Cancel ended the operation. The same two-page input completed in a visible window. |
| Cancel during the first attachment read | Garda acknowledged Cancel while a test-held read was pending. After the read was released, it still made one recognition request, committed one fixture page, and wrote a transcription note. Cancel during a delayed recognition response left no transcript or fixture debit. |
| Pending purchase placement and recovery | The elapsed timer appeared in Everyday settings, outside Buy credits. After one Settings reopen the saved pending checkout had no visible recovery actions. On a subsequent pass Check payment and Cancel current purchase appeared outside the offers and worked. Both simulated checkouts were canceled with zero purchased credits and zero checkout-browser launches. |

## Cases exercised

| Surface | Observed result |
| --- | --- |
| Account | Signed-out setup, both recovery emails, verification-pending registration, Connect, installation linking, balance refresh, and Sign out. The fixture signed in with five free and 26 purchased pages. Password stayed out of persisted settings. Fresh OCR required sign-in after Sign out. |
| Settings and Help | Simple and Advanced modes, automatic windows on and off, debug logging, version footer, diagnostic copy, Help in Settings and the palette, Help extraction and account actions, and the five Help and two account disclosures. External account and reset destinations were checked locally. |
| AI connection | Success, temporary failure, and recovery appeared in the UI. Test connection sent zero attachments. |
| Offers | USD, both synthetic packs, unavailable catalog, and recovered prices. Selecting the alternate pack while a checkout was pending did not create a second request. |
| Import and formats | Obsidian imported a synthetic PNG through editor Paste and Garda wrote a transcript. Fresh PNG, JPEG, BMP, GIF, and WebP inputs produced output. Valid TIFF and deliberately invalid HEIC generated no recognition request or debit on this desktop. |
| OCR destinations | Clipboard, append, replace, and new note. Clipboard and append reused one recognition request and one fixture credit for an unchanged input. Low-confidence text was available to copy while its embed stayed intact. A visible-window PDF created an ordered two-page note from two JPEG requests and a single two-page debit. |
| Commands and menus | All 11 registered palette actions, file and editor context menus, folder batch, and overlapping multi-selection. Selecting both a folder and its attachment produced one output for that attachment. |
| Batch and guards | Recursive batch, unsupported text file exclusion, mixed results, opening a transcript, failed-only retry, and Close. With automatic windows off, completion still appeared as a notice. Empty folder, wrong cursor, missing source, missing append target, and idle cancel all showed guidance. |

## Screenshots

The captures show the public 5.7.73 desktop renderer. The visible email ends in `example.invalid` and belongs to the fixture.

| Capture | What it shows |
| --- | --- |
| [01 - Account setup](01-account-setup.png) | Empty password field, Connect, recovery, and the credit refresh control. |
| [02 - Verification pending](02-verification-pending.png) | Registration waits for verification before sign-in. |
| [03 - Advanced diagnostics](03-advanced-diagnostics.png) | Debug logging, diagnostic copy, and the 5.7.73 footer. |
| [04 - Pending purchase](04-pending-purchase.png) | The timer and progress panel within Everyday settings. |
| [05 - Help](05-help.png) | Help actions and expanded command guidance. |
| [06 - Command palette](06-command-palette.png) | All 11 actions in the Obsidian palette. |
| [07 - Literal percent rejected](07-literal-percent-rejected.png) | The cursor in the unchanged embed and the rejection notice. |
| [08 - Appended transcript](08-append-preserves-embed.png) | The original synthetic image and the text appended below it. |
| [09 - Two-page PDF transcript](09-two-page-pdf-transcript.png) | Both pages appear in the original order. |
| [10 - Batch results](10-batch-results.png) | One success, one failed attachment, and the retry control. |
