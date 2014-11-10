To use **email notifications** or send invitations from Codebrag, you need to configure email server and provide application URL:

## Email server

```
email {
    smtp-host = "your.smtp.server.com"
    smtp-port = "465"
    smtp-username = "user@mydomain.com"
    smtp-password = "password"
    from = "user@mydomain.com"
    encoding = "UTF-8"
    ssl-connection = true
    verify-ssl-certificate = true
}
```

You can use internal SMTP server or external one (e.g. create [GMail](http://gmail.com/) or [Mandrill](http://mandrill.com/) account).

**Note:** Make sure Java has the required security certificates when using the SSL/TLS connection. You can skip certificate verification by setting `verify-ssl-certificate` to `false`.

## Application URL

Make sure that the `appliation-url` property is set, so that emails will contain correct Codebrag URL:
```
codebrag {
    ...
    application-url = "http://yourserver:8080"
}
```