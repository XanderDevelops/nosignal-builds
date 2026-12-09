# No Signal Studio builds

Build scripts for the No Signal Studio phone games. The games themselves live in private repos; these
workflows fetch one, build it and send it to the stores.

- iOS: Actions > iOS build > Run workflow, game = repo name. Goes to App Store Connect / TestFlight.
- Android: Actions > Android build > Run workflow, game = repo name, package = com.nosignalstudio.<game>.
  Goes to the chosen Play track (internal by default).

Small game changes don't need a build at all: they ship as live updates from the studio site.
