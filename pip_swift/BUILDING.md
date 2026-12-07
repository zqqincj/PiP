# Building the PiP iOS demo

The `pip_swift` target is built by the GitHub Actions workflow at `.github/workflows/build-ipa.yml`.

Run the workflow from the Actions tab or push a change under `pip_swift/`. The workflow creates an unsigned IPA artifact named `PiP-unsigned-IPA`; sign it with Sideloadly before installing on a device.
