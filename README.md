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
The server checks the signature before filtering private fields. The browser
does not verify the filtered JSON, preview image or original file independently.
