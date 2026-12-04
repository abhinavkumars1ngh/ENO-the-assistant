# Testing ENO on iPhone

The personal iPhone build installs directly from a Mac using Xcode and a free
Apple ID. A tester who has access to the mobile source checkout can use its
`scripts/install-iphone.sh` helper with their personal team ID and device ID.
Connect the iPhone, unlock it, enable Developer Mode and sign into Xcode first.
Personal Team provisioning expires after seven days. Rebuild and install over
the existing app with the same team and bundle ID to renew it.

TestFlight distribution requires Apple Developer Program membership. There is
currently no public TestFlight invitation for ENO.

[Apple developer membership options](https://developer.apple.com/support/compare-memberships/)
