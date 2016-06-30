## How to detect user languages

1. URL parameter `?lang=fi`.
    1. For search engine spiders to index pages of all languages.
    2. Used to switch languages. Save to database (login) or cookie (not login).
2. Login: user setting in database.
3. Not login: cookie setting.
4. Browser language preference (different from browser UI language). "HTTP_ACCEPT_LANGUAGE"
4. Use English.

Page content and website UI uses the same language. So there is only one language selector.

## Config

`config/app.php`

```php
'locale' => 'en', // Default language

'available_locale' => ['en', 'fi', 'sv', 'zh', 'pt', 'es', 'fr', 'de'], // Available languages

'fallback_locale' => 'en', // Fallback language
```

## PHP Class

`app/Localization/Languages.php`

This class provides useful functions to get language code, name and decide best match.

## Middleware

`app/Http/Middleware/LocaleDetect.php`

This middleware will detect current language based on URL parameter, user settings, cookie and browser languages.

## View

`resources/views/components/dropdown/languages.blade.php`

A dropdown menu for choosing languages.

## JavaScript

`resources/assets/js/services/locale-detect.js`

Save locale setting to cookie. This is very useful for guest users.
