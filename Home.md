Welcome to the Login using OTP

I added User Authentication using OTP (One-Time Password) for user login, making the application more secure. Here's a quick overview of the steps I took:

**Migration**: Created a migration to add an `otp` field to the User model.

```
rails g migration add_otp_field_to_user otp:string
```