# Prerequisites
Git, just grab it.

Maven, just grab it.

[Git Downloads](https://git-scm.com/downloads)

[Maven Downloads](https://maven.apache.org/download.cgi)

# Step 1.
Grab your .jar that you want to use.
I will be using minecraft-sever.jar (bukkit)

# Step 2.
Open gitbash and type in `mvn install:install-file -DgroupId=YOUR_GROUP -DartifactId=YOUR_ARTIFACT -Dversion=YOUR_VERSION -Dfile=YOUR_JAR_FILE -Dpackaging=jar -DgeneratePom=true -DlocalRepositoryPath=.  -DcreateChecksum=true`

For me, mine looks like this.

![](https://media.discordapp.net/attachments/782042954281517056/835619051748458586/unknown.png?width=1080&height=327)

# Step 3.
Upload the folder to your repo by going to Add Files and uploading it.

# Step 4.
You are basically done, you are gonna need to make your own raw github url.
It is pretty much already created.
Use this link and replace the Capitalized Wording with your own.

[http://raw.github.com/YOURNAMEHERE/YOURGITHUBREPO/YOURGITHUBBRANCH](http://raw.github.com/YOURNAMEHERE/YOURGITHUBREPO/YOURGITHUBBRANCH)

This is my Link for example:

[https://raw.githubusercontent.com/KoboDev/SupplyAndDemand/bukkit-repo-canyon](https://raw.githubusercontent.com/KoboDev/SupplyAndDemand/bukkit-repo-canyon)

# Conclusion and Notes
You should be only doing this if the repo or jar is no-longer obtainable on the internet/ Java Devolping.
Also,

YOURNAMEHERE = Your username 

YOURGITHUBREPO = Your github project

YOURGITHUBBRANCH = The projects branch

If that was ever confusing.