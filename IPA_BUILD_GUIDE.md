# YumEdit unsigned IPA build

1. Create a GitHub repository you own and upload the complete contents of this folder (including `.github/workflows/build-unsigned-ipa.yml`).
2. Open the repository's Actions tab.
3. Select **Build YumEdit unsigned IPA** and choose **Run workflow**.
4. Wait for the workflow to finish successfully, open the run, and download the **YumEdit-unsigned-IPA** artifact.
5. Extract the downloaded artifact ZIP; it contains `YumEdit-unsigned.ipa`.

This workflow builds an **unsigned** IPA. It does not provide an Apple signing certificate or provisioning profile. Sign the IPA with your own authorized signing method before installing if your installer requires a signed IPA.

The project sets an iOS 26/27 deployment target in its Xcode configurations. The GitHub-hosted macOS runner must include a sufficiently recent Xcode/iOS SDK; if the build log reports an unsupported deployment target or missing SDK, the runner's Xcode version must be updated before the workflow can succeed.
