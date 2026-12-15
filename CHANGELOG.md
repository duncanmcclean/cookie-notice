# Changelog

## v10.2.4 (2026-12-15)

### What's fixed
- PHP 8.6 Compatibility [#137](https://github.com/duncanmcclean/cookie-notice/issues/137) by @duncanmcclean
- Validate revision and consent types on the Scripts page [#141](https://github.com/duncanmcclean/cookie-notice/issues/141) by @duncanmcclean
- Bump the github-actions group with 4 updates [#138](https://github.com/duncanmcclean/cookie-notice/issues/138) by @dependabot



## v10.2.3 (2026-11-04)

### What's fixed
- Validate GTM Container ID format [#128](https://github.com/duncanmcclean/cookie-notice/issues/128) by @duncanmcclean
- Reject closing and uppercase script tags in inline JavaScript [#129](https://github.com/duncanmcclean/cookie-notice/issues/129) by @duncanmcclean
- Only execute inert consent scripts when a group is accepted [#130](https://github.com/duncanmcclean/cookie-notice/issues/130) by @duncanmcclean
- Validate and authorize the requested site when editing scripts [#131](https://github.com/duncanmcclean/cookie-notice/issues/131) by @duncanmcclean
- Encode the widget config so it is safe inside a script tag [#132](https://github.com/duncanmcclean/cookie-notice/issues/132) by @duncanmcclean
- Authorize the `manage scripts` permission on the Scripts page [#133](https://github.com/duncanmcclean/cookie-notice/issues/133) by @duncanmcclean
- Bump zizmorcore/zizmor-action from 0.6.0 to 0.6.1 in the github-actions group [#117](https://github.com/duncanmcclean/cookie-notice/issues/117) by @dependabot
- Bump zizmorcore/zizmor-action from 0.6.1 to 0.6.2 in the github-actions group [#118](https://github.com/duncanmcclean/cookie-notice/issues/118) by @dependabot
- Bump zizmorcore/zizmor-action from 0.6.2 to 0.6.3 in the github-actions group [#121](https://github.com/duncanmcclean/cookie-notice/issues/121) by @dependabot
- Bump zizmorcore/zizmor-action from 0.6.3 to 0.6.4 in the github-actions group [#123](https://github.com/duncanmcclean/cookie-notice/issues/123) by @dependabot
- Bump actions/setup-node from 7.0.0 to 7.1.0 in the github-actions group [#125](https://github.com/duncanmcclean/cookie-notice/issues/125) by @dependabot
- Bump the github-actions group with 2 updates [#126](https://github.com/duncanmcclean/cookie-notice/issues/126) by @dependabot



## v10.2.2 (2026-07-31)

### What's fixed
- Fix widget from flashing on page load when preferences are already set [#116](https://github.com/duncanmcclean/cookie-notice/issues/116) by @mefenlon
- Bump the github-actions group with 2 updates [#115](https://github.com/duncanmcclean/cookie-notice/issues/115) by @dependabot



## v10.2.1 (2026-07-10)

### What's fixed
- Add support for multiple `data-show-cookie-notice-widget` buttons on page [#113](https://github.com/duncanmcclean/cookie-notice/issues/113) by @mefenlon



## v10.2.0 (2026-07-08)

### What's new
- Add config option to disable a consent group checkbox [#111](https://github.com/duncanmcclean/cookie-notice/issues/111) by @mefenlon

### What's fixed
- Add `.npmrc` file [#102](https://github.com/duncanmcclean/cookie-notice/issues/102) by @duncanmcclean
- Add security policy by @duncanmcclean
- Bump the github-actions group with 3 updates [#104](https://github.com/duncanmcclean/cookie-notice/issues/104) by @dependabot
- Bump aglipanci/laravel-pint-action in the github-actions group [#105](https://github.com/duncanmcclean/cookie-notice/issues/105) by @dependabot
- Bump zizmorcore/zizmor-action from 0.5.3 to 0.5.6 in the github-actions group [#107](https://github.com/duncanmcclean/cookie-notice/issues/107) by @dependabot
- Bump actions/checkout from 6.0.2 to 6.0.3 in the github-actions group [#108](https://github.com/duncanmcclean/cookie-notice/issues/108) by @dependabot
- Bump shivammathur/setup-php from 2.37.1 to 2.37.2 in the github-actions group [#109](https://github.com/duncanmcclean/cookie-notice/issues/109) by @dependabot
- Bump the github-actions group with 2 updates [#110](https://github.com/duncanmcclean/cookie-notice/issues/110) by @dependabot



## v10.1.2 (2026-04-21)

### What's fixed
- Use `adaptiveWidth` prop in site selector [#101](https://github.com/duncanmcclean/cookie-notice/issues/101) by @duncanmcclean



## v10.1.1 (2026-04-13)

### What's fixed
- Upgrade to Vite 8 [#100](https://github.com/duncanmcclean/cookie-notice/issues/100) by @duncanmcclean



## v10.1.0 (2026-03-07)

### What's new
- Supports Laravel 13 #99 by @duncanmcclean
- Use trusted antlers in tests by @duncanmcclean
- Adopt `RunsUpdateScripts` trait #98 by @duncanmcclean



## v10.0.1 (2026-02-03)

### What's fixed
- Removed `ray()` call by @duncanmcclean



## v10.0.0 (2026-01-28)

> Please review the [upgrade guide](https://github.com/duncanmcclean/cookie-notice/blob/10.x/DOCUMENTATION.md#upgrading-from-v9x-to-v10x) before updating.

### What's new
- Statamic 6 support #91 by @duncanmcclean
- Upgraded to Tailwind CSS 4 #92 by @duncanmcclean
- Multi-site support #97 by @duncanmcclean

### What's changed
- Dropped support for PHP 8.2 and Laravel 11
- Dropped the custom settings page in favour of Statamic's new Addon Settings feature



## v10.0.0-alpha.3 (2025-12-20)

### What's new
- Multi-site support #97 by @duncanmcclean

### What's improved
- Dropped support for Laravel 11 #95 by @duncanmcclean



## v10.0.0-alpha.2 (2025-11-07)

### What's improved
- Improved layout of settings page
- Renamed update script



## v10.0.0-alpha.1 (2025-08-21)

> Please review the [upgrade guide](https://github.com/duncanmcclean/cookie-notice/blob/main/DOCUMENTATION.md#upgrading-from-v9x-to-v10x) before updating. 

### What's new
- Statamic 6 support #91 by @duncanmcclean
- Upgraded to Tailwind CSS 4 #92 by @duncanmcclean

### What's changed
- Dropped support for PHP 8.2 and Laravel 10
- Dropped the custom settings page in favour of Statamic's new Addon Settings feature
