# Boogi Office

A private, password-protected dashboard page.

- `index.html` — locked page. The dashboard markup, styles and scripts are stored only as AES-256-GCM ciphertext and are decrypted in the browser after the password is entered.
- Key derivation: PBKDF2-HMAC-SHA256, 200,000 iterations. Nothing here is readable without the password.
