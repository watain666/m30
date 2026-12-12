# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/).

## [0.1.27] - 2026-12-12

### Changed
- Normalize loudness across all 79 Day 1–30 audio recordings to `-16 LUFS` with true-peak limiting so playback stays consistent and audible alongside mobile navigation prompts.

### Fixed
- Correct the AI guide audio file path in `content/day/guide/_index.md`.

## [0.1.26] - 2026-08-04

### Fixed
- Correct Day 3 wording from `巨細靡遺` to `鉅細靡遺`.
- Correct high-confidence typos, missing characters, pronouns, and punctuation across 23 additional daily reflection pages.
- Align section titles in Day 4, Day 17, and Day 21 with their corresponding course audio titles.

## [0.1.25] - 2026-07-31

### Fixed
- Serve the site, navigation links, assets, and PWA scope from the GitHub Pages `/m30/` subpath.
- Preserve the `/m30/` prefix when the homepage redirects to the current day's course.
- Stop publishing the expired `miracle30.live` custom-domain configuration and replace its contact address with GitHub Issues.

## [0.1.24] - 2026-07-26

### Fixed
- Right-align wrapped next-page titles in the mobile previous/next navigation.

## [0.1.23] - 2026-07-22

### Fixed
- Use one soft amber highlight treatment for search-result excerpts and the matching passage after navigation.
- Keep the passage highlight visible after navigation so it remains consistent with the search result.

### Added
- Add a rendered-site regression check that verifies both search highlight locations share one CSS rule.

## [0.1.22] - 2026-07-22

### Fixed
- Keep the mobile search field at 16px so iOS does not zoom the PWA when the field receives focus.

### Added
- Add a rendered-CSS regression check that preserves the iOS-safe search field font size.

## [0.1.21] - 2026-07-22

### Fixed
- Make the audio metadata regression check use standard `grep` so it runs on the GitHub Actions deployment image.

## [0.1.20] - 2026-07-22

### Added
- Add a rendered-site regression check for every audio player's lock-screen title and artist metadata, and run it before deployment.

### Fixed
- Synchronize each playing audio track's title, artist, and course name to the browser Media Session so iOS lock-screen controls display the correct information.
- Give the AI guide player an explicit title and artist instead of falling back to the filename.

## [0.1.16] - 2026-07-22

### Added
- Enable full-text search across all daily reflection content, with matched excerpts and literal-match highlighting in search results.
- Let each search result link directly to the matched passage; the target scrolls into view, highlights temporarily, then clears the highlight parameter from the URL.

### Fixed
- Update the self-maintained `hugo-book` fork’s day-page base template to use Hugo’s current language APIs, removing the remaining deprecation warnings during builds.

## [0.1.15] - 2026-07-22

### Changed
- Migrate theme submodules to self-maintained forks under `watain666` (tracking branch `m30`) so Hugo compatibility patches can be maintained independently of upstream:
  - `hugo-shortcode-roneo-collection` (GitHub mirror)
  - `hugo-book` (GitHub fork)

### Fixed
- Hugo v0.164 compatibility: replace the removed `getJSON` function with `resources.GetRemote` piped to `transform.Unmarshal` (with error handling) across the `archive-audio`, `audio-archive`, `github-api`, and `wordpress-api` shortcodes, resolving the `function "getJSON" not defined` build error.
- Replace deprecated configuration and template APIs: `languageCode` → `locale`, `.Site.LanguageCode` → `.Site.Language.Locale`, `.Language.LanguageDirection` → `.Language.Direction`, and `.Sites` → `hugo.Sites`, eliminating all build-time deprecation warnings.

## [0.1.14] - 2025-12-30

### Fixed
- Comprehensive content review: Corrected various typos, punctuation, and text inconsistencies across Day 1 to Day 30 reflections (including directory index pages `_index.md`) to ensure high-quality reading experience.
- Updated the phrase "心程意識" to "心和意識" and "紀對" to "絕對" in the 30th daily reflection for improved accuracy.

## [0.1.13] - 2025-10-22

### Added
- Add LINE Bot section to user guide with quick access link and preview image

## [0.1.12] - 2025-10-17

### Fixed
- Correct phrasing in Day 20 reflection by changing "項獻" to "貢獻" for improved text accuracy and readability

## [0.1.11] - 2025-10-16

### Fixed
- Correct phrasing in Day 16 reflection by changing "此做出回應" to "依此做出回應" for improved grammar and readability

