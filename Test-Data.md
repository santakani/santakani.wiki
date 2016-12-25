If you want to run a test server with test data, rather than an empty instance, run:

```
php artisan migrate:refresh --seed
```

and then download test image files:

- [image.tar.gz](https://drive.google.com/open?id=0B7uQUkIMubfDZTdLZC1idVJZSTA)
- [image.zip](https://drive.google.com/open?id=0B7uQUkIMubfDZEZEWmlCM3ItRjA)

extract archive and copy `image` folder to `public/storage`.

# Test User Accounts

Role   | Email address      | Password
-------|--------------------|-----------
Admin  | admin@example.com  | abcd123456
Editor | editor@example.com | abcd123456
User   | user@example.com   | abcd123456

# Amount of Test Objects

Type      | Amount
----------|--------
User      | 50
Tag       | 50
Image     | ~1000
City      | 68 (Only Finland)
Country   | 54 (Only Europe)
Design    | ~250
Designer  | 50
Place     | 50
Story     | 50
Like      | ~1000

# See Also

- https://github.com/fzaninotto/Faker
- https://source.unsplash.com/
- http://loripsum.net/