<a name="Top"></a>
# Page content
* [Creating server-side agents](#Server-side)
* [Creating client-side agents](#Client-side)

<a name="Server-side"></a>
## Server-side agents
Each agent is an EJB component. The remote interface it implemets must be `siebog.agents.Agent`. Agent also needs to extend the `siebog.agents.XjafAgent` class. That way, the agent can be registered in the framework (by implementing the `Agent `interface), and can interact with the framework (for example, to be able to send or receive messages) by extending the `XjafAgent` class.

The complete listing of an agent might look like this one:

```java
package agent;
import javax.ejb.Remote;
import javax.ejb.Stateless;
import siebog.agents.Agent;
import siebog.agents.XjafAgent;
import siebog.interaction.ACLMessage;
@Stateless
@Remote(Agent.class)
public class TestAgent extends XjafAgent {
	private static final long serialVersionUID = 3578264688316829461L;
	@Override
	protected void onMessage(ACLMessage msg) {
		System.out.println("Message to TestAgent: " + msg);
		System.out.println("Message content: " + msg.content);
	}
}
```

One or more agents will be deployed as a common EJB project (in a form of JAR file). To link this project with the Siebog middlesare project, just one line must be put in the META-INF/manifest.mf file:

`Dependencies: deployment.siebog.war`

The complete manifest file might look like this one:

```ini
Manifest-Version: 1.0
Class-Path: 
Dependencies: deployment.siebog.war
```

Look at the [TestAgent project](https://github.com/gcvt/siebog/tree/v1.3.1/TestAgent) project.

[Top](#Top)

<a name="Client-side"></a>
## Client-side agents
Client-side agents are written in JavaScript. In the agent source, you need to import the "agent.js" script:

```javascript
importScripts("agent.js");
```

Then you need to create the constructor:

```javascript
function HelloWorld() {
};
```

The agent inherits the base "Agent" prototype:

```javascript
HelloWorld.prototype = new Agent();
```

To receive a message, just make the `onMessage` callback:

```javascript
HelloWorld.prototype.onMessage = function(msg) {
	this.onStep("Hello from " + this.aid.str + "!");
};
```

To start the agent, invoke the `setAgentInstance` function:

```javascript
setAgentInstance(new HelloWorld());
```

The whole code might look like this:

```javascript
importScripts("agent.js");

function HelloWorld() {
};

HelloWorld.prototype = new Agent();

HelloWorld.prototype.onMessage = function(msg) {
	this.onStep("Hello from " + this.aid.str + "!");
};

setAgentInstance(new HelloWorld());
```

[Top](#Top)
