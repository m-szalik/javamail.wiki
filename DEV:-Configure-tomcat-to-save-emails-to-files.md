1. Add **JavaMail API** (javax.mail.jar) to tomcat/lib directory if necessary. [Download page](https://java.net/projects/javamail/pages/Home)
1. Add **javamail-file-transport.jar** to tomcat/lib directory
1. Add **mail/Session** resources to application context (see below)
1. Check if you have required `resource-ref` entry in **web.xml**
1. Change output folder in **mail/Session** resource definition

***
**Context file example:**
```xml
<?xml version='1.0' encoding='utf-8'?>
<Context path="/yourApp" docBase="yourApp.war">
    <Resource   name="mail/Session" auth="Container" type="javax.mail.Session" 
                mail.transport.protocol="filetxt" 
                mail.files.path="/tmp/emails-folder"                 
    />
</Context>
```
* **mail.transport.protocol** = default transport
* **mail.files.path** = where to save files

***
**Add `resource-ref` to web.xml:**
```xml
<resource-ref>
   <res-ref-name>mail/Session</res-ref-name>
   <res-type>javax.mail.Session</res-type>
   <res-auth>Container</res-auth>
</resource-ref>
```

***
For more information see [Tomcat's configuration guide](http://tomcat.apache.org/tomcat-8.0-doc/jndi-resources-howto.html#JavaMail_Sessions)