## [0.1.10] - 2025-10-14

### Fixed
- Correct phrasing in Day 14 reflection by changing "嫵媚人" to "嫵媚動人" for improved text accuracy and readability

## [0.1.9] - 2025-10-07

### Fixed
- Correct phrasing in daily reflections, including updating "無時不刻" to "無時無刻" and revising "清楚" to "清除" in the 6th entry, to improve overall clarity, consistency, and accuracy.

## [0.1.8] - 2025-09-15

### Fixed
- Fix typo in Day 15 reflection content by changing "驚呀" to "驚訝" for improved accuracy

## [0.1.7] - 2025-09-11

### Changed
- Increase menu width from 21rem to 22rem to improve layout of the book menu content

## [0.1.6] - 2025-09-10

### Fixed
- Update title and audio filename for Day 10 reflection to enhance clarity and consistency

## [0.1.5] - 2025-09-05

### Added
- Add HTML partial for dynamic document head title inclusion in documentation pages
- Enhance audio shortcode with optional title and artist parameters for better metadata control

### Changed
- Improve text formatting and readability in daily reflections (Day 7, Day 28, Day 30)
- Standardize terminology consistency by updating "幻相" to "幻象" in Day 13 and Day 20 content

### Fixed
- Correct minor text inconsistencies and grammatical issues across multiple daily reflection pages
- Resolve text formatting issues to improve content clarity and flow

### Removed
- Remove metadata test page as it is no longer needed

## [0.1.4] - 2025-09-04

### Added
- Add metadata test page for audio playback on mobile

## [0.1.3] - 2025-09-04

### Changed
- Automate version push in Makefile for streamlined deployment process

## [0.1.2] - 2025-09-04

### Added
- Add versioning support and build automation with version parameter in hugo.toml
- Create Makefile to automate version updates, website builds, and development server setup
- Add metadata to audio files for mobile media player display

### Changed
- Enhance footer layout and spacing with improved bottom margin for footer date link
- Add horizontal rule in footer for better visual separation

## [0.1.1] - 2025-09-03

### Added
- Update Plyr menu positioning and add internationalization support for audio player controls
- Add Open Graph image for improved social media sharing
- Add comprehensive README.md with detailed project documentation
- Add CHANGELOG.md for tracking project changes
- Add audio shortcode for embedding audio players with customizable options
- Enhance PWA support by adding multiple favicon sizes and updating web app manifest

### Changed
- Standardize all 30-day course titles to match book table of contents exactly
- Update title formatting for consistency across all course pages
- Improve audio file naming consistency with course titles
- Enhance shortcode syntax compliance for better Hugo processing
- Simplified footer date display by removing calendar icon for cleaner appearance
- Optimized footer alignment structure to resolve layout issues after theme updates
- Restored `footer-date-link` styling classes for consistent text formatting

### Fixed
- Resolve Hugo shortcode processing errors that caused `HAHAHUGOSHORTCODE` warnings
- Fix nested shortcode syntax issue in Markdown links that prevented proper rendering
- Correct audio file references to match actual filenames
- Fix punctuation inconsistencies in audio file names (comma vs period separator)
- Fix character encoding issues in Chinese audio filenames
- Remove problematic nested shortcode usage in guide page
- Fixed footer alignment issues that occurred after Hugo theme updates
- Resolved footer element misalignment between date and motivational text
- Ensure all audio shortcode references point to existing files
- Enhance audio player functionality with autoplay control and automatic playback of subsequent audio files
- Implement Plyr audio player styles for better user experience
- Update Plyr styles and controls for improved functionality and consistency
- Update audio playbook instructions to include autoplay feature
- Refine navigation instructions in user guide for clarity on course selection
- Update meta tag for mobile web app capability to align with current standards
- Correct typographical errors in Chinese text for improved readability

### Removed
- Remove useless audio fallback handler

## [0.1.0] - 2025-09-02

### Added
- Initial release of Miracle 30 website
- Complete 30-day spiritual growth course content (Day 1-30 + Guide)
- Audio playback functionality with Plyr.js player
- PWA support with offline capabilities and installable app
- Auto-redirect to daily course feature based on current date
- Dark/light theme switching with system preference detection
- Custom audio shortcode for Hugo content management
- Service Worker for caching strategy and offline browsing
- Git submodule-based theme management system
- Custom SCSS styling for Chinese content optimization
- Responsive design for mobile, tablet, and desktop devices
