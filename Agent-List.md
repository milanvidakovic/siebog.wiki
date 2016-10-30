<a name="top"></a>
# Page content
* Introduction
* [Server-side agents](#Server-side-agents)
* [Client-side agents](#Client-side-agents)

## Introduction
If you have tried the Siebog before, please don't forget to refresh pages or clear the broser history when you try the newer version. Or, you can use the incognito (ghost) mode. Some browsers can keep old pages in the cache, so you could get inconsistent pages.

This page contains the list of agents with short descriptions and instructions for testing. This list is not final, and will be modified in time.

<a name="Server-side-agents"></a>
## Server-side agents

These are Java (EE)-based agents, executed on the server side of Siebog. You can test them using main application at <http://localhost:8080/siebog>. Often, there is also a main Java class next to each agent, so you can run it directly from the IDE.

### [TestAgent](https://github.com/gcvt/siebog/tree/v1.3.1/TestAgent) ###

This is a simple example of agent which dumps the content of the received message. This is a template for creating new agents. All new agents should be created in separate EJB projects. Please pay attention to the [META-INF/manifest.mf](https://github.com/gcvt/siebog/tree/v1.3.1/TestAgent/src/META-INF/MANIFEST.MF) file, since it contains one line that defines the dependancy on the siebog framework.

**IMPORTANT NOTICE: you must deploy the TestAgent project if you want to test this example!**

### [Ping and Pong](https://github.com/gcvt/siebog/tree/v1.3.1/siebog/test/siebog/agents/test/pingpong)

Demonstrates message exchange between agents. Ping agent is activated when it receives the REQUEST message. The content of that message must be the name of the Pong agent. For example, let the name of the Ping agent be "ping", and the name of the Pong agent be "pong". In that case, the content of the REQUEST message to the Ping must be: `pong`. 

The Ping agent receives the REQUEST message (the content is 'pong'), extracts the content, and uses that content as the name of the Pong agent to be found. Then it sends the REQUEST to the Pong agent. Pong agent receives that message and replies with the INFORM message back to the Ping agent. All the output is on the Wildfly console.

### [Ant Colony Optimization](https://github.com/gcvt/siebog/tree/v1.3.1/siebog/src/siebog/agents/xjaf/aco/tsp)

An agent-based implementation of the Ant Colony Optimization technique for solving the Traveling Salesman Problem. It includes two types of agents: [Ant](https://github.com/gcvt/siebog/tree/v1.3.1/siebog/src/siebog/agents/xjaf/aco/tsp/Ant.java) representing ants, and [Map](https://github.com/gcvt/siebog/tree/v1.3.1/siebog/src/siebog/agents/xjaf/aco/tsp/Map.java) which represents the map they're exploring. 

When you visit the server-side demo on the Siebog examples page (<http://localhost:8080/siebog/#/agent-examples/agent-examples/server>), you will be able to create the Map agent and ten Ant agents. After approximately 5 minutes, the demo will stop with the best route found. You can stop the demo by clicking on the button in the "Stop the search" section.

The implementation is based on the following research paper:

* Ilie, S., Badica, A., and Badica, C. [Distributed agent-based ant colony optimization for solving traveling salesman problem on a partitioned map](http://dl.acm.org/citation.cfm?id=1988716). In Proceedings of the International Conference on Web Intelligence, Mining and Semantics (WIMS '11), Article No. 23, ACM New York, NY, USA, 2011.

The package includes several maps from the [TSPLIB repository](http://comopt.ifi.uni-heidelberg.de/software/TSPLIB95/). 

[Top](#Top)

<a name="Client-side-agents"></a>
## [Client-side agents](https://github.com/gcvt/siebog/tree/v1.3.1/siebog/war/js/agents)
These are JavaScript-based agents, executed on the client side of Siebog. For now, they can be accessed through a simple web page at e.g. <http://localhost:8080/siebog/#/agent-examples/agent-examples/client>.

### [HelloWorld.js](https://github.com/gcvt/siebog/tree/v1.3.1/siebog/war/js/agents/helloWorld.js)

Demonstrates the process of developing client-side Siebog agents. The agent's principal function is `onMessage` which is called for each received (FIPA ACL) message. 

To interact with the client web page, the agent uses its `onStep` function; that is, the agent uses this function to notify the observer of its "computational steps." For more information on writing agent observers and starting client-side Siebog agents, inspect the main [Examples page](https://github.com/gcvt/siebog/tree/v1.3.1/siebog/war/app/components/agent-examples/agent-examples-client/agent-examples-client.html).


### [MobileAgent.js](https://github.com/gcvt/siebog/tree/v1.3.1/siebog/war/js/agents/mobileAgent.js)

Represents a client-side mobile agent that can move to the server and continue its execution there.

Once the agent is started, its `onInit` function is called. The function accepts optional initialization parameters that were specified by the client. Here, the mobile agent simply instructs the framework to move to the server.

Once on the server, the agent's `onArrived` function is called. This function accepts two parameters:

* `host`: name of the machine hosting the agent
* `isServer`: whether the agent is on the server or on the client side of Siebog

Finally, as shown in the agent's source code, the agent can continue to receive messages even after it has moved to the server. Try this:

* Start the server and load open the following web page: <http://localhost:8080/siebog/#/agent-examples/agent-examples/client>
* Click on the `MobileAgent` link. This will start the agent which, in turn, will move to the server.
* Once on the server, the agent prints out the message _I'm at desktop and the number is 42_. Here we see that the agent's internal state (i.e. its `num` property) has been successfully transferred to the server.
* Now, open the [main Siebog page](http://localhost:8080/siebog) which lists server-side agents. On the right side you can select the `MobileAgent` as the `Receiver` and send it a message.
* The agent prints out the message _I'm on the server and I received the following message:_ followed by the JSON-formatted description of the received message.

Concrete details about the server-side support for client-side agents are available in [this package](https://github.com/gcvt/siebog/tree/v1.3.1/siebog/src/siebog/radigost).

### [Remote Communication](https://github.com/gcvt/siebog/tree/v1.3.1/siebog/war/js/agents/remoteAgent.js)

Demonstrates how client-side Siebog agents hosted in heterogeneous devices can communicate with each other. The devices include anything capable of running JavaScript: traditional desktop machines, smartphones, Smart TVs, Raspeberry Pi, etc. 

After [running the Siebog server](https://github.com/gcvt/siebog/wiki/Run-Siebog) you can load the [example web page](https://github.com/gcvt/siebog/tree/v1.3.1/siebog/war/app/components/agent-examples/agent-examples-client/agent-examples-client.html) from any device (e.g. by typing _`http://<server-address>:8080/siebog/#/agent-examples/agent-examples/client`_ in the device's web browser). From there, you can run new client-side agents, list all client-side agents available in the network and send them messages. After receiving a message, the agent will simply output its content on the web page.

One possible practical application for this would be to support the Internet of things. That is, the Siebog would provide an infrastructure for agents that are hosted in different smart devices.

[Top](#Top)