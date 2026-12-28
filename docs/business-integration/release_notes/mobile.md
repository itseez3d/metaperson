---
sidebar_label: 'Mobile'
sidebar_position: 2
description: "Release notes and links for the mobile version of MetaPerson Creator — the lightweight selfie-to-3D-avatar builder optimized for integration on phones."
---
# Mobile Version

### v9.2 (2026-12-22)

https://v92.mobile.metaperson.avatarsdk.com/generator (current version at https://mobile.metaperson.avatarsdk.com/generator)

**Release notes**:

* JS API changes:
    * Added `vrm` to the supported formats of the `set_export_parameters` and `export_avatar` messages.
* The bottom menu of the editor fits an iframe 320 px wide.
* The Necklaces tab explains when the selected outfit doesn't allow a necklace.
* The chip of the open outfit category stays in view, also after the screen is turned.
* The −/+ buttons beside the sliders work from the keyboard, have screen-reader names ("Decrease Height", "Increase Height"), move by the slider's step and are off at the end of the range.
* Tattoo places have screen-reader names ("Left arm" … "Right leg") and say which one is selected.
* Faster first load of the page.
* Fixed: an asset selected while the previous one was loading didn't follow the playing animation.
* Fixed: Hair and Glasses tiles didn't react to taps while an asset was loading.
* Fixed: the arrow keys sent a slider to its maximum.

### v9.1 (2026-12-17)

https://v91.mobile.metaperson.avatarsdk.com/generator

**Release notes**:

* JS API changes:
    * The JS API works again when the page is opened in a native app's WebView (Android, iOS) as a top-level page: MetaPerson Creator sends `metaperson_creator_loaded`, and messages sent before the editor is ready are queued.
    * A `generate_avatar` message sent while another avatar is being generated is ignored (previously it started a second generation).
* Ok and Thumbs Up facial animations show the hand gesture.
* Accessories are shown in their own tabs again.
* The camera moves to where the selected item is worn.
* Fixed: a hat selected while the haircut was loading.

### v9.0 (2026-12-11)

https://v9.mobile.metaperson.avatarsdk.com/generator

**Release notes**:

* JS API changes:
    * Added `removeTransparentCornea`, `animationAsBindPose` and `exportModelInfo` parameters to the `set_export_parameters` message.
    * The `export_avatar` message can carry export parameters (the same as in `set_export_parameters`); they are applied to this export only.
    * Added `photoBytes` to the `model_generated` event. `photoFileName` now has the photo's real extension (`photo.jpg`, `photo.png`).
    * Added `imageBytes` (PNG bytes) to the `model_screenshot` event.
    * `generate_avatar`: an empty `gender` or `age` is taken from `set_ui_parameters`, otherwise `female` and `adult` are used (previously the age of the previous avatar was reused). A message without `image` is ignored.
    * `authenticate`: a message without credentials now gets an `authentication_status` event with `isAuthenticated: false` and `errorMessage`. A failed authentication shows an error screen. `show_avatar` and `generate_avatar` wait until authentication is done.
    * Removed the `isAnimateButtonVisible` parameter of `set_ui_parameters`: animation generation from text is not available in the integration.
    * After the Home button, `action_availability_changed` reports `avatar_export` and `avatar_screenshot` as unavailable; `make_screenshot` is ignored while no avatar is shown.
    * `show_avatar` shows a loading screen, and `avatar_generation` stays unavailable while the avatar is loading.
    * `skipViewerControls` is applied also when `set_ui_parameters` is sent after the editor was opened.
    * Avatars created in the integration are no longer added to the library of a user signed in to MetaPerson Creator in the same browser.
* New face sliders: head shape, nose and lips, eyes.
* The default idle animation is `Male_Animation_Idle` / `Female_Animation_Idle`, as in the Desktop version.
* Tapping the playing animation again stops it.
* Faster loading of asset previews.
* Fixed: the avatar's own photo-generated haircut wasn't exported.
* Fixed: earrings weren't offered for an opened avatar.
* The standalone app at mobile.metaperson.avatarsdk.com was redesigned (home page, library, samples). In an iframe the editor keeps the step-by-step flow.

### v8.1 (2026-11-16)

https://v81.mobile.metaperson.avatarsdk.com/generator

**Release notes**:

* JS API changes:
    * Added `isMyAvatarsVisible` parameter to the `set_ui_parameters` message: shows the "My avatars" entry with the avatars created by your account. Default value: `false`.
* Fixed: a new avatar started with the idle animation of the previous one.
* Fixed: a restored avatar wasn't dressed in its own outfit.

### v8.0 (2026-10-30)

