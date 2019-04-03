If you are using MacOS High Sierra or greater you can use the built-in webdav service if you want to store the bookmarks locally without additional software. It's super easy, just make sure your mac firewall allows incoming connections (I did NOT need to turn anything on in the preferences/sharing panel). 

• Enable webdav
`sudo wfsctl start`
You'll get an error about certificates, but they'll be created automatically.

• Have a look that it's running
`sudo wfsctl diagnose`

• There probably aren't any shares yet, but you can have a look:
`sudo wfsctl shares`

• Add a share (whatever folder you want, just make sure the mac user you're going to use for webdav access has rw permissions to this folder).
`sudo wfsctl share /users/shared/sync/bookmarks`

• Now see that the new share is there and says YES in the WebDAV column: 
`sudo wfsctl shares`
and make a note of the share point, should be "bookmarks" in this case

You are Done configuring WebDAV.

Now you can test it via finder (cmd-K), cyberduck, whatever. In this example the webdav url would be: https://YOURLOCALHOST:443/webdav/bookmarks

You will get prompted either by the OS or the app to accept the self-signed certificate.

Login to the webdav share using an existing local mac user account (I used a separate non-admin account, not my main one). Then once tested, use these settings (the URL, user, password) in the floccus extension (XBEL in WebDAV mode).

Activating WebDAV may enable authenticated WebDAV access to some or all of your user home directory. There is a setting to disable this but I haven't tested that out yet. I think it's: `/etc/wfs/wfs.plist`: Set `SynthesizeSharePointForUserHomeDir` value to `false`. (sourced info from: https://apple.stackexchange.com/questions/314689/how-to-set-up-macos-high-sierra-wfsctl-webdav-to-use-with-an-application-that ).
