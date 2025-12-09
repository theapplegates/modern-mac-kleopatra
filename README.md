# Homebrew Kleopatra for macOS

This repository aims to provide a Homebrew tap for installing Kleopatra, the KDE Certificate Manager and GUI for OpenPGP/CMS cryptography, on macOS.

**IMPORTANT: Due to persistent and unresolved dependency issues when attempting to build from this tap directly, it is currently recommended to install Kleopatra using the proven and functional `algertc/kleopatra4mac` tap.**

This repository (`theapplegates/kleopatra-modern`) can still serve as a project reference, for documentation, or for future development efforts.

## Recommended Installation (using `algertc/kleopatra4mac`)

To get a working Kleopatra installation on your macOS system, please follow these steps:

1.  **Add the `algertc` tap:**

    ```bash
    brew tap algertc/kleopatra4mac
    ```

2.  **Install Kleopatra:**

    ```bash
    brew install algertc/kleopatra4mac/kleopatra
    ```

3.  **Complete Setup (Automatic Fixes Included):**

    Start the required background service:
    ```bash
    brew services start dbus
    ```

    Install and configure the PIN entry program (for password prompts):
    ```bash
    brew install pinentry-mac
    echo "pinentry-program $(brew --prefix)/bin/pinentry-mac" > ~/.gnupg/gpg-agent.conf
    killall -9 gpg-agent
    ```

    (Optional) Make it visible in Launchpad/Applications:
    ```bash
    cd /Applications && unzip $(brew --prefix kleopatra)/app.zip
    ```

## Troubleshooting

If Kleopatra doesn't start, try running it from the terminal to see error messages:

```bash
/opt/homebrew/bin/kleopatra
```

If you encounter a `libassuan.0.dylib` error, it should be automatically resolved by the `post_install` step of the `algertc/kleopatra4mac/kleopatra` formula. If not, you can manually create the symlink:

```bash
ln -s /opt/homebrew/opt/libassuan/lib/libassuan.9.dylib /opt/homebrew/opt/libassuan/lib/libassuan.0.dylib
```

---

## About this Repository (`theapplegates/kleopatra-modern`)

This repository was an attempt to port a modern Kleopatra (based on KDE Frameworks 6) to macOS via Homebrew. While the KF6 effort proved challenging due to dependency conflicts, the working KF5 formula has been integrated into `algertc/kleopatra4mac` to provide a functional solution for macOS users.

Contributions to improve the KF6 porting effort are welcome, but users should be aware of the complexities involved.