1. Assemble CHANGELOG and determine version number
2. Bump version of
      * package.json
      * manifest.json
      * android/app/build.gradle (2x)
      * ios/App/App/Info.plist (2x)
3. Run `rm -rf dist/js && npm i && NODE_OPTIONS=--max-old-space-size=8192 gulp release && npx cap sync`
4. Generate signed APK
4. Generate signed app bundle for Play store
4. Test Android App
4. Test build in Chrome, Firefox
4. Commit changes as vx.x.x
5. `git push`
6. Wait for CI to pass
6. Tag commit as vx.x.x
6. `git push --tags`
6. Create github release and upload build
7. Merge develop into master: `git checkout master && git merge develop`
8. Submit to chrome webstore: https://chrome.google.com/webstore/devconsole/?hl=en_US
9. Submit to AMO: https://addons.mozilla.org/en-US/developers/addon/floccus/versions/submit/
10. Submit to Edge Addons https://partner.microsoft.com/en-us/dashboard/microsoftedge/
11. Publish iOS
    1. `npx cap open ios`
    2. Adjust MARKETING VERSION
    3. Xcode -> Product -> Archive
    4. Distribute app -> Upload to appstoreconnect
    5. Select correct distribution profiles
    6. Upload
12. Publish on Google Play (Make available on Open Testing track first)