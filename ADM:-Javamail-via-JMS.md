## How does it work?
This extension add special mail transport named **smtpjms**. This transport saves your email messages in JMS queue (jsm/mailQueue) which is a lot faster than sending via remote smtp.

There is also an EJB module that takes messaes from __jms/mailQueue__ and sends them via real smtp server (configured in javax.mail.Session on your application server).
![Diagram](https://raw.github.com/m-szalik/javamail/master/docs/javamail-jms.png)

## Download
http://oss.sonatype.org/content/groups/public/org/jsoftware/javamail

## How to configure?
1. Add **javamail-jms-transport.jar** to your server lib directory
1. Restart the server
1. Create jms queue named: **jsm/mailQueue**
1. Create javax.jms.QueueConnectionFactory if necessary
1. Create **javaMail Session** jndi resource 
1. Configure it for your real smtp server
1. Set **Transport Protocol** of your new configured mail/Session to **smtpjms**
1. Set **Transport Protocol Class** of your new configured mail/Session to ***org.jsoftware.javamail.SmtpJmsTransport**
1. Deploy EJB module **javamail-jms2javamail.jar**
1. Optional: Add properties to your mail/Session (there are defaults as below):
```
mail.smtpjms.dstProtocol = smtp 							# destination protocol
mail.smtpjms.validateFrom = true							# check or not if FROM is set
mail.smtpjms.jmsQueue = jms/mailQueue						# JMS Queue to store emails - must be jms/mailQueue
mail.smtpjms.jmsQueueConnectionFactory = jms/queueConnectionFactory		# JMS connection factory 
```

## Additional mail headers
| header | description | possible values | default value |
----|------|----|----
| X-Send-priority|JMS priority used when creating JMS message | "low", "high", "normal" or any numeric value between 0 and 9 | "normal" |
| X-Send-expire | Time to live in milliseconds | numeric value | none = forever |

