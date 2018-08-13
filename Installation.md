Before proceeding with the installation, we recommend backing up the Seahub folder in the current Seafile Server folder ~/seafile-server-latest/.

Please also check the compatability list below.

### FTP
1. Pick the right branch for your seafile version from GitHub. Branches are named x.x_y.y.y_x86-64 (x.x being the version of Seamate, y.y.y indicating the Seafile version).
2. Click on "Clone or download" and select "Download ZIP" to retrieve an archive name "seamate-1.0_6.3.0_x86-64.zip" or similar.
3. Unzip the archive with your preferred unzipper. (Note: Depending on how you unzip, the folder structure varies.)
4. Open the unzipped folder until you see the README.md and the folder "seahub".
5. Drag the seahub folder into your remote directory ~/seafile-server-latest/ using your FTP client - some new files are created, some overwritten (disregard the other folders).
6. Restart seahub via bash.

If you have downloaded/unzipped the file with another user than the Seafile user, you have to change ownership to the Seafile user manually.

### SSH/Bash
1. Log in as Seafile user (= the user that runs Seafile; this user can but need not be "seafile").
2. Change directory to the current Seafile Server folder:  
```cd ~/seafile-server-latest/```
3. Pick the right branch for your seafile version from GitHub. Branches are named x.x_y.y.y_x86-64 (x.x being the version of Seamate, y.y.y indicating the Seafile version)
4. Clone the branch into the current folder (~/seafile-server-latest/):   
```git clone --single-branch -b x.x_y.y.y_x86-64 https://github.com/datamate-rethink-it/seamate.git```
5. The files will be downloaded into the folder /seamate/. Now copy all files inside /seamate/ into ~/seafile-server-latest:   
```cp -rv seamate/* ./``` (-v show where the files are copied)
6. Restart seahub.
7. (Optional) Delete the /seamate/ folder:   
```rm -r seamate```

If you have downloaded/unzipped the file with another user than the Seafile user, you have to change ownership to the Seafile user manually.