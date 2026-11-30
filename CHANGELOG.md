# Changelog

All notable changes to `greentechhub-ui`. Versions follow [semver](docs/versioning.md) (pre-1.0: a breaking
change bumps the minor version). From v0.9.0 on, entries are written by
[release-please](https://github.com/googleapis/release-please) from conventional commits; the same notes are
published as [GitHub Releases](https://github.com/GreenMachine582/greentechhub-ui/releases).

## [0.21.0](https://github.com/GreenMachine582/greentechhub-ui/compare/v0.20.0...v0.21.0) (2026-11-30)


### Features

* **audit:** activity_page.html timeline ([#146](https://github.com/GreenMachine582/greentechhub-ui/issues/146)) ([c1f7307](https://github.com/GreenMachine582/greentechhub-ui/commit/c1f7307eac24bcff6e2a67d711e8705d86c74502))
* **forms:** gth_folder_picker ([#148](https://github.com/GreenMachine582/greentechhub-ui/issues/148)) ([256afde](https://github.com/GreenMachine582/greentechhub-ui/commit/256afdef5a3470aab90a3c0d6a8214b7a0da966e))
* **jobs:** gth_job_status ([#147](https://github.com/GreenMachine582/greentechhub-ui/issues/147)) ([f64b018](https://github.com/GreenMachine582/greentechhub-ui/commit/f64b0182d617f5ca17e5991b03b0494f9c2b8aef))


### Build

* **deps:** greentechhub-core v0.17.0, greentechhub-fastapi v0.19.0 ([19d20a3](https://github.com/GreenMachine582/greentechhub-ui/commit/19d20a3e0810cd6a4256cea13fbe3f47c232c895))
* **deps:** greentechhub-core v0.18.0, greentechhub-fastapi v0.19.1 ([ab35a9f](https://github.com/GreenMachine582/greentechhub-ui/commit/ab35a9fdc197ee965873484f8ed0cb49a09bf79a))

## [0.20.0](https://github.com/GreenMachine582/greentechhub-ui/compare/v0.19.0...v0.20.0) (2026-10-23)


### ⚠ BREAKING CHANGES

* **shell:** shell_globals(htmx=1) and install(..., htmx=1) are removed; htmx 2 (vendored 2.0.11) is the only version. A service still passing htmx=1 gets a ValueError: drop the argument, after checking its own templates against docs/htmx2.md › Upgrading a service, or stay on greentechhub-ui v0.19.

### Features

* **components:** gth_timeline ([#124](https://github.com/GreenMachine582/greentechhub-ui/issues/124)) ([4e73ee2](https://github.com/GreenMachine582/greentechhub-ui/commit/4e73ee2a30bcbb84aa60eb20eb3aed7574cf05d8))
* **copy:** add gth_copy_button and copy the new API token ([#136](https://github.com/GreenMachine582/greentechhub-ui/issues/136)) ([1a8067a](https://github.com/GreenMachine582/greentechhub-ui/commit/1a8067a1d1561f0ff50de1e83f8c8a3797bb6600))
* **formatting:** pluralise ([#119](https://github.com/GreenMachine582/greentechhub-ui/issues/119)) ([a321cc1](https://github.com/GreenMachine582/greentechhub-ui/commit/a321cc1a7f23916834b41ec302ed6457780cea5f))
* **forms:** add gth_field_group and group settings with it ([#137](https://github.com/GreenMachine582/greentechhub-ui/issues/137)) ([7d4b8ef](https://github.com/GreenMachine582/greentechhub-ui/commit/7d4b8ef435fd74c0fa5071512feeb15172f6a49b))
* **playground:** Admin nav group ([#123](https://github.com/GreenMachine582/greentechhub-ui/issues/123)) ([feb2536](https://github.com/GreenMachine582/greentechhub-ui/commit/feb253692c1410f8e5f9a011332000163b28152b))
* **playground:** an Authentik persona with a managed profile ([#127](https://github.com/GreenMachine582/greentechhub-ui/issues/127)) ([244554d](https://github.com/GreenMachine582/greentechhub-ui/commit/244554d69b3c16ad362a4026a294def309905538))
* **settings:** copy button on copyable str settings ([#140](https://github.com/GreenMachine582/greentechhub-ui/issues/140)) ([87232de](https://github.com/GreenMachine582/greentechhub-ui/commit/87232decd4213ba65280d7c880a5c263996b350e))
* **settings:** read-only and typed str fields ([#125](https://github.com/GreenMachine582/greentechhub-ui/issues/125)) ([ab6da8f](https://github.com/GreenMachine582/greentechhub-ui/commit/ab6da8f0ebd34189a2d57703f769ddcb2b9b7a93))
* **settings:** render settings sections as cards ([#135](https://github.com/GreenMachine582/greentechhub-ui/issues/135)) ([5554da9](https://github.com/GreenMachine582/greentechhub-ui/commit/5554da92be836ecbcfe01cc7b3bd4dd868b82dd8))
* **settings:** section nav on the settings page ([#139](https://github.com/GreenMachine582/greentechhub-ui/issues/139)) ([f6b96aa](https://github.com/GreenMachine582/greentechhub-ui/commit/f6b96aa106c9e905bf769eb6cbebdd8b0ef3fd3a))
* **settings:** two-column setting rows ([#138](https://github.com/GreenMachine582/greentechhub-ui/issues/138)) ([0f77bf9](https://github.com/GreenMachine582/greentechhub-ui/commit/0f77bf9827411029713b9efdfb65b195e643fbb3))
* **shell:** drop the htmx=1 opt-out ([#122](https://github.com/GreenMachine582/greentechhub-ui/issues/122)) ([ce28153](https://github.com/GreenMachine582/greentechhub-ui/commit/ce28153acc84ce59689ae81c92d46e0107d89ffd))


### Bug Fixes

* **audit:** load older entries into the table instead of navigating ([#133](https://github.com/GreenMachine582/greentechhub-ui/issues/133)) ([17bce09](https://github.com/GreenMachine582/greentechhub-ui/commit/17bce09fc512f152bff895467031b460f62d2d2e))
* **pagination:** swap the wrapper, not the button ([#130](https://github.com/GreenMachine582/greentechhub-ui/issues/130)) ([fbc6e4c](https://github.com/GreenMachine582/greentechhub-ui/commit/fbc6e4cab7e6adc92debf00ea9d3c525986ec31c))
* **settings:** render confirm modals outside the table cells ([#132](https://github.com/GreenMachine582/greentechhub-ui/issues/132)) ([989db53](https://github.com/GreenMachine582/greentechhub-ui/commit/989db5397a300237550c9c02030b406d935f5afa))


### Build

* **deps:** dev pins core v0.15.0, fastapi v0.17.0 ([#120](https://github.com/GreenMachine582/greentechhub-ui/issues/120)) ([2ad7b3a](https://github.com/GreenMachine582/greentechhub-ui/commit/2ad7b3a766a4b02daee3db7c8f3c6876f1d12128))
* **deps:** dev pins core v0.16.0, fastapi v0.18.0 ([#126](https://github.com/GreenMachine582/greentechhub-ui/issues/126)) ([ebeae17](https://github.com/GreenMachine582/greentechhub-ui/commit/ebeae17404cd10d8cc11f4e08d614a33017e1094))

## [0.19.0](https://github.com/GreenMachine582/greentechhub-ui/compare/v0.18.0...v0.19.0) (2026-10-15)


### ⚠ BREAKING CHANGES

* **shell:** pages using gth-ui's shell run on htmx 2. gth-ui's own components need nothing, but a service's own templates and scripts might: hx-delete inside a form sends its values as query parameters, not a body; cross-origin htmx requests are refused (selfRequestsOnly); hx-on="event: ..." is gone (use hx-on:event); extensions are separate packages; scrollBehavior defaults to instant. Pin shell_globals(htmx=1) / install(..., htmx=1) for this release while fixing them; the next release drops it.
* **shell:** a service that relied on the CDN defaults must serve the vendored assets: mount greentechhub_ui.static_dirs() (greentechhub-fastapi's mount_static_dirs) and set the shell globals with install(env, service_name=..., nav_items=...) or shell_globals(). Services already on install()/shell_globals() need no change.

### Features

* **shell:** drop the CDN-URL defaults ([#115](https://github.com/GreenMachine582/greentechhub-ui/issues/115)) ([cf97ebb](https://github.com/GreenMachine582/greentechhub-ui/commit/cf97ebb6bfd263fb2bbd9ecf483e730e75970556))
* **shell:** htmx 2 by default ([#116](https://github.com/GreenMachine582/greentechhub-ui/issues/116)) ([c6477cc](https://github.com/GreenMachine582/greentechhub-ui/commit/c6477cc193079fdb8027a4f11fd997896315c155))

## [0.18.0](https://github.com/GreenMachine582/greentechhub-ui/compare/v0.17.0...v0.18.0) (2026-10-15)


### Features

* **settings:** API tokens section ([#112](https://github.com/GreenMachine582/greentechhub-ui/issues/112)) ([07a877e](https://github.com/GreenMachine582/greentechhub-ui/commit/07a877e3d813ffb429f58c349a7912ff4ad1450c))

## [0.17.0](https://github.com/GreenMachine582/greentechhub-ui/compare/v0.16.0...v0.17.0) (2026-10-10)


### Features

* **components:** gth_embed_card ([#99](https://github.com/GreenMachine582/greentechhub-ui/issues/99)) ([666d691](https://github.com/GreenMachine582/greentechhub-ui/commit/666d691df85e8120283276201b15c8d842b3ca32))
* **components:** gth_loading_bar for slow htmx requests ([#100](https://github.com/GreenMachine582/greentechhub-ui/issues/100)) ([099dc34](https://github.com/GreenMachine582/greentechhub-ui/commit/099dc34ff76402d6a3a2884c9894025e9869d9fb))
* **components:** server-rendered SVG charts ([#98](https://github.com/GreenMachine582/greentechhub-ui/issues/98)) ([53b9e4a](https://github.com/GreenMachine582/greentechhub-ui/commit/53b9e4aada0742cb2fbdc7c8370b952ce3df50ba))
* **shell:** CSP-ready app.html ([#102](https://github.com/GreenMachine582/greentechhub-ui/issues/102)) ([3f89f5f](https://github.com/GreenMachine582/greentechhub-ui/commit/3f89f5f63e180514581de74cd8b16d5ab212bdb2))
* **shell:** CSRF header for htmx ([#106](https://github.com/GreenMachine582/greentechhub-ui/issues/106)) ([12a9121](https://github.com/GreenMachine582/greentechhub-ui/commit/12a912161ee3d964096f52b6bc1e67c315999973))
* **shell:** htmx 2 behind shell_globals(htmx=2) ([#103](https://github.com/GreenMachine582/greentechhub-ui/issues/103)) ([5593c35](https://github.com/GreenMachine582/greentechhub-ui/commit/5593c35a2f2942e5dd7d98f15286ef686bfcf0ea))
* **templates:** 403, 404 and 500 error pages ([#101](https://github.com/GreenMachine582/greentechhub-ui/issues/101)) ([9a23e75](https://github.com/GreenMachine582/greentechhub-ui/commit/9a23e7577387112e80f8b5f856515db3f3c469e7))
* **templates:** audit log page ([#105](https://github.com/GreenMachine582/greentechhub-ui/issues/105)) ([22fae2d](https://github.com/GreenMachine582/greentechhub-ui/commit/22fae2df80666a92cdd34a7d33332b5dfc7a24de))


### Bug Fixes

* **playground:** link the filter bar and result panel demos ([#97](https://github.com/GreenMachine582/greentechhub-ui/issues/97)) ([cb8c9cc](https://github.com/GreenMachine582/greentechhub-ui/commit/cb8c9cc1c9f1d0977052f988d500a018d1970758))


### Build

* **deps:** core v0.14.0 and fastapi v0.15.1 ([#104](https://github.com/GreenMachine582/greentechhub-ui/issues/104)) ([a724285](https://github.com/GreenMachine582/greentechhub-ui/commit/a724285155fcd9dd93a514318edae49e1b58c327))
* **deps:** fastapi v0.16.0 ([#108](https://github.com/GreenMachine582/greentechhub-ui/issues/108)) ([e206794](https://github.com/GreenMachine582/greentechhub-ui/commit/e206794bab29e3b835d65ed18188079e9c3c95cf))

## [0.16.0](https://github.com/GreenMachine582/greentechhub-ui/compare/v0.15.0...v0.16.0) (2026-10-07)


### Features

* **components:** gth_result_panel and gth_live_region ([#89](https://github.com/GreenMachine582/greentechhub-ui/issues/89)) ([3efd6cd](https://github.com/GreenMachine582/greentechhub-ui/commit/3efd6cd9ca8c79113c33892c243f0e3198e7548d))
* **components:** gth_stat_grid ([#93](https://github.com/GreenMachine582/greentechhub-ui/issues/93)) ([0a2a51c](https://github.com/GreenMachine582/greentechhub-ui/commit/0a2a51c4a6e81c37e9a911ac8da88ccb9c1bc497))
* **formatting:** tone and fy filters, gth_amount ([#92](https://github.com/GreenMachine582/greentechhub-ui/issues/92)) ([357ca62](https://github.com/GreenMachine582/greentechhub-ui/commit/357ca624f09f91f563852afbd04ef34790d6325a))
* **forms:** gth_form_actions and gth_modal_form ([#91](https://github.com/GreenMachine582/greentechhub-ui/issues/91)) ([de5692a](https://github.com/GreenMachine582/greentechhub-ui/commit/de5692a85965245520ffce098396ee7c1d3bb7ec))
* **notifications:** badge and panel URLs on the bell ([#87](https://github.com/GreenMachine582/greentechhub-ui/issues/87)) ([8f72cb7](https://github.com/GreenMachine582/greentechhub-ui/commit/8f72cb7eb5c71e0e09706209afeb9952eefd2ad1))
* **table:** gth_filter_bar and gth_download_button ([#90](https://github.com/GreenMachine582/greentechhub-ui/issues/90)) ([5b46846](https://github.com/GreenMachine582/greentechhub-ui/commit/5b46846f5d04cec40a3f265b246e165096ef6850))
* **templates:** an email field and check-your-email on the sign-up page ([#81](https://github.com/GreenMachine582/greentechhub-ui/issues/81)) ([c75ab74](https://github.com/GreenMachine582/greentechhub-ui/commit/c75ab74e9ab8509fd2f9ba069f328507c2104b9e))


### Bug Fixes

* **forms:** id= on gth_segmented and gth_switch ([#88](https://github.com/GreenMachine582/greentechhub-ui/issues/88)) ([fef897a](https://github.com/GreenMachine582/greentechhub-ui/commit/fef897ac57bbaf60f3c3166264f140bee653f559))


### Build

* **deps:** core v0.13.0 and fastapi v0.15.0; the playground shows v0.16's macros ([#94](https://github.com/GreenMachine582/greentechhub-ui/issues/94)) ([08421a9](https://github.com/GreenMachine582/greentechhub-ui/commit/08421a9802130bb2971346e175da665fec31567c))
* **deps:** fastapi v0.13.0 for the playground ([#82](https://github.com/GreenMachine582/greentechhub-ui/issues/82)) ([d8177aa](https://github.com/GreenMachine582/greentechhub-ui/commit/d8177aa26daf26c777aab81e313edf9052cdd742))

## [0.15.0](https://github.com/GreenMachine582/greentechhub-ui/compare/v0.14.0...v0.15.0) (2026-10-05)


### Features

* **forms:** a CSRF hidden field on the auth forms ([#78](https://github.com/GreenMachine582/greentechhub-ui/issues/78)) ([9b6a191](https://github.com/GreenMachine582/greentechhub-ui/commit/9b6a191f32e2cd3852bcca334a46d7f4701570b6))
* **forms:** id prefix for gth_select and gth_form_field ([#71](https://github.com/GreenMachine582/greentechhub-ui/issues/71)) ([d0ebdb4](https://github.com/GreenMachine582/greentechhub-ui/commit/d0ebdb4814f81f73bf14b21209687749072d38d3))
* **navbar:** display name and initials in the user menu ([#77](https://github.com/GreenMachine582/greentechhub-ui/issues/77)) ([6957c27](https://github.com/GreenMachine582/greentechhub-ui/commit/6957c27bc55f91c26437ea599e64756113cd5b11))
* **notifications:** a notification centre ([#75](https://github.com/GreenMachine582/greentechhub-ui/issues/75)) ([3d1bdf1](https://github.com/GreenMachine582/greentechhub-ui/commit/3d1bdf19837d0795f43460f67d95b38121342434))
* **templates:** a sign-up page and a "Create account" link ([#73](https://github.com/GreenMachine582/greentechhub-ui/issues/73)) ([57ce241](https://github.com/GreenMachine582/greentechhub-ui/commit/57ce24130c06965668f4d60ec0ccf3a14ab12c53))
* **templates:** password reset and email verification pages ([#76](https://github.com/GreenMachine582/greentechhub-ui/issues/76)) ([ede8406](https://github.com/GreenMachine582/greentechhub-ui/commit/ede8406d3dc889698c201dbe70ce5fbfb2c2a8be))


### Bug Fixes

* **action-menu:** danger actions shown as icon buttons are red ([#70](https://github.com/GreenMachine582/greentechhub-ui/issues/70)) ([82f9a07](https://github.com/GreenMachine582/greentechhub-ui/commit/82f9a07dac8575c5c72a6a842d62dec2a7177e82))


### Build

* **deps:** core v0.11.0 and fastapi v0.12.0 ([#74](https://github.com/GreenMachine582/greentechhub-ui/issues/74)) ([bdb81b0](https://github.com/GreenMachine582/greentechhub-ui/commit/bdb81b02ab2d0e0eab7dd2524bd7c602d238731e))
* **deps:** core v0.9.0 and fastapi v0.11.0; playground site banner from core ([#68](https://github.com/GreenMachine582/greentechhub-ui/issues/68)) ([e9b1d85](https://github.com/GreenMachine582/greentechhub-ui/commit/e9b1d8596212dbd414f6ecf88b7aaf563c72b0db))

## [0.14.0](https://github.com/GreenMachine582/greentechhub-ui/compare/v0.13.0...v0.14.0) (2026-10-03)


### Features

* **busy-button:** submit buttons ([#62](https://github.com/GreenMachine582/greentechhub-ui/issues/62)) ([8a8e662](https://github.com/GreenMachine582/greentechhub-ui/commit/8a8e662d5cef96e989f7d54426a57c0dd0c9c513))
* **select:** hide_label for filter bars ([#64](https://github.com/GreenMachine582/greentechhub-ui/issues/64)) ([0270cf8](https://github.com/GreenMachine582/greentechhub-ui/commit/0270cf8eba3721995173cff0d5f55f13d165137c))
* **table:** a row actions column ([#61](https://github.com/GreenMachine582/greentechhub-ui/issues/61)) ([02f00cf](https://github.com/GreenMachine582/greentechhub-ui/commit/02f00cf9c3b74c38e4b3b13608af80c52eb1573c))
* **templates:** a branded sign-in page on a new auth layout ([#65](https://github.com/GreenMachine582/greentechhub-ui/issues/65)) ([ac3db7c](https://github.com/GreenMachine582/greentechhub-ui/commit/ac3db7c00e9751a6ebc84804bb2f3e6359f90346))
* **toast:** an inline gth_alert ([#63](https://github.com/GreenMachine582/greentechhub-ui/issues/63)) ([4de235e](https://github.com/GreenMachine582/greentechhub-ui/commit/4de235e4cfde6bd3f2c864cbb5a27c6499714e7e))

## [0.13.0](https://github.com/GreenMachine582/greentechhub-ui/compare/v0.12.0...v0.13.0) (2026-10-02)


### Features

* **display:** gth_description_list for record details ([#54](https://github.com/GreenMachine582/greentechhub-ui/issues/54)) ([ad68831](https://github.com/GreenMachine582/greentechhub-ui/commit/ad6883110cc6758f10c62dd455b751d1cc3ca1c1))
* **display:** gth_progress for progress bars and meters ([#55](https://github.com/GreenMachine582/greentechhub-ui/issues/55)) ([6d07bc4](https://github.com/GreenMachine582/greentechhub-ui/commit/6d07bc45ec708170b0365b620e1efac52658b884))
* **record-picker:** open full page to pick from the list screen ([#52](https://github.com/GreenMachine582/greentechhub-ui/issues/52)) ([9b32493](https://github.com/GreenMachine582/greentechhub-ui/commit/9b324934bbe25e262ddc530e599d7b91c735650c))
* **settings:** write-only secret fields ([#50](https://github.com/GreenMachine582/greentechhub-ui/issues/50)) ([65b10ac](https://github.com/GreenMachine582/greentechhub-ui/commit/65b10acb74dae6f588db3a5a9cf3203af75a3607))
* **shell:** gth_alert_banner site-wide banners ([#56](https://github.com/GreenMachine582/greentechhub-ui/issues/56)) ([b72ecc7](https://github.com/GreenMachine582/greentechhub-ui/commit/b72ecc7d48381880b007cfe0c795bff98e154b3c))
* **table:** gth_action_menu row actions menu ([#53](https://github.com/GreenMachine582/greentechhub-ui/issues/53)) ([b4aa92d](https://github.com/GreenMachine582/greentechhub-ui/commit/b4aa92d1b7feae52fd111e1d5709fb40fca03044))


### Build

* **deps:** dev pins greentechhub-core v0.8.0 and greentechhub-fastapi v0.10.0 ([#51](https://github.com/GreenMachine582/greentechhub-ui/issues/51)) ([4dcae8a](https://github.com/GreenMachine582/greentechhub-ui/commit/4dcae8a9df57412e4da09c52dfd962219523fe2e))

## [0.12.0](https://github.com/GreenMachine582/greentechhub-ui/compare/v0.11.0...v0.12.0) (2026-10-01)


### Features

* **components:** brand track style for gth_segmented ([#44](https://github.com/GreenMachine582/greentechhub-ui/issues/44)) ([90db22d](https://github.com/GreenMachine582/greentechhub-ui/commit/90db22ddb59ca3d9b7f5b47282f1267055ab23ba))
* **components:** gth_select and settings field rendering ([#31](https://github.com/GreenMachine582/greentechhub-ui/issues/31)) ([26d7bbd](https://github.com/GreenMachine582/greentechhub-ui/commit/26d7bbdddae34a9277873ec7eab9250995572f05))
* **formatting:** honour timezone, date format and page size ([#36](https://github.com/GreenMachine582/greentechhub-ui/issues/36)) ([5c9e2ea](https://github.com/GreenMachine582/greentechhub-ui/commit/5c9e2eaf5d6ed106be47697bacc647b29ec11213))
* **formatting:** number format preference ([#42](https://github.com/GreenMachine582/greentechhub-ui/issues/42)) ([d055091](https://github.com/GreenMachine582/greentechhub-ui/commit/d055091353c425978a542f3bdd8cdbf6084ca37f))
* **navigation:** permission-aware nav and navbar user menu ([#34](https://github.com/GreenMachine582/greentechhub-ui/issues/34)) ([4ff7d4c](https://github.com/GreenMachine582/greentechhub-ui/commit/4ff7d4c1faf2ae1fc10b2ec1fb09cd2d0b4d9b71))
* **navigation:** sidebar default from the user's settings ([#41](https://github.com/GreenMachine582/greentechhub-ui/issues/41)) ([f7f592a](https://github.com/GreenMachine582/greentechhub-ui/commit/f7f592a7c7e1aaa30eeff9b5d4733f91ba56f03f))
* **permissions:** ready-made role assignment templates ([#37](https://github.com/GreenMachine582/greentechhub-ui/issues/37)) ([d818fe6](https://github.com/GreenMachine582/greentechhub-ui/commit/d818fe68c0502fe3386b583cf0f60873ce02a933))
* **playground:** impersonate personas instead of a bare 403 ([#38](https://github.com/GreenMachine582/greentechhub-ui/issues/38)) ([d8973c3](https://github.com/GreenMachine582/greentechhub-ui/commit/d8973c344dc82c35daa9fc3342e740143e2b7ed3))
* **settings:** ready-made settings page templates ([#35](https://github.com/GreenMachine582/greentechhub-ui/issues/35)) ([a9542d8](https://github.com/GreenMachine582/greentechhub-ui/commit/a9542d8b7fa99fc75162e0291656925121cae43f))
* **theme:** density and motion preferences ([#40](https://github.com/GreenMachine582/greentechhub-ui/issues/40)) ([c6e014b](https://github.com/GreenMachine582/greentechhub-ui/commit/c6e014bf23f08a4f0ecb1b7c9b53cb1413a0e0f6))
* **theme:** one brand accent across Bootstrap and gth components ([#45](https://github.com/GreenMachine582/greentechhub-ui/issues/45)) ([d5677c8](https://github.com/GreenMachine582/greentechhub-ui/commit/d5677c844cb68c6207436c84bd6f705a4eea6103))
* **theme:** server-persisted theme preference ([#32](https://github.com/GreenMachine582/greentechhub-ui/issues/32)) ([6185995](https://github.com/GreenMachine582/greentechhub-ui/commit/6185995b0b99115fb033da579a1a57371fb68ead))


### Bug Fixes

* keep the sidebar's scroll position and give choice buttons a hover state ([#43](https://github.com/GreenMachine582/greentechhub-ui/issues/43)) ([0b8bf9c](https://github.com/GreenMachine582/greentechhub-ui/commit/0b8bf9c2db7ec3d5122be6ee8bdf52b948226a07))
* **theme:** apply a theme saved from the settings form ([#33](https://github.com/GreenMachine582/greentechhub-ui/issues/33)) ([85af794](https://github.com/GreenMachine582/greentechhub-ui/commit/85af79464768d228bf750d9d201f7755493cc817))
* **theme:** favicon fills the tab icon ([#22](https://github.com/GreenMachine582/greentechhub-ui/issues/22)) ([a25b4fe](https://github.com/GreenMachine582/greentechhub-ui/commit/a25b4fe4b655759fcccbe7656c6ca8e654d948ad))

## [0.11.0](https://github.com/GreenMachine582/greentechhub-ui/compare/v0.10.0...v0.11.0) (2026-09-30)


### Features

* **forms:** gth_date_range with preset chips ([#19](https://github.com/GreenMachine582/greentechhub-ui/issues/19)) ([1fbde73](https://github.com/GreenMachine582/greentechhub-ui/commit/1fbde7382e2183685d1e3c2589f536c0d2cb1629))
* **forms:** gth_file_drop with upload progress ([#20](https://github.com/GreenMachine582/greentechhub-ui/issues/20)) ([9e06c10](https://github.com/GreenMachine582/greentechhub-ui/commit/9e06c10be2f305ce4d70fe53e2882d851f901f70))
* **forms:** gth_form_field prefix/suffix, character counter, textarea ([#25](https://github.com/GreenMachine582/greentechhub-ui/issues/25)) ([5a36ed9](https://github.com/GreenMachine582/greentechhub-ui/commit/5a36ed98477c60d467c828e98c4dd1e46d8c9013))
* money, number and date template filters ([#26](https://github.com/GreenMachine582/greentechhub-ui/issues/26)) ([f2caedf](https://github.com/GreenMachine582/greentechhub-ui/commit/f2caedf1cbfbd59eaecf327b61baee01b6711c56))
* **table:** column visibility and density toggle ([#23](https://github.com/GreenMachine582/greentechhub-ui/issues/23)) ([985a8a8](https://github.com/GreenMachine582/greentechhub-ui/commit/985a8a8325c5e28cf07a523921044be1733ea95c))
* **table:** gth_data_table bulk selection ([#21](https://github.com/GreenMachine582/greentechhub-ui/issues/21)) ([32c7184](https://github.com/GreenMachine582/greentechhub-ui/commit/32c7184678c23796d345b27adb605455fdb64e2c))
* **table:** TableState.export_url and export button ([#24](https://github.com/GreenMachine582/greentechhub-ui/issues/24)) ([4af6957](https://github.com/GreenMachine582/greentechhub-ui/commit/4af69573eabbf6996d8ab6db238ab5f2460eb9a6))


### Bug Fixes

* **forms:** character counter handles any field name ([#27](https://github.com/GreenMachine582/greentechhub-ui/issues/27)) ([b285041](https://github.com/GreenMachine582/greentechhub-ui/commit/b28504185a54120bb2cd0d26c2ec2175646cf2ac))

## [0.10.0](https://github.com/GreenMachine582/greentechhub-ui/compare/v0.9.0...v0.10.0) (2026-09-25)


### Features

* **table:** gth_data_table refresh_event re-queries after saves ([#13](https://github.com/GreenMachine582/greentechhub-ui/issues/13)) ([98e6bb7](https://github.com/GreenMachine582/greentechhub-ui/commit/98e6bb7c9800280feccd1c578a9d141f65ee6941))
* **toast:** automatic toasts for failed htmx requests ([#12](https://github.com/GreenMachine582/greentechhub-ui/issues/12)) ([60e1942](https://github.com/GreenMachine582/greentechhub-ui/commit/60e1942647e0a28ad22c1ef7b692d4edca78ef49))

## [0.9.0](https://github.com/GreenMachine582/greentechhub-ui/compare/v0.8.0...v0.9.0) (2026-09-24)

### Features

* **setup:** framework-neutral wiring helpers — `install(env, …)`, `template_dirs()`, `static_dirs()` (one source
  of truth with `shell_globals`' prefixes), `render_macro()`, `htmx.is_htmx / wants_fragment / hx_target /
  trigger`, `TableState.is_own_swap()`, and an optional `templates/page.html` base. Runtime deps stay `jinja2`
  only; the Django Jinja2 backend path is tested. The FastAPI halves live in `greentechhub-fastapi` v0.8.0.

### Miscellaneous

* **playground:** adopts the shared helpers; demo data can be reset (`POST /demo/reset`); `/v07-demo/*` → `/demo/*`.

## [0.8.0](https://github.com/GreenMachine582/greentechhub-ui/compare/v0.7.0...v0.8.0) (2026-09-24)

### Features

* **navigation:** nested `nav_items` (`children`, `badge`, `badge_url` + `badge_event`, `match`), active trail,
  breadcrumbs (`nav_breadcrumbs`) and `flatten`.
* **layout:** `app.html` `layout="sidebar"` with `gth_sidebar` — groups along the active trail, filter, icon rail
  with flyouts, off-canvas drawer below 992px; nested navbar dropdowns in the default layout.
* **navigation:** live nav badges (`gth_nav_badge`), refreshed by an HX-Trigger event.
* **components:** `gth_command_palette` (Ctrl/⌘+K, native `<dialog>`, optional server search).
* **components:** `gth_tree` — APG tree view with lazy children, single / tri-state selection, detail pane.
* **toast:** richer toasts — title, icon, action link, duration/sticky, `surface`/`solid` variants, countdown bar.
* **layout:** `gth_back_to_top`.

### Bug Fixes

* **toast:** messages render as text — the old `innerHTML` let a toast built from user input inject markup;
  `info`/`neutral` kinds; a readable close button on every kind (incl. dark mode on light fills).
* **components:** self-loading elements (lazy tree groups, live badges, infinite rows, lazy tabs) pin their own
  `hx-target` — inside a `gth_form` their responses landed in the form.
* **components:** record picker keeps search + pager in view (only the table scrolls) and makes page room near
  the end of a page.

### ⚠ Visual changes

* Toasts default to the new "surface" look (`variant="solid"` for the old style); the navbar logo doubles to 48px
  (override `--gth-logo-height`).

## [0.7.0](https://github.com/GreenMachine582/greentechhub-ui/compare/v0.6.0...v0.7.0) (2026-09-24)

### Features

* **toast:** `toast(..., events=[...])` merges extra HX-Trigger events into one header.
* **shell:** `shell_globals()` — every `app.html` global in one call.
* **components:** modal host (`#gth-modal-host`), `gth_table_load_more`, `gth_busy_button`, `gth_combobox`,
  `gth_segmented`, `gth_badge`, `gth_tabs`, `gth_chips`, `gth_switch`, `gth_multiselect` (+ tags mode),
  `gth_record_picker` (expands to a modal-sized popover).
* **table:** config-driven navigation — `TableState` + `gth_data_table` (pages / load more / infinite / none),
  sortable headers, filter bar, skeletons.

### Bug Fixes

* **theme:** the navbar follows the colour mode; higher-contrast dark-mode secondary buttons; brand-coloured switch.
* **components:** escaping of `next_url`, busy-button and form attributes; combobox ids; modal-host backdrop leak;
  multiselect blur/limit/remove behaviour; infinite-scroll box overflow; record-picker click race.

### ⚠ Visual changes

* `gth_navbar` is light in light mode (was always dark) — `navbar_theme="dark"` keeps the old look.

## [0.6.0](https://github.com/GreenMachine582/greentechhub-ui/compare/v0.5.0...v0.6.0) (2026-09-13)

### Features

* **components:** `gth_page_header` (breadcrumbs folded in), `gth_modal`, `gth_confirm_delete`.
* **theme:** original logo artwork, opt-in `brand_context(show_logo=True)`, light-tuned favicon variant.

### Tests

* Django Jinja2-backend contract test; ASGI-level playground route tests.

## [0.5.0](https://github.com/GreenMachine582/greentechhub-ui/compare/v0.4.0...v0.5.0) (2026-09-11)

### Features

* Vendored Bootstrap and htmx for a local-first `app.html` (`bootstrap_css_url` / `bootstrap_js_url` /
  `htmx_js_url` globals; CDN defaults kept for one release).

## [0.4.0](https://github.com/GreenMachine582/greentechhub-ui/releases/tag/v0.4.0) (2026-09-11)

### Features

* Theme tokens, `gth_navbar` and the base `app.html` shell (v0.1).
* `gth_card`, `gth_stat_card`, `gth_table`, `gth_pagination`, `gth_empty_state`; Bootstrap Icons vendored (v0.2).
* `gth_form`, toasts (`toast()` + `gth_toast_flashes`), ARIA pass (v0.3).
* Dark mode with a persisted toggle, the `/playground` app with Playwright smoke tests, `extra_css` / `extra_js` /
  `extra_head` slots, `navigation.build_nav_items` (v0.4).
