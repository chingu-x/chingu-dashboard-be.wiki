# Authentication
## Technology Used
- [Passport](https://www.passportjs.org/)
- JWT (httpCookies)

## Strategies
- [x] Username/password - local strategy
  - [x] Signup
  - [x] resend verification email
  - [x] verify email
  - [x] login
  - [x] refresh access token
  - [x] revoke access token (admin only)
  - [x] logout
  - [x] reset password
- [ ] Discord

1. User logins with one of the above methods
2. Server verifies and sets access and refresh tokens (http cookies)

## Notes on username/password signup and reset process
- we should avoid returning statuses which indicate whether the account exists in our database 
- we have set up a cron job to automatically clean up verification tokens every 2 weeks
- emails are sent by [MaliJet](../Mailjet.md)

> [!NOTE]
> edge case 1: user trying to sign up again with an unactivated email (from previous signup)
>
> send another email (replace old token), also update the password

> [!NOTE]
> edge case 2: user trying to sign up with an existing email (activated)
> 
> do not return error message, but send an email saying someone trying to create an account with that email, if they forget the password please use the reset password feature

> [!NOTE]
> edge case 3: user never receive emails for activation / reset password (could be email server issue or any technical issues)
>
> 1. Allow admins to manually activate the account if user contact us on discord
> 2. Allow admins to set a temporary password, and user should be able to change their password when they are logged in (not forget password link)

## Sign up and reset password flow
A jwt token signed with a random string from the built-incrypto library + userId will be emailed to the user, the token will have an expiry of 1 hour, and will be single use

Token Format:
```
{
  token: 'MFR_uJHRnHdK6sqq1IoXE6vwVFtxo2mFUzSYfI4Vc9nv6JKT6T5mKk-QLsM9kvKAheOaF1ZoToGJy8lT0rnaaA',
  userId: '7e1a8d44-fabe-4196-87ee-2a7ba4b85a29',
  signOptions: { expiresIn: '1h' },
  iat: 1702046224,
  exp: 1702651024
}
```

![auth-1](https://github.com/user-attachments/assets/e555e12d-eba5-4beb-8fe9-5d10704751b4)


## Refresh token

![auth-2](https://github.com/user-attachments/assets/76e3392f-e91e-4c9a-8008-27dfc2858283)

## References
[NestJS Recipes Passport](https://docs.nestjs.com/recipes/passport)
<br/>
[Net Ninja OAuth (Passport.js)](https://youtu.be/tNk2FSKlSYU)
<br/>
[NestJS Authentication: JWTs, Sessions, logins, and more! | NestJS PassportJS Tutorial](https://youtu.be/_L225zpUK0M)
<br/>
[Guide to Verification Emails – Best Designs and Examples](https://designmodo.com/verification-emails/#subject-lines-for-verification-emails)
<br/>
[Refresh Tokens Explained](https://www.youtube.com/watch?v=_vecyDnQJeo&ab_channel=WittCode)

# Authorization
