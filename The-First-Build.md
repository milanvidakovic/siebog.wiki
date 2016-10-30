<a name="Top"></a>
# Page content
* Introduction
* [Creating servers](#Creating-servers)
* [Fetching the Siebog source](#Fetching-the-Siebog-source)
* [Fixing configuration errors](#Fixing-configuration-errors)

## Introduction
The Siebog project is an Eclipse project. You need to download and unpack the Ecplise. You also need to install the JBoss Tools plugin for the Eclipse. [Here](Developing-Environment) you can find the instructions for Java, Eclipse and Wildfly setup. You also need to fetch the Siebog sources (use git tool, or just download the zip from the main [Siebog@GitHub](https://github.com/gcvt/siebog) page).

Watch the complete video tutorial [here](https://youtu.be/Ap-vbuyeOjc).

<a name="Creating-servers"></a>
## Creating servers 
In order to successfuly build the Siebog project, you need to create the Wildfly Server in the Eclipse. Don't forget to install [JBoss Tools](Developing-Environment#Eclipse) in the Eclipse. Video tutorial is [here](https://youtu.be/6M0t7pSwNzw).

Start the Eclipse, and go to the Window->Preferences->Server->Runtime Environments. Click on the Add button and choose JBoss Community->WildFly 8.x Runtime (not Wildfly 9.x Runtime!):

![New Server Runtime](https://cloud.githubusercontent.com/assets/11877616/10417899/47a82416-704c-11e5-8c0b-b713818079fb.png)

Set the name of the runtime to the "Wildfy 9.x Siebog". Watch out for the **Configuration file** option. Set it to the **standalone-full-ha.xml** value. Also make sure that you select the Java 1.8 from the **Execution environment** combo box. The image below shows the setup:

![Server Configuration](https://cloud.githubusercontent.com/assets/11877616/9530699/bfe50142-4d01-11e5-8bf1-f99ef010e77e.png)

[Top](#Top)

<a name="Fetching-the-Siebog-source"></a>
## Fetching the Siebog source
After setting up the Wildfly server, you need to fetch the siebog source from this github repository. When you fetch it, you will be able to import the following projects:
* siebog - this one is mandatory
* TestAgent - the example of a simple agent deployed in a single EJB project
* dnars - The Distributed Non-Axiomatic Reasoning System (DNARS) project which depends on the siebog project
* dnars-web - The web interface for the dnars project.

[Top](#Top)

<a name="Fixing-configuration-errors"></a>
## Fixing configuration errors
As with all Java EE project in Eclipse, whenever you import some JavaEE project into your workspace, you need to set up couple of things:
* Java Build Path, and within it, the Libraries tab. There you need to set up the JRE System Library, and Wildfly Runtime:

![Java Build Path error](https://cloud.githubusercontent.com/assets/11877616/9530741/f5e9e2f8-4d01-11e5-8cdc-a0724924624c.png)

If you have the error like on the picture above, select the JRE and click on the Edit button.

![Java Build Path Fix](https://cloud.githubusercontent.com/assets/11877616/9530807/53b5e0e4-4d02-11e5-9ba4-dab6ba1db346.png)
* Targeted Runtimes: If you have similar error with the server runtime, then you need to go to the siebog project-> Properties-> Targeted Runtimes. There you need to select your "Wildfy 9.x Siebog" runtime:

![Targeted Runtime](https://cloud.githubusercontent.com/assets/11877616/9530788/3893e61c-4d02-11e5-81dd-624059699d2a.png)

[Top](#Top)
