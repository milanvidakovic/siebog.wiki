<a name="top"></a>
# Welcome to the Siebog wiki!

Welcome to the Siebog wiki pages. If you have tried the Siebog before, please don't forget to refresh pages and clear the broser history when you try the newer version. Some browsers can keep old pages in the cache, so you could get inconsistent pages.

Siebog is an Enterprise-Scale Multiagent Middleware. It consists of the following main modules:

* Extensible Java EE-based Agent Framework (XJAF): Built using Java EE technologies, XJAF operates on top of computer clusters, offering automatic agent load-balancing, state-replication, and fault-tolerance.
* Radigost: Purely web-based multiagent platform, built using JavaScript and HTML5-related standards. Radigost agents are executed inside web browsers and can be used in a wide variety of hardware and software platforms, including personal computers, smartphones and tablets, Smart TVs, etc.
* Jason interpreter, Enterprise Edition (Jason EE): A port of the popular Jason interpreter to Java EE (i.e. using XJAF as the underlying infrastructure).
* Distributed Non-Axiomatic Reasoning System (DNARS): An advanced reasoning system based on the Non-Axiomatic Logic (NAL) formalism.

The main motivation to create this system is that it achieves better performances and uses more advanced technology than other agent middlewares. For example, to achieve load-balancing and fault-tolerance, we use industrial solutions, instead of proprietary solutions. This gives us the possibility of running twice more agents on the same number of machines compared to other agent frameworks. Also, we have introduced JavaScript-based agents that work in browsers, can communicate with server-based agents, and can migrate to the server, if needed. Those JavaScript agents can execute tasks in almost the same amount of time compared to the server-based agents.

[Top](#Top)

## The structure of the Siebog Wiki pages
We have created several wiki pages to cover:
* download and installation of the [Java JDK 1.8](Developing-Environment#Java-jdk),
* download and unpacking of the [Siebog binaries](Run-Siebog#Binaries); siebog binaries are: JBoss Wildfly + Siebog code + examples,
* [running the agents from the Siebog web application](Agent-Management)
* [the description of the selected agents](Agent-List),
* download, unpacking of the [Eclipse](Developing-Environment#Eclipse),
* configuring of the Eclipse, importing the Siebog project into the Eclipse and running; all of these are [here](The-First-Build),
* how to create [server-side](How-to-Create-Agents#Server-side) and [client-side agents](How-to-Create-Agents#Client-side).

## Working with the Siebog multiagent middleware
You need the Java 1.8 SDK installed on your computer. You also need the JBoss Wildfly application server to host the Siebog. Don't download the Wildfly from the JBoss site - download it from the [releases page](https://github.com/gcvt/siebog/releases) of this project. This version has all the examples together with the Siebog.

If you just want to run the Siebog with built-in examples, please follow [these instructions](Run-Siebog).

If you want to start the Siebog from the Eclipse and write your own agents, please follow [these intructions](The-First-Build).

[Top](#Top)

## Tutorials
* [Developing environment](Developing-Environment)
* [The first build](The-First-Build)
* [How to create Java agents](How-To-Create-Agents)
* Video tutorial for Java and Eclipse download and installation is [here](https://youtu.be/FWu8S91yC20)
* Video tutorial about starting Siebog from the command line is [here](https://youtu.be/9dGx2pZyS74)
* Video tutorial about working with the Siebog source (and Eclipse) is [here](https://youtu.be/Ap-vbuyeOjc)
* Video tutorial about installation of JBoss Tools in Eclipse is [here](https://youtu.be/6M0t7pSwNzw).

[Top](#Top)

## Important pages
* [Run siebog from console/shell](Run-Siebog) -  how to run the siebog framework without Eclipse
* [Agent Management](Agent-Management) - how to create an agent and how to send the message to it using the web application
* [Agent List](Agent-List) - the list of agents with the short description. This list will grow in time.

[Top](#Top)
