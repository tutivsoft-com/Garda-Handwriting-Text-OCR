# Garda AI Handwriting Text OCR

Extract text from supported vault images and PDF pages into the selected destination.

## Release 5.7.79

Improves OCR cancellation, signed-out balance handling and error reporting. Local build and tests passed. [Published on GitHub](https://github.com/tutivsoft-com/Garda-Handwriting-Text-OCR/releases/tag/5.7.79) and confirmed in Obsidian Community on 4 December 2026.

## Use

Install or update the plugin through Obsidian Community plugins, enable it, and open its settings. Select a supported image or PDF, then choose a clipboard or note destination. The folder batch command handles supported attachments in the folder and its subfolders.

## Account and billing

Connect your Constance account in plugin settings. If you create an account, confirm the email link and then connect again. Authentication, current offers, free allowance, purchased balance and payment confirmation use the Constance v2 service at https://app.tutivsoft.com.

Current paid names, descriptions, prices, currencies and included units come from the payment provider through Constance. Refresh the displayed offers before buying. If current pricing cannot be verified, buying is unavailable. Only canonical payment fulfillment grants credits. A completed purchase stays saved until the refreshed balance is saved and acknowledged. Pending requests retain their original identity after a retry or restart. Account and Buy credits use separate theme-aware sections with standard Obsidian controls. Balance summaries stay with Account. Purchase progress and elapsed time appear directly below the offers. Automatic checks begin after three seconds, then every five seconds for up to five minutes. Check payment and Cancel current purchase are the only purchase-status actions. Completion requires canonical fulfillment, a saved refreshed balance and acknowledgement of the original purchase. A browser return or timer does not grant credits.

New purchases use Paddle and USD. Existing historical purchases retain their original provider. No payment credentials are bundled in the plugin.

## Privacy and recovery

Account requests send authentication and billing information to Constance. Passwords are not saved. Session credentials and recovery state are kept in local plugin settings. Billing requests do not contain note or image contents. Requested AI actions send the selected input directly to the existing AI service. Basic app usage events use the existing analytics service without note contents. On Windows, the plugin sends startup and plugin error reports to Datadog separately from the local diagnostic buffer. Reports include the plugin version, platform, error details and recent action names. Credentials are redacted; details from a failed operation can include file paths or content.

Uncertain older billing records are retained and are never replayed as new v2 charges. Connect the original account and contact support if an earlier operation needs recovery.

## Earlier release 5.7.75

Improves desktop OCR and purchase flows, including OCR cancellation. [Release on GitHub](https://github.com/tutivsoft-com/Garda-Handwriting-Text-OCR/releases/tag/5.7.75).

## Compatibility

Version 5.7.73 renamed the plugin to Garda AI Handwriting Text OCR.

Version **5.7.79** requires Obsidian **1.5.0** or later.

See the [offline interface checks](docs/acceptance/2026-12-17/README.md) for examples of the settings and batch results.

## Support

Choose **Open Help** in Garda settings or run **Open documentation** from the command palette. Expand **Common problems** for account recovery. For a billing problem, retain the original purchase or operation identity and use the account portal. Do not share passwords or session tokens.