https://v8.mobile.metaperson.avatarsdk.com/generator

**Release notes**:

* JS API changes:
    * The `model_exported` event is sent in the integration even if `set_export_parameters` wasn't sent (previously the page opened a download link).
    * Boolean export parameters (`headOnly`, `useZip`) also accept the strings `"true"` / `"false"`.
    * An empty or unknown `gender` / `age` in `set_ui_parameters` means "ask the user" (previously the female body was preset).
    * Added `color` to the `skipViewerControls` values: hides the skin and hair color menus.
    * `action_availability_changed`: `isAvailable` is `1` or `0` (previously `true` / `false`), as in the Desktop version. The event is sent after `authentication_status` and only when availability changes. `avatar_export` is unavailable while an export is running.
    * Added `avatarCode` to the `model_screenshot` event.
    * With high-heeled shoes, a female `animationName` is exported in its high-heels variant.
* Added 52 body animations and poses (names below).
* Added 12 facial animations from the Desktop version, with eye movement; facial animations play in a loop.
* Animation names are shown on the tiles.
* Missing assets no longer stop the editor: the previous asset stays.
* Added new animations:
    * Male poses: Male_Pose_01 to Male_Pose_08, Male_Pose_A, Male_Pose_Idle
    * Male animations: Male_Animation_Idle, Male_Animation_Walk, Male_Breakdance, Male_HappyIdle, Male_Run2Flip, Male_Funny_Shy, Male_WaveDance, Male_Funny_Excited
    * Female poses: Female_Pose_01 to Female_Pose_05, Female_Pose_A, Female_Pose_Idle
    * Female animations: Female_Animation_Idle, Female_Animation_WalkRelaxed, Female_CatwalkIdle, Female_Dancing, Female_Happy, Female_Shy, Female_Funny_Excited
    * Male and female: `<Gender>_Funny_FullBody_` Silly_Dancing, Shuffling, Reacting, Excited, Running, Waving, Looking, Dodging_Back, Dizzy_Idle, Zombie_Scream
    * Facial animations: facial_Confused, facial_Disappointed, facial_Excited, facial_Glad, facial_Kissing, facial_Ok, facial_Shy, facial_Surprised, facial_Suspicious, facial_ThumbsUp, facial_Wicked, facial_xD (ArKitDemo_001 to ArKitDemo_005 are now facial_ArKitDemo_001 to facial_ArKitDemo_005)
* Added new outfits:
    * Female: Armaghan_red, Hakari_red, longsleeve_Armaghan_red, t-shirt_Hakari_red, shorts_Getar_red, shoes_Gugarik_long_red, socks_Bazum
    * Male: t-shirt_Hakari_Argentina, t-shirt_Hakari_Bar, t-shirt_Hakari_Brasil, t-shirt_Hakari_Croatia, t-shirt_Hakari_Juv, t-shirt_Hakari_MP, t-shirt_Hakari_PSG, t-shirt_Hakari_Spain

### v7 (2026-09-07)

https://v7.mobile.metaperson.avatarsdk.com/generator

**Release notes**:

* JS API changes:
    * Added `tattoo` to the `skipViewerControls` values.
* Tattoos: 43 designs, placed on the neck, arms and legs, with an intensity slider; tattoos are baked into the exported avatar.
* Cartoonish style: Cartoonish Shape, Cartoonish Eyes, Cartoonish Texture and Smoothed Texture sliders.
* Eyes customization: pupil and iris size, iris and sclera color.
* Beards, with recoloring.
* Outfits made of several meshes.
* Sharper rendering and faster hair rendering.
* Help when no face is found in the photo.
* Fixed: a failed asset download froze the asset list.
* Fixed: the outfit logo was lost in the export.
* Added new haircuts: Haircut4_3, Haircut8_2, Haircut8_3, Haircut9_2, Haircut9_3, afro, afro_short, balding, balding2, bob, burr_cut, classic_side_part, classic_tapper, corkscrew_curls, cowlick, cowlick2, crew_cut, crew_cut2, crew_cut3, cuckoo_nest, curtained_hair, flattop, high_volume_brushed_up, long_afro, long_bob, long_crimped, long_dreads, long_hair, long_hair2, man_bun, man_bun2, mid_length_curved, mid_length_ruffled, mid_length_straight2, ponytail, rasta, roman, short_bob_asymmetrical_bangs, short_curls, short_curls2, short_parted, short_slick, shoulder_length, side_french_braid, straight_bob_bangs, top_knot, very_long, wavy_shag
* Added beards: Beard1 to Beard5
* Added new outfits:
    * Male: Kashatagh, shoes_Kashatagh, shoes_Oskepat_long, shoes_Oskepat_middle, shoes_Oskepat_short, Armaghan_red, Hakari_red, Gegharkunik, Zangezur, longsleeve_Armaghan_red, t-shirt_Hakari_red, jersey_Gegharkunik, jersey_Zangezur, shorts_Getar_red, pants_Zangezur, shorts_Gegharkunik, shoes_Gugarik, shoes_Gugarik_short, shoes_Gugarik_middle, shoes_Gugarik_long, shoes_Gugarik_long_red, shoes_Zangezur, socks_Bazum
    * Female: Koshadagh, shoes_Koshadagh
