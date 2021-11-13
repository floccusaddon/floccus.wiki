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