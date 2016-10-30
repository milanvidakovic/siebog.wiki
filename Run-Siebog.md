<a name="Top"></a>
# Page content
* [Running the Siebog in a single node](#Single)
* [Running the Siebog in a cluster](#Cluster)

## Introduction
If you have tried the Siebog before, please don't forget to refresh pages or clear the broser history when you try the newer version. Or, you can use the incognito (ghost) mode. Some browsers can keep old pages in the cache, so you could get inconsistent pages.

If you just want to start the Siebog, without any development framework (like Eclipse), you need to download and install Java JDK and Siebog binaries first.

You can run the Siebog as a single node, or as a part of a cluster. The difference is in the nature of the cluster. If you create a cluster of Siebog instances, you will have the possibility of running multiple agents, distributed over the cluster. 

### Java JDK
Download the latest Java 1.8 JDK and install it. Currently, the download link is [this](http://www.oracle.com/technetwork/java/javase/downloads/index.html). If you have 64-bit operating system, then you should download and install the 64-bit version of Java JDK.

There is a video tutorial for Java download and installation. You can watch it [here](https://youtu.be/FWu8S91yC20).

<a name="Binaries"></a>
### Siebog binaries
Go to the [Releases page](https://github.com/gcvt/siebog/releases) and download the binaries zip archive. Unpack the archive. Siebog binaries archive include: JBoss WildFly application server, siebog.war (Siebog multiagent middleware), and examples.

<a name="Single"></a>
## Starting the Siebog in a single node
Start your command line or shell, go to the `siebog` folder (the place where you have extracted Siebog binaries) and type: 

* `siebog.bat` on Windows, or
* `./siebog.sh` on Linux (make sure the file is executable).

These commands will start the Siebog framework. More concretely, they will start the Wildfly server, and deploy the `siebog.war` web application. Siebog is ready once you see the following message: `INFO: Siebog node ready.`

After that, go to the: [http://localhost:8080/siebog](http://localhost:8080/siebog), and the main Siebog page will appear. This page is used to list available agents, start the selected agent and send the message to an agent. More details about the agent management can be found [here](Agent-Management).

Watch the tutorial about starting Siebog from the command line [here](https://youtu.be/9dGx2pZyS74).

[Top](#Top)

<a name="Cluster"></a>
## Running the siebog in a cluster

By default, the Siebog is started as a single master node on localhost. This behavior can be changed using the program argument "--node":

If the node is master, use `--node=address`, where `address` is the node's network address.
Otherwise, use `--node=name@address-master_address`, where `name` is the cluster-wide unique name of the slave node, `address` is its network address, and `master_address` is the network address of a running master node.

Example:

If you run the master node at 192.168.1.101, then you should type:

`sebog.bat "--node=192.168.1.101"`

If you run the slave node at 192.168.1.110, you should type:

`siebog.bat "--node=slave1@192.168.1.110-192.168.1.101"`

[Top](#Top)