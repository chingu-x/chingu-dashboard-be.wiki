> [!CAUTION]
> If you see this error "Your sending activity is currently suspended", open a ticket with Mailjet support. 


### 1. Register your own account and set it up

Go to Templates > Email Templates
<br/>
![](images/mailjet-1.png)

Go to Transactional
<br/>
![](images/mailjet-2.png)

Create a new transactional template > Import MJML from file
<br/>
![](images/mailjet-3.png)


> [!NOTE]
> The mjml files are in the google drive - Pre-Dashboard Chingu Resources > Email Template Exports


Using the drag and drop editor
<br/>
![](images/mailjet-4.png)

Note the Template ID, then Save & Publish
<br/>
![](images/mailjet-5.png)

### 2. Create the 3 templates

```text
- Signup email verification
  Subject: Welcome to Chingu | Please verify your email address
  Name: Chance & Jim

- Attempted Registration
  Subject: Chingu | Attempted Registration with Your Email
  Name: Chance & Jim

- Reset Password
  Subject: Chingu | Reset Password
  Name: Chance & Jim
```


### 3. Find your API key

Account settings > API Key Management > Generate

> [!NOTE]
> Feel free to use my account, find the API Keys on clickup

```text
Signup: 5440666
Attempted Registration: 5440679
Reset Password: 5440682

API Key: 
Secret Key: 
```


### 4. Update the Code

with the above template ids src/utils/emails/templateIds.ts

update your .env file

```text
MJ_APIKEY_PUBLIC=
MJ_APIKEY_PRIVATE=
```


### 5. Test Email Account

I use Ethereal - feel free to use something else

> [!TIP]
> email / password on clickup
