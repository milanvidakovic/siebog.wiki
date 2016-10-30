<a name="Top"></a>
# Page content
* Introduction
* [Java JDK](#Java-jdk)
* [Eclipse](#Eclipse)
 * [JBoss Tools](#JBT)
* [WildFly](#Wildfly)

## Introduction
To develop agents using Siebog, you need Java 1.8 JDK, Eclipse (the latest edition) and JBoss Widlfly downloaded from [here](http://perun.pmf.uns.ac.rs/xjaf/dist/siebog.zip). You must use the Wildfly from our download link, not the one from the JBoss site, since the former is configured for the cluster operations.

<a name="Java-jdk"></a>
## Java JDK
Download the latest Java 1.8 JDK and install it. Currently, the download link is [this](http://www.oracle.com/technetwork/java/javase/downloads/index.html). If you have 64-bit operating system, then you should download and install the 64-bit version of Java JDK.

There is a video tutorial for Java and Eclipse download and installation. You can watch it [here](https://youtu.be/FWu8S91yC20)

[Top](#Top)

<a name="Eclipse"></a>
## Eclipse
Download the **Mars.1** version of the Eclipse IDE for Java EE developers from the [download page](http://www.eclipse.org/downloads/). If you have 64-bit version of your Java SDK, then you should download and install the 64-bit version of Eclipse.

Watch the video tutorial [here](https://youtu.be/Ap-vbuyeOjc).

<a name="JBT"></a>
### JBoss Tools
Eclipse needs the **JBoss tools** plugin in order to work with the Wildfly. You can install JBoss Tools using the Eclipse Marketplace. Just select the "Eclipse Marketplace..." option from the **Help** menu, and enter "JBoss Tools" in the search field. When you click on the **Go** button, you will spot the JBoss tools in the results list. Click on the Install button and that's it.

Watch the video tutorial [here](https://youtu.be/6M0t7pSwNzw).

![JBoss Tools](https://cloud.githubusercontent.com/assets/11877616/9526047/79b13174-4ce7-11e5-89db-1ee24127d445.png)

[Top](#Top)

<a name="Wildfly"></a>
## JBoss Wildfly
Download the JBoss Wildfly from [here](http://perun.pmf.uns.ac.rs/xjaf/dist/siebog.zip). You must use the Wildfly from our download link, not the one from the JBoss site, since the former is configured for the cluster operations.

The folder structure will be the following:
`siebog/wildfly9.x`

To run the siebog directly from the command line, or shell, without Eclipse, follow the instructions [here](Run-Siebog).

[Top](#Top)
