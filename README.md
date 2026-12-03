This repository contains information to get github working with Rstudio on the NEFSC cloud. It is a bit of a pain; more pain than necessary if you are working on a normal computer.

For info on the containers, browse the repo at this point [e13db3](https://github.com/NEFSC/READ-SSB-LEE-On-the-servers/tree/e13db394775c439fe03c14d2809bb90b5911471e)

# Connecting to Github

This works for connecting over https. I have no idea what to do if you want to connect over ssh.

## Make a personal access token

These instructions are functional as of on Dec 03, 2026 and works on the Rstudio on cloud.

1. Sign into your github account.  In the top right, click the down arrow next to your profile pic and go down to settings.
2. On the left hand side, select developer settings.
3. Click Personal Access Tokens and generate a new classic token.  Change the expiration to "30 Days". Give it all the permissions. Or some. I don't know.
4. Copy and Paste the that token somewhere safe, like KeePass.  Don't lose it. 
5. Use the "Configure SSO" dropdown to authorize it for your organization.


Note: If you have already created a repo you would like to access, you will need to use the corresponding token to gain access to your repo not a new one. 

## Storing the personal access token on the servers
We need to store the personal access token on the servers. This is a great mystery. A great mystery indeed.

Open a terminal inside Rstudio and set you user.name and user.email
```
```
git config --global user.name your_github_user_name
git config --global user.email your_email@noaa.gov
git config --global credential.helper store
git config --list
```

In Rstudio's console type:
```
gitcreds::gitcreds_set()
``` 
and paste in your token. I'm not sure if this persists if you "start fresh" from the Rstudio Gateway tile. My guess is not.



I have not tried these yet:

1. Try adding adding 
```
GITHUB_PAT=<your_pat_here>
```
to the end of your .Renviron file.

2.  Try adding :
```
Sys.setenv(GITHUB_PAT = "<YOUR_PAT_HERE>")
```
To your .Rprofile.  One of these will work, but we're not exactly sure which.

# Connecting to Oracle

If you want to use the ROracle library, you will need to put the .Renviron into your home directory.  

# Network drives

I have a very simple .Rprofile which sets up *network_location_remote* and *network_location_desktop* to be aware of places on the network.  If you want to use it, also put it in your home directory. 

# Disclaimer type thing
This repository is a scientific product and is not official communication of the National Oceanic and Atmospheric Administration, or the United States Department of Commerce. All NOAA GitHub project code is provided on an "as is" basis and the user assumes responsibility for its use. Any claims against the Department of Commerce or Department of Commerce bureaus stemming from the use of this GitHub project will be governed by all applicable Federal law. Any reference to specific commercial products, processes, or services by service mark, trademark, manufacturer, or otherwise, does not constitute or imply their endorsement, recommendation or favoring by the Department of Commerce. The Department of Commerce seal and logo, or the seal and logo of a DOC bureau, shall not be used in any manner to imply endorsement of any commercial product or activity by DOC or the United States Government.
