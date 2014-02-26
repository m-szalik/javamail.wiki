## JavaMail extensions project is divided to two parts: 

#### For developers
![](https://raw.github.com/m-szalik/javamail/master/docs/javamail-introduction-dev.png)
 * No need to configure SMTP server
 * No need to send emails for existing email accounts
 * No risk of sending emails from developer's machines
 * Emails are stored on your disk instead of sent via smtp

[More](https://github.com/m-szalik/javamail/wiki/DEV:-What-is-javamail-file-transport%3F)

****
#### For administrators
![](https://raw.github.com/m-szalik/javamail/master/docs/javamail-introduction-admin.png)
 * Speed up your application and reduce delays while sending emails from your application (application is not waiting for SMTP server)
 * Email delivery warranty if your _mailQueue_ is configured to be persistent

*javamail-jms-transport extension* which saves messages in JMS queue.
and *javamail-jms2javamail ejb module* which receives messages from JMS queue and sends them via SMTP.

*This approach speeds up mail sending process - .*

[More](https://github.com/m-szalik/javamail/wiki/ADM:-Javamail-via-JMS)
****