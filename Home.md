## JavaMail extensions project is divided to two parts: 

#### For developers
![](https://raw.github.com/m-szalik/javamail/master/docs/javamail-introduction-dev.png)

**javamail-file-transport extension** which contains *smtpfile transport*. The *smtpfile transport* allows to save emails to files instead of sending real email. 

*It allows developers to develop applications without configuring fake SMTP servers.*

[More](https://github.com/m-szalik/javamail/wiki/DEV:-What-is-javamail-file-transport%3F)


#### For administrators
![](https://raw.github.com/m-szalik/javamail/master/docs/javamail-introduction-admin.png)

*javamail-jms-transport extension* which saves messages in JMS queue.
and *javamail-jms2javamail ejb module* which receives messages from JMS queue and sends them via SMTP.

*This approach speeds up mail sending process - reduce delays while sending emails from your enterprise application.*

[More](https://github.com/m-szalik/javamail/wiki/ADM:-Javamail-via-JMS)
