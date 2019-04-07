If you are accessing a WebDAV storage location that uses a self-signed certificate, you will likely have some issues when using Floccus. You may receive a network/auth error within the extension. 

## Using Your Browser

#### For Chrome/Brave Browsers:

BEFORE attempting to setup your WebDAV connection in the extension, access the WebDAV base URL within the web browser (if using multiple profiles, do so within the profile you will setup Floccus in). 

Example: If your WebDAV URL will be: https://YOURLOCALHOST:443/webdav/bookmarks, then:
1. Visit in your browser: https://YOURLOCALHOST:443
2. You will receive an error that your connection is not private. 
3. Click the “Advanced” button. 
4. Click “Proceed to YOURLOCALHOST (unsafe)”

This will accept the self-signed certificate into the browser. You may need to redo these steps occasionally if the extension stops working with a network error. 

## Using Your Certificate Store

### For Debian/Ubuntu
1. Open your terminal/console.
2. Copy your self-signed certificate to the certificate store:  
`sudo cp /path/to/self-signed-cert /usr/local/share/ca-certificates/`
3. Update your certificate store:  
`sudo update-ca-certificates`

### For Windows (7/8/10)
1. Open the "Run" dialog by pressing [Windows Key]+[R] or clicking Start -> Run. Type `mmc.exe` and press [Enter] or click OK.
<img src="/jellykells/floccus/blob/wiki-images/img/wiki/run.gif?raw=true" alt="run.gif" width="50%">  

2. Add the Certificates Snap-in by clicking File -> Add/Remove Snap-in...  
<img src="/jellykells/floccus/blob/wiki-images/img/wiki/snapin.gif?raw=true" alt="snapin.gif" width="50%">  

Then in the following dialogs click Certificates -> Add -> Finish -> OK  
<img src="/jellykells/floccus/blob/wiki-images/img/wiki/add.gif?raw=true" alt="add.gif" width="50%">

3. Navigate to Certificates - Current User -> Trusted Root Certification Authorities -> Certificates  
<img src="/jellykells/floccus/blob/wiki-images/img/wiki/navigate.gif?raw=true" alt="navigate.gif" width="75%">  

4. In the pane on the right click More Actions -> All Tasks -> Import  
<img src="/jellykells/floccus/blob/wiki-images/img/wiki/import.gif?raw=true" alt="import.gif" width="50%">  

5. Follow the steps in the Certificate Import Wizard
<img src="/jellykells/floccus/blob/wiki-images/img/wiki/CertGuide.Wizard.png?raw=true" alt="CertGuide.Wizard.png" width="50%">  

**Ensure your certificate is placed in the Trusted Root Certification Authorities store**  
<img src="/jellykells/floccus/blob/wiki-images/img/wiki/CertGuide.Store.png?raw=true" alt="CertGuide.Store.png" width="50%">  