* Added new hat: baseball_cap_Zangezur (male)
* Added new gloves: gloves_Tezh_blue, gloves_Tezh_red (male)
* Added tattoos: tattoo_01 to tattoo_43

### v6.5 (2026-01-28)

https://v6.mobile.metaperson.avatarsdk.com/generator

**Release notes**:

* JS API changes:
    * Added `headOnly`, `removeNeckLayers` and `animationName` parameters to the `set_export_parameters` message.
    * Added `avatarState` to the `model_exported` event; `show_avatar` accepts `avatarState` to restore the avatar's customization.
    * Added `imageBytes` to the `model_screenshot` event.
* MetaPerson 2.1 avatars.
* New asset categories: earrings, masks, necklaces, hand accessories (bracelets, gloves, watches).
* Incompatible assets are disabled automatically (e.g. some necklaces with some outfits).
* An avatar wearing a hat is exported bald under the hat.
* Only assets available in the avatar's export are offered.
* Reset also resets face proportions.
* Tone mapping and contact shadows in the viewer, new color pickers.
* Added new haircuts: Haircut4_2, Haircut_Afro_Fade
* Added new outfits:
    * Female: shoes_Murghuz
    * Male: pants_Dzoraget_2, shoes_Gndasar
* Added new hat: hijab_Gosh (female)
* Added earrings: earrings_01 to earrings_04 (female)
* Added masks: mask_Kezelboghaz (female), mask_Spitakasar (male)
* Added necklaces: chain_lite, chain_tight, pendant_01 to pendant_05 (female)
* Added hand accessories:
    * Female: bracelet_03, bracelet_04, gloves_Kaputjugh, watches_01
    * Male: bracelet_01, bracelet_02, gloves_Azhdahak, watches_01

### v5.5 (2025-06-17)

https://v5.mobile.metaperson.avatarsdk.com/generator

**Release notes**:

* JS API changes:
    * The `authenticate` message accepts `accessToken` instead of `clientId` and `clientSecret`.
    * Added `isHomeButtonVisible` parameter to the `set_ui_parameters` message.
    * Added `exportTemplateJson` parameter to the `set_export_parameters` message.
    * Added `mode` parameter (`head`, `body`) to the `make_screenshot` message; default size is 1024×1024.
* Facial animations, played together with body animations.
* Mirrored versions of haircuts.
* Fixed: age and gender presets in the integration.
* Added new haircuts: Haircut21, Haircut22, Haircut23, Haircut24
* Added new outfits: sherwani_Dzoraget, pants_Dzoraget (male)
* Added new hat: baseball_cap_Vachagan
* Added facial animations: ArKitDemo_001 to ArKitDemo_005


### v5 (2024-12-21)

https://v5.mobile.metaperson.avatarsdk.com/generator

**Release notes**:

* Added authentication_status event
* Fixed issue with QR for input selfie on Desktop
* Added new outfits:
    * Urasar
    * leggings_Khustup
    * saree_Aramazd
    * skirt_Lessing
    * top_Khustup
    * top_Lessing
    * Parz
    * dhoti_Tandzut
    * kurta_Tandzut
    * sandals_Parz
    * shoes_Tandzut
    * Ghutra
    * Kandura_Artanish
    * Kandura_Lalvar


### v4.5 (2024-08-21)

https://v4-5.mobile.metaperson.avatarsdk.com/generator

**Release notes**:

* Allowed to add logo for some outfits
* T-shirt texture generation from two photos

### v4 (2024-06-25)

https://v4.mobile.metaperson.avatarsdk.com

**Release notes**:

* Added new haircuts: 
    * Haircut19
    * Haircut20
* Added new outfits:
    * jacket_Ergates
    * pants_Ergates
* JS API changes:
    * Added `skipViewerControls` parameter to the [`set_ui_parameters`](/js_api#ui-parameters) message.
    * Added parameter to initialize [age for the avatars](/js_api#generate-avatar)
* Added height slider for body section
* Added new poses for male and female avatars