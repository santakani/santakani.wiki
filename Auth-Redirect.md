## Auth Modal (AJAX)

When click like button, comment box, JavaScript popup an auth modal. This modal login or register user through AJAX. After login or register successfully, reload curent page. Social login buttons link to providers' website, so it use redirect parameter to go back curent page. (See next section "Redirect Parameter")

![Imgur](http://i.imgur.com/evwHjZq.png)

By default, Laravel AuthController does not support AJAX: it always return redirect response, which is invalid for AJAX requests. So we overrided some functions and force return JSON or empty (just 200 OK status code) when receive AJAX requests.

See:
- app/Http/Controllers/Auth/AuthController.php
- resources/views/auth/modal.blade.php
- resources/assets/js/components/auth-modal.js

## Redirect Parameter

When users directly click login, register or social login links, these URLs contain `?redirect=xxx` parameter. RedirectParameter middleware will process it and save it to session. After auth successfully, users will be redirected back to the specified URL.

```
http://santakani.com/place?city_id=9&type=shop
--> click login, go to login page -->
http://localhost:8088/login?redirect=http%3A%2F%2Fsantakani.com%2Fplace%3Fcity_id%3D9%26type%3Dshop
--> post login -->
http://localhost:8088/login
--> redirect back -->
http://santakani.com/place?city_id=9&type=shop
```

Redirect URL can contain parameters and hashes.

Only routes that return `redirect()->intended()` can redirect users back to start page. So only these routes need redirect parameter. Theses routes include:

- login
- register
- auth/facebook
- auth/google
- auth/twitter

See:

- app/Http/Middleware/RedirectParameter.php
- resources/views/layout/navbar.blade.php
- resources/views/auth/modal.blade.php

## Auth Middleware

When a route was assigned with "auth" middleware, when visiting the page, user will be automatically redirect to login page. After login or register, user will redirect back.
