# TODOs

## Code
- [x] Consistent constructor style (`this.field = field` and constructor vs initializer).
- [x] Split into multiple packages.
- [x] Replace concrete implementations with interfaces when possible.
- [x] Implement proper constructors for android things.
- [x] Fix the makefile.
- [x] Build with Gradle.
- [ ] Reproducible builds.

## Service
- [x] More thorough IO error handling.
- [x] Auto reconnect.
- [ ] Autojoin.
- [x] Auto-identify.
- [ ] Measure ping.
- [x] CTCP auto replies.
- [x] Connection layers.
  - [x] SSL.
  - [ ] Proxies.
- [x] Use objects (not String) for lines of text in the scrollback.

## Protocol
- [x] CAP
  - [x] SASL
    - [x] PLAIN
    - [ ] EXTERNAL
    - [ ] BLOWFISH
    - [ ] ecdsa
  - [ ] account-notify
  - [ ] extended-join
  - [x] multi-prefix
- [x] Tags
  - [x] server-time
  - [ ] Some kind of znc integration for on-demand scrollback fetching.
- [x] Correct casemapping in string comparison everywhere.

## UI
- [X] Lock the nicklist drawer if the nicklist is null.
- [ ] Use themes.
  - [ ] User-editable themes?
- [ ] Optimize the server list interface and unload the rename/delete dialog.
- [ ] Use something more advanced than TextView in the scrollback.
  - [X] Implement mIRC colors.
  - [ ] Implement copy/paste.
  - [ ] Clickable links, nicks, and other on-screen metadata.
    - [x] Links.
- [ ] Use the header preference if a new enough SDK is available.
- [ ] Nicklist actions.
- [ ] Hide/compress join/quit messages.
- [ ] Use an actionbar to connect to servers, join channels, etc.
- [ ] Add a channel list fragment on doubletap.
- [ ] Add a channel list drawer on the left.
- [ ] Adjust the shape of the interface on different device classes.
- [ ] String XML files.
- [ ] Remove multiple savings of tabFragment

## Scripts
- [x] Pick a scripting language implementation.
  - [ ] Implement server and text input hooks and bindings.
  - [ ] Various interface hooks and bindings?