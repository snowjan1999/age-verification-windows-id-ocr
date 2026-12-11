# Age Verification with Anti-Spoofing Windows .NET ID OCR, a small integration example

Check that a face belongs to a live person before an age-restricted action is allowed.

Age Verification with Anti-Spoofing is a common need for teams building with Windows (.NET ID OCR). This project gives you a working base that uses the FaceOnLive SDK.

## Highlights

- Live capture check before age-gated purchases
- Presentation attack detection for photos and masks
- Simple pass or fail result for your app
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows), written in C#
- Includes a browser capture page in `frontend/` and a backend in C#

## Quick start

1. Download the SDK files from [ID-Card-Passport-Recognition-SDK-Windows releases](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [ID-Card-Passport-Recognition-SDK-Windows](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows).
4. Start the on-premise SDK service on port 8082, activate it with your license, then start this backend and open `frontend/index.html` in a browser.

Tip: Flat surfaces and even lighting give cleaner MRZ and OCR reads.

## Requirements

- .NET SDK
- Windows 10 or Windows 11
- The FaceOnLive ID Card and Passport package

## About this use case

An age-gated action needs a live person, not a photo of one. Return only a pass or fail flag to the front end so no extra personal data leaves the server.

## Security notes

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Project layout

```
age-verification-windows-id-ocr/
├── README.md
├── .gitignore
├── Program.cs
├── Controllers/VerifyController.cs
├── Services/DocumentReader.cs
├── AgeVerificationAntiSpoofing.csproj
├── frontend/index.html
├── frontend/styles.css
└── frontend/app.js
```

## Related FaceOnLive SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

## Feedback

Found something off? Open an issue here. Engine questions belong in [ID-Card-Passport-Recognition-SDK-Windows](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows).
