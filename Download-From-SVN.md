# What Is The SVN Version?

Honestly, if you're asking this then the SVN release probably isn't for you. The SVN release is divided into 2 sedctions - the trunk and the branches. The trunk is supposed to contain the most stable mainstream release of the SVN (although it may still be pretty buggy). The branches contain forks of View Panel (versions that use View Panel as a base but differ from its core greatly) which may be pretty stable (or not) and an in development version which is not fit for being committed to the trunk.

## So What Exactly Can Be Stored In Branches?

Versions of View Panel in heavy development (IE: Version that don't work at all) and versions of View Panel that copy the functionality but get to it in a different way - so if View Panel was redone in Ajax it would be stored as a branch called VPAjax.

## How Do I Know What's Stable?

A trunk release of View Panel version x will be more stable than a branch release of View Panel version x. But something like VPAjax is wildcard and the only way to find out would be to read the documentation included in the release.

# How Do I Get An SVN Version?

Linux Get some Version Control Software. I recommend RabbitVCS purely because it has a GUI. Find out how to install that here. Create a new folder. Right click that folder, scroll down to RabbitVCS SVN and click on Checkout. In the URL box enter 'http://viewpanelblogger.googlecode.com/svn/trunk/' to checkout the latest trunk revision. Click OK.

Windows Coming soon.

Mac Coming soon.