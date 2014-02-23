## Configure jetty to save emails to files

### Jetty environment descriptor (env.xml)
```xml
<?xml version="1.0"?>
<!DOCTYPE Configure PUBLIC "-//Mort Bay Consulting//DTD Configure//EN" "http://jetty.mortbay.org/configure.dtd">
<Configure id="wac" class="org.eclipse.jetty.webapp.WebAppContext">

    <!-- JavaMail session : configuring mock provider - see dependecy org.jsoftware:javamail-file-transport  -->	 
    <New id="mail" class="org.eclipse.jetty.plus.jndi.Resource">
     	<Arg><Ref id="wac"/></Arg>
     	<Arg>mail/Session</Arg>
     	<Arg>
       		<New class="org.eclipse.jetty.jndi.factories.MailSessionReference">
         		<Set name="properties">
           			<New class="java.util.Properties">
           			    <Put name="mail.transport.protocol">smtpfile</Put><!-- default tramsport is smtpfile -->
            			    <Put name="mail.smtpfile.path">target/email-messages</Put><!-- emails output folder -->
           			</New>
          		</Set>
       		</New>
     	</Arg>
    </New>

</Configure>
```