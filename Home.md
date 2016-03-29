Welcome to the trac-hack wiki!

## multiple sender

When free email servier limit the daily mail count, we could register a lot email to send notification:
- trac_notification1@foo.org
- trac_notification2@foo.org
- trac_notification3@foo.org
- ...
- trac_notification{n}@foo.org

```
[root@glue trac]# pwd
/usr/lib/python2.6/site-packages/Trac-1.0-py2.6.egg/trac
```

```
[root@glue trac]# diff -u notification.py.backup20150806 notification.py
```

```diff
--- notification.py.backup20150806	2015-08-06 03:03:32.730525463 +0800
+++ notification.py	2016-03-29 14:40:15.165189460 +0800
@@ -36,6 +36,8 @@
         '[a-zA-Z](?:[-a-zA-Z\d]*[a-zA-Z\d])?' # TLD
         )
 
+import random
+RANDOM_NUMBER = random.randint(1, 16)
 
 class IEmailSender(Interface):
     """Extension point interface for components that allow sending e-mail."""
@@ -160,10 +162,15 @@
             server.starttls()
             server.ehlo()
         if self.smtp_user:
-            server.login(self.smtp_user.encode('utf-8'),
+            #[chenyang] fuck mail.163.com
+            #server.login(self.smtp_user.encode('utf-8'),
+            server.login(self.smtp_user.replace('*', str(RANDOM_NUMBER)).encode('utf-8'),
                          self.smtp_password.encode('utf-8'))
         start = time.time()
-        server.sendmail(from_addr, recipients, message)
+        #[chenyang] fuck mail.163.com
+        #server.sendmail(from_addr, recipients, message)
+        self.log.info("From: %s" % (from_addr.replace('*', str(RANDOM_NUMBER))))
+        server.sendmail(from_addr.replace('*', str(RANDOM_NUMBER)), recipients, message)
         t = time.time() - start
         if t > 5:
             self.log.warning('Slow mail submission (%.2f s), '
@@ -328,7 +335,9 @@
         if not from_email:
             from_email = config.get('smtp_from')
             from_name = config.get('smtp_from_name') or self.env.project_name
-        self.replyto_email = config.get('smtp_replyto')
+        #[chenyang] fuck mail.163.com
+        #self.replyto_email = config.get('smtp_replyto')
+        self.replyto_email = config.get('smtp_replyto').replace('*', str(RANDOM_NUMBER))
         self.from_email = from_email or self.replyto_email
         self.from_name = from_name
         if not self.from_email and not self.replyto_email:
```

```
/home/trac/conf/trac.ini
```

```
smtp_from = trac_notification*@foo.org
...
smtp_replyto = trac_notification*@foo.org
...
smtp_user = trac_notification*@foo.org
```