`#!/bin/sh` <br>
`# Create folder with the date` <br>
mkdir /tmp/$( date '+%Y-%m-%d' )

`# Copy your file into the folder` <br>
cp /var/**Your file** /tmp/$( date '+%Y-%m-%d' )/**Your file**

`# Goes to the tmp directory` <br>
cd /tmp/

`# Creates a tar.gz file in the folder` <br>
tar -zcf $( date '+%Y-%m-%d' ).tar.gz $( date '+%Y-%m-%d' )

`# Uses **gdrive** to upload file to Google Drive`  <br>
/usr/local/bin/gdrive upload $( date '+%Y-%m-%d' ).tar.gz

`# Remove folder` <br>
rm -rf /tmp/$( date '+%Y-%m-%d' )

`# Remove file`  <br>
rm -rf /tmp/$( date '+%Y-%m-%d' ).tar.gz


**Add in cron.**
**To run /bin/bash location of your .sh file**