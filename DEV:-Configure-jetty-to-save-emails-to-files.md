**Jetty environment descriptor (env.xml)**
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
           			    <Put name="mail.transport.protocol">txtfile</Put><!-- default transport set to "txtfile" --><!-- TODO: Should be "filetxt", not "txtfile"? -->
            			    <Put name="mail.files.path">target/email-messages</Put><!-- emails output folder -->
           			</New>
          		</Set>
       		</New>
     	</Arg>
    </New>
</Configure>
```
* **mail.transport.protocol** = default transport
* **mail.files.path** = where to save files

***
**Add `resource-ref` (web.xml)**
```xml
<resource-ref>
   <res-ref-name>mail/Session</res-ref-name>
   <res-type>javax.mail.Session</res-type>
   <res-auth>Container</res-auth>
</resource-ref>
```
***
**If used as maven-jetty-plugin add `javamail-file-transport` as jetty dependency (pom.xml)**
```xml
<plugin>
	<groupId>org.eclipse.jetty</groupId>
	<artifactId>jetty-maven-plugin</artifactId>
	<version>9.0.3.v20130506</version>
	<configuration>
		<webApp>
			<jettyEnvXml>env.xml</jettyEnvXml>
			<contextPath>/webapp</contextPath>
		</webApp>
	</configuration>
	<dependencies>
		<dependency>
		   	<groupId>org.jsoftware</groupId>
			<artifactId>javamail-file-transport</artifactId>
			<version>1.5.1</version>
		</dependency>
	</dependencies>
</plugin>
```