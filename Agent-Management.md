<a name="Top"></a>
# Page content
* Introduction
* [Start the agent](#Start-the-agent)
* [Sending the message to the agent](#Send-the-message)

## Introduction
If you have tried the Siebog before, please don't forget to refresh pages and clear the broser history when you try the newer version. Some browsers can keep old pages in the cache, so you could get inconsistent pages.

The Siebog web application has the AgentRunner page which holds the list of all available agents. This is just a list of agents which can be started. To start the agent, you need to click on that agent and to fill in the name of it.

This [wiki page](Agent-List) contains the list of selected agents with short descritpions and instructions for testing.

<a name="Start-the-agent"></a>
## Start the agent
Agents listed in the left-side list are just available agents. They are not started yet. To start the agent, you must click on the agent in the list and the "Start new agent" dialog will appear:

![Start new agent dialog](https://cloud.githubusercontent.com/assets/11877616/9530959/4ce5e678-4d03-11e5-9474-f22684c2c813.png)

Enter the instance name of the agent and it will be started. Started means that the Siebog will create an instance of the selected agent and will assign the instance name to it. After that, the agent is ready to receive messages.

[Top](#Top)

<a name="Send-the-message"></a>
## Sending the message to the agent
The right-side panel on the AgentRunner page is used to send messages to the selected agent. Just choose the type of the performative, select the receiver, fill in the content field and click on the "Send ACL message" button. All other fields may be left blank, or unselected (depending on the receiving agent):

![Send message to the selected agent](https://cloud.githubusercontent.com/assets/11877616/9531028/ca5a2984-4d03-11e5-8c36-adc7de6dfc13.png)

Look at the server console. For example, the TestAgent example just dumps the content of the received message to the console:
<pre>
21:40:02,339 INFO  [siebog.agents.AgentManagerBean] (default task-51) Agent test@xjaf started.
21:40:14,898 INFO  [stdout] (Thread-15 (HornetQ-client-global-threads-346360987)) 2Message to TestAgent: {"performative":"REQUEST","receivers":["{\"agClass\":\"TestAgent$TestAgent\",\"str\":\"test@xjaf\",\"name\":\"test\",\"host\":\"xjaf\"}"],"replyBy":0,"content":"Hello World!"}
21:40:14,899 INFO  [stdout] (Thread-15 (HornetQ-client-global-threads-346360987)) 2Message content: Hello World!
</pre>

[Top](#Top)

