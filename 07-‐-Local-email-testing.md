* Download MailHog from [here](https://github.com/mailhog/MailHog/releases/download/v1.0.1/MailHog_windows_386.exe)
* Run the file and keep the new cmd window running
* Update the .env following values:

`MAIL_DRIVER=smtp`

`MAIL_HOST=mailhog`

`MAIL_PORT=1025`

`MAIL_USERNAME=null`

`MAIL_PASSWORD=null`

`MAIL_ENCRYPTION=null`


* Save changes
* The test email environment can be accessed at  http://localhost:8025