Welcome to the p4xos-public wiki, glad to see you here! In the article [Paxos Made Switch-y](https://www.sigcomm.org/sites/default/files/ccr/papers/2016/April/0000000-0000002.pdf)exists an overview of how the project is designed, also an explanation for the Paxos algorithm, the P4 language. Here will be described with more details about the implementation of the algorithm using the P4 language, going along with the explanation found in the chapter 4 of the article.

### P4 Paxos ###
In the P4 Paxos are implemented all the roles in the Paxos algorithm, the _proposers_, _learners_, _acceptors_ and _coordinators_. While the _proposers_ and _learners_ are implemented in as applications/server and they can be found [here](https://github.com/jabolina/p4xos-public/tree/master/bmv2/scripts/paxoscore), the _acceptors_ and _coordinators_ logic is executed in switches and can be found [here](https://github.com/jabolina/p4xos-public/tree/master/p4src).

In the repository, exists a demo application to be executed, as the implementation itself "just" explain how the switches communications will be handled. The demo application will be used as an example for the explanation of how the communication between the hosts and switches is made. Using mininet, the architecture used can be found in the file [bmv2/topo.py](https://github.com/jabolina/p4xos-public/blob/master/bmv2/topo.py)

