# Operating System

If you want to use Windows, it would be simpler to run a virtual machine with Linux. If you really want to compile and develop directly from Windows, you should plan some time to resolve all the little bugs that will occur.

# Java Development Kit

- OImaging aims to be compatible with version at least 1.8, so we use openjdk 1.8. Download it with your package manager or from https://openjdk.java.net/projects/jdk8/

# Maven

- OImaging use Maven as project manager. Download it with your package manager or from https://maven.apache.org/download.cgi.
- I currently use Maven 3.6.3. Be sure that your terminal is using the correct maven with commands `which mvn` and `mvn -version`.
- You should have a `~/.m2/` directory in your home folder. Please create a file `settings.xml` inside it and fill it with the following content:

```xml
<settings>
    <!-- offline
    | Determines whether maven should attempt to connect to the network when executing a build.
    | This will have an effect on artifact downloads, artifact deployment, and others.
    |
    | Default: false
    -->
    <offline>false</offline>
    <profiles>
        <profile>
            <id>dev</id>
            <properties>
                <!-- disable jar signer -->
                <jarsigner.skip>true</jarsigner.skip>
                <!-- disable javadoc -->
                <maven.javadoc.skip>true</maven.javadoc.skip>
                <!-- disable tests -->
                <maven.test.skip>true</maven.test.skip>
            </properties>
        </profile>
    </profiles>
    <activeProfiles>
        <activeProfile>dev</activeProfile>
    </activeProfiles>
</settings>
```

# Netbeans

- Download a recent version from Apache, as the time of writing from this web page: https://netbeans.apache.org/download/nb125/nb125.html
- Do not install Netbeans from *Flatpak* as it uses its own JDK, I had problems with this (I do not say it is impossible).
- Add the JDK 1.8 from Netbeans menu: `Tools` > `Java Platforms` > `Add Platform`.
- You can set the default JDK for Netbeans in the configuration file `netbeans.conf`.
- Be sure that `Tools` > `Options` > `Java` > `Maven` displays the correct version of Maven. If it uses a too old "bundled" one that causes bugs, set the link to your own Maven install instead.
- If Netbeans 12.6 has trouble to start properly, check that `~/netbeans-12.6/netbeans/etc/netbeans.conf` has the param `netbeans_jdkhome` set to some java home. I put mine to `"/usr/lib/jvm/java-8-openjdk-amd64/"`.

# JMMC Java Build

- Clone the repository JMMC Java Build and follow the README instructions (it consists of calling some bash scripts).
- While Netbeans will use the Java Platform selected, the bash script will call the `mvn` command directly, which do not use the Netbeans configuration with Java Platforms. You may check the Java version used by `mvn` with `mvn -version`. In case this Java version is problematic, set `$JAVA_HOME` to the correct JDK before launching the script.

# OImaging

- Clone the repository OImaging and open it as a Netbeans project. Then you can Build & Run from Netbeans.
- There is already a OImaging folder in JMMC Java Build but it is not intended for OImaging development. It will not conflict with your OImaging clone: the clone has priority over the JMMC Java Build one.
- If you wish to push your updates, please use the push request mechanism
- When you pull updates from OImaging repository, don't forget to update JMMC Java Build too (there is a script for updates) in order to keep dependencies synchronized.