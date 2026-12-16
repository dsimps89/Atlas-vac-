# THE ATLAS — development preview
Node 22, no dependencies. Run `npm start` and open localhost:3000. Upload contents to a private GitHub repository and deploy as a Render web service (not GitHub Pages). Set DATA_DIR to persistent disk, ADMIN_TOKEN to a strong random secret, STRIPE_SECRET_KEY to a Stripe test key, PUBLIC_BASE_URL to the HTTPS deployment URL. Never commit credentials. Checkout is disabled without configuration. Payment is checked server-side when purchaser refreshes report; no webhook yet. Keep browser access token; account recovery and multiple purchases are not implemented. Single-process JSON storage only. Admin manually reviews public historical content; no credential upload. No photo upload, new-operation workflow, full source import, real GIS, pinch gestures or server PDF engine yet. Browser print-to-PDF is available for purchased text reports. Seven broad historical sample entries, schematic map and synthetic phase points; graph coordinates are illustrative, not analytical. No current operational information or sensitive details. Do not launch commercially before security, privacy, moderation, legal, accessibility and payment testing. Published entries are contributor-immutable, with admin corrections and restriction for legal needs. No refund workflow yet. Back up storage securely. 

## V1.1 second pass
Multiple purchases are retained in the same browser (not an account system). Payment verification checks the Stripe session reference and mode. Publication requires explicit review confirmation; corrections require a reason and retain previous text. Draft clearing resets consent and year. Added historical keyword shortcuts. Existing records remain compatible. Browser storage is not a durable cross-device entitlement; do not clear it. No live Stripe testing, photo upload, full source import or credential verification in this release. Use only publicly releasable historical material; no current operational details.

## V1.2
Adds two-finger pinch/pan, pause/reset controls, purchased-report keyword frequency bars, and constant-time administrator token comparison. Browser gestures and Stripe require manual testing. No schema migration. Historical sample map remains unchanged.

## V1.3
- Administrators can verify a pending Stripe checkout independently of the buyer returning to the site.
- Review actions are filtered by publication status. Checkout button is disabled during submission.
- Public archive refreshes every minute; report snapshots display generation time and story count.
- Added baseline Content Security Policy (inline scripts/styles still allowed).
- No schema migration. Stripe live testing, photos, account recovery, full import and server PDF remain outstanding.

## V1.4 historical catalogue
All 523 source record headings imported from the supplied wall chart, using operation name and start year only. Search by name or year. This is a historical index, not a verified current-status database; detailed mission descriptions, current status and precise locations are not imported. The existing map remains a seven-example schematic. Existing purchases remain keyed by operation name; legacy aliases are not migrated. Stripe and browser PDF limitations remain unchanged.
