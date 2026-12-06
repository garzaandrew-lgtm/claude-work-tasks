# crowpanel-fw

Encrypted firmware for Andrew's CrowPanel 7" calendar display.
The panel polls `version.txt` and pulls `fw-<N>.bin.enc` (AES-256-CTR + HMAC-SHA256).
Files here are useless without the device keys. Do not edit by hand.
