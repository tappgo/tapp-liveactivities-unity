# Changelog

All notable changes to `com.tapp.go.liveactivities`. Follows [Semantic Versioning](https://semver.org). Every Tapp package is
released at one version, and needs Tapp Core (`com.tapp.go`) at that same version.

## [2.5.0] — 2026-12-23

Resolves iOS `tapp-ios` v2.8.0, Android `com.tappgo` 2.6.0, contract revision 17.

## [2.4.0] — 2026-12-16

Resolves iOS `tapp-ios` v2.7.0, Android `com.tappgo` 2.5.1, contract revision 16.

### Improved

- **A Live Activity draws its images as soon as they are downloaded, is centred in the expanded Dynamic Island, and
  shows its minimal design when iOS 27 narrows the island.**
- **A tap on a Live Activity is recorded once, even before `Tapp.Configure`.**
- **The SDK keeps Tapp up to date with Live Activity push tokens, ended Live Activities and their campaigns, and the
  player's Live Activities setting.**
- **After `Tapp.Logout` or a change of user id, the previous player's Live Activity content stays cleared.**
- **Live Activity templates take less space in your App Group.**

## [2.3.1] — 2026-11-17

Resolves iOS `tappgo/tapp-ios` **2.5.1** and Android `com.tappgo` **2.3.1**, as pinned by Tapp Core. No change to this
package's API or settings.

- **iOS: a card's update token reaches Tapp while the game is closed.** When Tapp starts a card while the game is
  closed, or the player allows Live Activities from the card, iOS launches the game in the background for a few
  seconds. C# does not run in that launch, so the iOS SDK 2.5.1 reports the token from it itself, for a game that has
  called `Tapp.Configure` before, and Tapp can update and end the card straight away. Nothing to change in your code. iOS hands the token over only once the
  player has allowed Live Activities, and with no user set (`Tapp.SetUserId`) nothing is sent.
- Android has no Live Activities, so nothing changes there.

## [2.3.0] — 2026-11-12

Resolves iOS `tappgo/tapp-ios` **2.5.0** and Android `com.tappgo` **2.3.0**, as pinned by Tapp Core. No change to this
package's API, and neither native release changes a Live Activity: it is released to keep the three at one version.

### Changed

- **The mirror's `main` follows each release.** `main` on `tappgo/tapp-liveactivities-unity` takes changes only
  through a pull request, so each release now also opens one: `release/vX.Y.Z-main`, one commit on `main` carrying the tag's
  tree exactly, titled `com.tapp.go.liveactivities X.Y.Z`, for a person to approve and squash-merge. The tag stays what
  an install names (`#vX.Y.Z`); nothing changes in the package.

## [2.2.0] — 2026-10-19

Resolves iOS `tappgo/tapp-ios` **2.3.0** and Android `com.tappgo` **2.2.0**, as pinned by Tapp Core, both released on
2026-10-19. No change to this package's API: it is released to keep the three at one version. Nothing a card shows
changes with it: the iOS SDK 2.3.0 reads a **pool** (an image or text node published with several candidates, one
drawn per resolution of the card's content), but the Live Activity editor
publishes no pools today, and Live Activity content is not published per language, so `Tapp.SetLanguage` (new in
Tapp Core 2.2.0) does not affect a card.

## [2.1.2] — 2026-10-15

Resolves iOS `tappgo/tapp-ios` **2.2.3** and Android `com.tappgo` **2.1.1**, as pinned by Tapp Core.

- **Calls for the same card take effect in the order you make them.** `Start`, `Update` and `End` for the same
  card run in call order, so an `End` issued right after its `Start` ends the card. Nothing to change in your code:
  chaining the end off the start's callback still works and is no longer needed. From the iOS SDK 2.2.3.

## [2.1.1] — 2026-10-11

Resolves iOS `tappgo/tapp-ios` **2.2.2** and Android `com.tappgo` **2.1.1**, as pinned by Tapp Core. No change to
Live Activities: neither native release touched them, and this package is released to keep the three at one
version.

## [2.1.0] — 2026-10-05

Resolves iOS `tappgo/tapp-ios` **2.2.1** and Android `com.tappgo` **2.1.0**, as pinned by Tapp Core.

- **First release as a package of its own.** Live Activities were part of the single `com.tapp.go` package
  through 2.0; they are now installed separately, beside Tapp Core at the same version. A project that does not
  install this package does not link the Live Activities module at all.
- **Installed by Git URL** from the generated public repo [`tappgo/tapp-liveactivities-unity`](https://github.com/tappgo/tapp-liveactivities-unity),
  beside Tapp Core from `tappgo/tapp-unity` at the same tag. Signed with Unity's package signature,
  attributed to the Tapp organization.
- **`TappLiveActivities`** — `Start`, `Update`, `End`, `Active` — replaces `Tapp.StartLiveActivity`,
  `UpdateLiveActivity`, `EndLiveActivity` and `ActiveLiveActivities`. Same arguments, same results, same wire
  payloads.
- Settings of its own (`TappLiveActivitiesSettings.asset`: the Live Activity app id and *Push enabled*),
  created from Project Settings → Tapp and **filled from a pre-split `TappGoSettings.asset`**.
- Installing the package is what makes the iOS build link `TappLiveActivities`, declare
  `NSSupportsLiveActivities`, add the push entitlement and put the Live Activity into the widget extension.
  On Android every call answers `liveActivitiesUnavailable`, and nothing is added to the Gradle project.
