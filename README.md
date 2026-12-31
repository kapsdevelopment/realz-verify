# Realz Verify

Public verification website for Realz image proofs.

This site:
- displays the server result for the requested proof ID
- displays only public thumbnails
- uses the thumbnail URL returned by `public_verify` for shared proofs
- never accesses original images
- requires no authentication

Hosted on GitHub Pages at:
https://getrealz.app

A verified badge requires a matching ID, verified trust, no error and an
explicit verified result for the original proof signature from `public_verify`.
The server checks the signature before filtering private fields.

V1 and v2 previews are unsigned. For v3, the server also checks the publication
against the private capture. The browser loads the pinned ML-DSA-65 verifier,
checks the signed proof ID, revision, byte length and SHA-256 of the JPEG and
renders those same bytes. On failure it hides the preview. The browser never
receives the private capture JWS or original file.

Rebuild the verifier and licenses from the matching Realz backend checkout
before activating a new signing key. Run `npm ci` in `scripts/proof_v3_lab`,
then `node build-browser.mjs ../../../realz-verify/docs`. Update the script
versions in app.js and index.html together. Keep retired public keys for
existing proofs and exclude revoked keys from verification.
