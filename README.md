MCX Crypto Wallet

A minimalist Android cryptocurrency wallet project focused on security, privacy and a simple user experience.

Project Overview

MCX Crypto Wallet is being developed to support self-custody cryptocurrency management, with private keys intended to remain under the user's control.

Planned Cryptocurrency Support

- Bitcoin (BTC)
- Ethereum (ETH)
- Tether (USDT) — TRC20
- Tether (USDT) — ERC20

Security Features Currently Implemented

- Six-digit PIN creation and confirmation.
- PIN-protected app access.
- Optional Android biometric authentication.
- PIN fallback when biometric authentication is unavailable.
- PBKDF2-HMAC-SHA256 salted PIN verification.
- AES-GCM encryption using Android Keystore.
- Screenshot protection.
- Re-authentication when returning to the app.
- Android backup disabled.

Planned Features

- Create and import wallets.
- Secure recovery phrase management.
- Local private-key storage and transaction signing.
- Send and receive cryptocurrency.
- QR-code scanning for wallet transfers.
- Network and address validation.
- Transaction fee estimation.
- Blockchain transaction broadcasting.
- INR cryptocurrency prices and charts.
- External cryptocurrency purchase providers supporting UPI and cards.

Technology

- Kotlin
- Android SDK
- AndroidX Biometric
- Android Keystore
- AES-GCM encryption
- PBKDF2-HMAC-SHA256

Current Development Status

Security preview — not production-ready.

The PIN and biometric app-access lock are implemented. However, wallet generation, private-key custody, recovery, QR camera scanning, transaction signing and blockchain broadcasting are not yet implemented.

UPI and card purchases are planned through external providers and are not integrated payment functionality in this build.

Do not deposit, store or transfer real cryptocurrency using this preview.

Build Instructions

1. Clone or download this repository.
2. Open the project in Android Studio.
3. Allow Gradle to sync dependencies.
4. Build the Android APK.
5. Install the APK on a compatible Android device.

Security Notice

Never share your recovery phrase, private keys, PIN or OTP with anyone. Do not commit secrets, credentials or wallet recovery information to GitHub.

Independent security review and testing are required before production use.

License

License to be determined.
