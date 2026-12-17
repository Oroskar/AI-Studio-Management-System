# Reliability, privacy and recovery

## Financial integrity

Amounts are stored as integer minor units. Received funds, expected compensation, allocations and corrections have different meanings. A preview is not a write and an expected provider amount is not proof of a receivable. Server-side validation checks customer ownership, current state, capacity, financial bounds and duplicate conditions.

Serialized transactions and uniqueness constraints are combined with request identity and stored outcomes. Concurrent retries cannot simply append another receipt. Stale previews reject changed records. Financial changes use explicit corrections/refunds and preserved source history; nonfinancial recovery refuses unsafe dependent changes. These are tested application guarantees within the measured scenarios, not a certification of legal bookkeeping compliance.

## Encrypted backup architecture

A consistent local snapshot and selected private files are packaged, encrypted using a password-derived key and restored to a fresh directory. Restoration verifies integrity and revokes restored sessions/capabilities. The live database is not overwritten as a verification shortcut. Recovery passwords and owner-chosen destinations remain external to the application bundle. A same-device backup does not protect against loss of the device.

## Local access

The app uses loopback by default. Password-free desktop entry is a short-lived, one-use local capability that leads to a protected session; it does not make APIs anonymous. Origin, Host, peer and CSRF checks remain on state-changing workflows. The model, OCR and voice processing stay local. LAN/phone access is disabled pending a separate verified authorization mechanism.

## Public disclosure boundary

This repository contains no source code for the application, executable bundle, installer, model weights, private database, raw financial file, check image, backup, certificate, credential, raw evaluation conversation or customer record. Public screenshots were captured from a fresh fictional database in an anonymized copy. Displayed amounts are fictional. Original studio names, owner initials and local paths were removed from the capture build before capture; production screenshots were not reused.

Screenshots and animation are checked for metadata and OCR-readable identity/contact content. Text/assets and every reachable Git history object are scanned before review. No scanner can certify that information is universally safe; the exact public-file inventory and hashes are provided for owner approval. Publishing remains a separate action.
