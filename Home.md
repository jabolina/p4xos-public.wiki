<h1>Home</h1>
Welcome to the p4xos-public wiki, glad to see you here! In the article <a href="https://www.sigcomm.org/sites/default/files/ccr/papers/2016/April/0000000-0000002.pdf" target="_blank">Paxos Made Switch-y</a> exists an overview of how the project is designed, also an explanation for the Paxos algorithm, the P4 language. Here will be described with more details about the implementation of the algorithm using the P4 language, going along with the explanation found in the chapter 4 of the article.

<h3>P4 Paxos</h3>
<hr>
In the P4 Paxos are implemented all the roles in the Paxos algorithm, the <i>proposers</i>, <i>learners</i>, <i>acceptors</i> and <i>coordinators</i>. While the <i>proposers</i> and <i>learners</i> are implemented in as applications/server and they can be found <a href="https://github.com/jabolina/p4xos-public/tree/master/bmv2/scripts/paxoscore" target="_blank">here</a>, the <i>acceptors</i> and <i>coordinators</i> logic is executed in switches and can be found <a href="https://github.com/jabolina/p4xos-public/tree/master/p4src" target="_blank">here</a>.
<br><br>
In the repository, exists a demo application to be executed, as the implementation itself "just" explain how the switches communications will be handled. The demo application will be used as an example for the explanation of how the communication between the hosts and switches is made. Using Mininet, the architecture used can be found in the file <a href="https://github.com/jabolina/p4xos-public/blob/master/bmv2/topo.py" target="_blank">bmv2/topo.py</a> and is describe in the following pic:
<br><br>
<p align="center">
  <img alt="demo topology" width="460" height="300" src="https://user-images.githubusercontent.com/13581903/52901585-9dbd9100-31ec-11e9-8941-ea9839878c7d.png">
</p>


As pointed above, the proposer and learner are defined in Python, and coordinator and acceptor is written in P4. The algorithm does not need a delivery guarantee, message ordering or duplicate protection, so all messages are sent over UDP to an IP Multicast address. An Paxos instance is initiated when one proposer issues a message to the coordinator, when the message exchange follows as the next picture. The message exchange go from the proposer, to the coordinator, to the acceptors, when the consensus is reached, the learners will replicate the accepted value.

<p align="center">
<img alt="Communication" width="460" height="300" src="https://user-images.githubusercontent.com/13581903/52901944-36561000-31f1-11e9-9542-256c8c6181d5.png">
</p>

<h4>Proposer</h4>
The proposer starts a instance of consensus, it's implemented as an API in Python, having a method called <a href="https://github.com/jabolina/p4xos-public/blob/master/bmv2/scripts/paxoscore/proposer.py#L32" target="_blank">submit</a>, that create a paxos message then send it to the coordinator.

<h4>Coordinator</h4>
As in this example exists only one coordinator, the instance number increases monotonically, thus, ordering the messages. The coordinator will ensure that only one message is submitted to the protocol with the given instance. The coordinator should only receive requests from a proposer and his actions should be:

1. Write the current instance number and an initial round number into the message header
2. Increment the instance number for the next invocation
3. Store the value of the new instance number
4. Broadcast the packet to the acceptors

The implementation can be found <a href="https://github.com/jabolina/p4xos-public/blob/master/p4src/paxos_coordinator.p4" target="_blank">here</a>.

<h4>Acceptor</h4>
The acceptors must maintain and access a history vote, this history ensures that they can not vote for a different value for the given instance, and can tolerate lost and duplicate messages. Acceptors will receive messages 1A in initialization and 2A for vote, for both kind of messages the logic looks similar, changing in which header fields are read and stored, for both kind of requests must have:

1. Read the persisted state
2. Modify the packet headers
3. Update the persisted state
4. Forward the modified packet

The validation for older rounds arriving after a long time is with the persisted state in the register. The implementation can be found <a href="https://github.com/jabolina/p4xos-public/blob/master/p4src/paxos_acceptor.p4" target="_blank">here</a>

<h4>Learner</h4>
The learner will replicate the value for the instance, thus receiving messages 2B. The difference between a switch learner and a traditional learner is that on look for the value on the header while the other look for the value on the payload packet.

