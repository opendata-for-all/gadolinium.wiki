# What is an API

From our point of view, the definition of an API is not the same as OpenAPI Specification one. It is a dynamic entity which, from it's initial state, evolves as the process of testing progresses.  
Its initial state is set when an OpenAPI file, with an OpenAPI Test Configuration 

>To be finish

# What is a Slave

In the Master-Slaves architecture, the Slave is the entity in charge of testing an API from a determined region of the world. The Slave is managed and controlled by the Master, and since they are not continuously connected, it is necessary to define multiple state of a Slave. Also, a Slave is defined by its *execution type* and its *test type*.

Before that, it is important to note that *the Master is the only program interacting with the cloud service provider in order to create, start, stop and delete instances on which runs the Slave*.

Now, back to Slave's definition. 

### Execution type
The execution type defines if the Slave will have to manage itself during all the process of testing the API or not.  
To explain this notion, I'll take an example, remember that Slaves run on cloud service provider servers which is not free, these providers can even bill the number of seconds of usage. If we want to test the uptime of an API every day at 5pm, the Slave will run a test once in the day, and be on standby during 23 hours and 59 seconds. This time will be billed by the provider, so it is necessary to shut down the instance, and restart it at a certain time in order to run the test. In contrary, considering a start-up time of an instance and the Slave is 2 minutes, then checking the uptime of an API every minute will be impossible, the instance needs to stay up and run continuously.

These 2 cases defines 2 different execution type :
* **SlaveHandled** :  The Slave doesn't shut down between each repetition (cf. OpenAPI Extension Proposal). So it manages itself during all the process of testing.
* **MasterHandled** : The Slave is fully controlled by the Master. The Master decides when to turn on the Slave to proceed to a test repetition, and shuts it down after it.

The threshold time of interval between repetitions to change execution type from SlaveHandled to MasterHandled has been set at 10 minutes, which is arbitrary and can be changed in case of cost efficiency need.

### Test type

The test type defines the type of test the Slave will perform and is necessary for the Master to differentiate between a Latency testing Slave and an Uptime testing Slave. The reason is that when a Slave connects to the Master, it identifies itself with the name of a region and the zone, and if a Latency test and an Uptime test are running on the same region and zone, it needs to be differentiated in order to Master send the proper information to the Slave.  
So, there are as many test type as different non-functional properties the tool support testing, which is for now 2 : **Latency** and **Uptime**

### State

The state defines whether a Slave is running the testing process or not. There are 3 different state for a Slave :
 * **Creating** : The instance on cloud service provider's datacenter is being created and starting up, and the Slave, once the boot-up script finished, will _connect to the Master for the first time_.
 * **Testing** : The Slave established a connection with the Master. It is currently running tests on the API. It is not necessarily connected to the Master (see substates for more information).  
 * **Completed** : The Slave finished all its assigned test according to the Test Configuration and is not useful anymore, its instance on the cloud service provider will simply be deleted by the Master.
 
Appart from these, **Disonnected** is the state set when the Slave is disconnected for all possible reasons. For example, the slave is a _MasterHandled_ Slave and is waiting for the next repetition, so it is waiting being off, thus disconnected.
 
#### Substates of 'Testing' state

In the case of a _MasterHandled_ Slave, Master and Slave are not continuously connected, because Slave is often turned off and on during the process of testing. During the 'Testing' it is necessary to add an other level of abstraction whether the Slave is currently off, waiting for the next repetition of test, or it is currently booting up, getting ready for the next repetition, or it is currently running this repetition.  
These are the 3 different 'substates' of 'Testing' state :

* **Waiting** : This substate defines a Slave waiting for its next repetition. It is off, and is waiting for the Master to turn it on again in order to run the next repetition.

* **Booting** : This substate defines a Slave between the moment the Master commanded for its startup, and the moment it connects again to the Master.

* **Recording** : This state defines a Slave that just received the information about the test it is supposed to run and is currently sending records to Master.

In the case of a _SlaveHandled_ Slave, under Testing state, **it is always in  Recording state**

Here is a figure to understand the changes of a Slave state in the case of a _MasterHandled_ and _Latency_ Slave :

![](https://github.com/opendata-for-all/gadolinium/blob/master/documentation/Figure-4-SQSlaveStatesLatencyMasterHandled.svg)

Here is an other figure in case of a _SlaveHandled_ and _Uptime_ Slave : 

![](https://github.com/opendata-for-all/gadolinium/blob/master/documentation/Figure-5-SQSlaveStatesUptimeSlaveHandled.svg)

The upright lines on the right represent the different states of the Slave

# What is an OpenAPI Test Configuration

An OpenAPI Test Configuration refers directly to the OpenAPI Extension proposal. It describes different parameters which will determine the process of testing an API. For this first version, it supports the same two *test types* which are **Latency** and **Uptime**. See the OpenAPI Extension Proposal for more information : 

**_[See the Extension Proposal PDF](https://github.com/opendata-for-all/gadolinium/blob/master/documentation/Extension%20proposal.pdf)_**

