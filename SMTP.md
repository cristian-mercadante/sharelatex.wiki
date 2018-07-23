## Introduction
The administrator can add normal users to the website by adding their email in the "Manage Users" page. The platform generates a link to set the password. This link should be delivered somehow to the new user. If the email service is configured, then this phase will be automatic.

## Setup
Like always, parameters are passed by environment variables.

`SHARELATEX_EMAIL_FROM_ADDRESS` is the From Address.

`SHARELATEX_EMAIL_SMTP_HOST` is the SMTP hostname.

`SHARELATEX_EMAIL_SMTP_PORT` is the SMTP port to use.

`SHARELATEX_EMAIL_SMTP_SECURE` is a boolean value. If true, SMTP secure should be used.

`SHARELATEX_EMAIL_SMTP_USER` is the name of the user to authenticate.

`SHARELATEX_EMAIL_SMTP_PASS` is the password of the user.

`SHARELATEX_EMAIL_SMTP_TLS_REJECT_UNAUTH` is a boolean value. If true, unauthorized tls connections will be refused.

`SHARELATEX_EMAIL_SMTP_INGORE_TLS` is a boolean value. If true, turns off STARTTLS support.

`SHARELATEX_CUSTOM_EMAIL_FOOTER` is a HTML string to set a custom footer of the emails.