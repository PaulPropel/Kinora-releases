# Security policy

## Reporting a security problem

If you find a security problem in Kinora, please tell us privately rather than opening a public issue. Contact Leonard Harvey Limited through https://www.leonardharvey.com/start and put "Kinora security" at the start of your message.

Please include:

- the Kinora version, which is shown in About Kinora
- whether it happens on a Mac or on Windows
- what goes wrong, and the steps to make it happen

We'll acknowledge your report as soon as we can, keep you updated while we work on a fix, and credit you in the release notes if you'd like.

## Supported versions

Security fixes go into the latest release. Kinora checks for new versions by itself unless you turn that off in Settings, so keeping it up to date is the best protection.

## How releases are protected

- The Mac app is signed with an Apple Developer ID and notarised by Apple.
- Every release lists the SHA-256 checksum of each download in SHA256SUMS.txt, and Kinora checks an update against its published checksum before installing it.
- The Windows installer isn't code signed yet, so SmartScreen may warn you the first time you run it.
