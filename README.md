# gamezhub
Free games to play instantly online or download the APK app. No adverts no subscription
GAME'Z HUB (gamezhub.co.uk)
​GAME'Z HUB is a single-file HTML5 web application for browsing, sharing, and launching free, ad-free browser games and downloading offline Android APK files. Built for gamezhub.co.uk (Derry/Londonderry, Northern Ireland, UK), it combines a searchable catalog of 21 main games (GH001–GH021), an animated mobile conveyor shelf (MGH001–MGH007), interactive discovery modals, daily/weekly community features, and local browser persistence.
​Key Features
​Main Game Catalog (GH001–GH021):
​21 games with category pills (All, Simulation, Flight, Sports, Creative, Children's, Platform, Role Play, Sci-Fi, Strategy), live search, sorting (Featured, Fav First, A → Z, Z → A, Shuffled), and Shuffle.
​Each card includes Play Instantly (browser links), APK (download links), Like toggle with counter, Share modal trigger, Copy button (copies APK link and opens Malwarebytes Scam Check), Fav star toggle, and an Info modal.
​Ideal for Mobile Conveyor Shelf (MGH001–MGH007):
​Isometric 3D box stickers on an animated conveyor belt with Play/Pause controls, drag/wheel scrolling when paused, favourite starring, and a spring-loaded info modal.
​Interactive Discovery Modes:
​Game Battle (⚔️ Battle): 4-round head-to-head "This or That?" bracket culminating in a champion card with confetti.
​Quick Play Wheel (🎲 Surprise): 8-wedge spinning prize wheel that picks a random game from the catalog.
​Featured Games Showcase & Marquee Ticker:
​Auto-rotating featured spotlight with progress bar, thumbnail strip, and direct Download/Play actions, paired with a scrolling arcade marquee.
​Community & Safety Banners:
​Weekly Brainteaser (BT): Rotating logic puzzles with Wed–Thu hints, Fri–Sun answers (with confetti), and social share links.
​Laugh a Day: Daily joke rotation (6:00 AM cycle) with reveal/hide answer and Share the fun modal.
​Malwarebytes Security Banner: Quick link to Scam Check for verifying links and .apk files.
​Compact View & Visual Themes:
​Compact View: Hides all banners and extra shelves (#featuredShowcaseContainer, .marquee-wrapper, #brainteaserSection, #idealMobileGamesShelf, #favouritesShelfSection, #securityBannerSection, #laughADaySection, [data-gh013-banner], [data-gh019-banner], and [data-tip-banner]), tightens the grid, and turns card Share buttons into icon-only controls.
​Visual Themes: Daylight (default), Arcade Neon (Dark), and Sunset Retro.
​JSON Backup & Local Persistence:
​Saves favourites, likes, compact mode, theme, visit count, and daily joke anchor in localStorage.
​Supports exporting and importing gamezhub-settings-backup.json from the Settings menu.
​Admin Analytics Modal:
​Password-protected local stats viewer (default passcode: 2206) showing visits, GH/MGH counts, starred favourites, and device/session info.
​Project Structure
​The app is delivered as a single self-contained HTML file:
​GAME'Z HUB (1).html — Markup, Tailwind CSS configuration, custom CSS themes/animations, and modular vanilla JavaScript (UI, ModalManager, GameModalsModule, BrainteaserModule, FavouritesModule, LikesModule, MobileConveyorModule, SettingsModule, LaughADayModule, MarqueeModule, FeaturedShowcaseModule, CatalogModule, AdminModule, SurpriseWheelModule, GameBattleModule).
​Running & Hosting
​1. Local Preview: Open GAME'Z HUB (1).html directly in any modern desktop or mobile browser.
​2. Static Hosting: Upload the HTML file to any static host (GitHub Pages, Netlify, Cloudflare Pages, or standard web hosting) mapped to gamezhub.co.uk. No build step or backend server is required.
​Updating Games & Links
​Game Catalog (DEFAULT_GAMES): Edit each game's title, description, badge, categories, webUrl, apkUrl, and customImageUrls inside the <script> section.
​Mobile Slots (IDEAL_MOBILE_SLOTS & Conveyor Markup): Update MGH001–MGH007 metadata and corresponding box elements in #idealMobilePingPongTrack.
​Jokes & Brainteasers: Add or edit entries in LAUGH_OF_THE_DAY_JOKES and WEEKLY_BRAINTEASERS.
​Browser Storage Keys
