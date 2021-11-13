```apache
Alias /floccus "${HD_WEBDAV}/sync/browser/floccus/"
<Directory "${HD_WEBDAV}/sync/browser/floccus/">
  Options +FollowSymLinks -MultiViews +Indexes +Includes
  DAV On
  AuthType Basic
  AuthName "floccus"
  AuthUserFile "${HD_WEBDAV}/passwd.dav"
  Require valid-user
</Directory>
```

(Courtesy of https://github.com/floccusaddon/floccus/issues/824#issuecomment-968090423)