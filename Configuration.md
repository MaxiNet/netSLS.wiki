This page describes some of the configuration options of netSLS in more detail.

It is possible to run netSLS on hosts separate from the MaxiNet hosts, thus enabling easier
development and better load balancing. Especially SLS may run on a different host than the Network
Emulator.

# SLS
All SLS related configuration files are stored under _sls/hadoop/etc/hadoop_. The following
subsections provide an overview of the parameters most interesting for users of netSLS.

## sls-runner.xml
* **Simulation**
  * yarn.sls.runner.pool.size [Default: 100]  
    _Number of threads for simulating nodes and Application Masters. Note that this parameter does
    not affect the size of simulation scenarios, but merely the degree of parallelism of the
    simulation._
* **Nodes configuration**  
  This sections configures the resources available on every node. This, in combination with the
  containers configuration, has direct impact on the number of parallel Hadoop tasks run on every
  simulated node.
  * yarn.sls.nm.memory.mb [Default: 10240]  
    _Memory size of the simulated nodes._
  * yarn.sls.nm.vcores [Default: 10]  
    _Number of CPU cores ot the simulated nodes._
* **Containers configuration**  
  A container is the minimum unit of allocation in Hadoop. An Application Master requests containers
  on the nodes to perform computations.
  * yarn.sls.container.memory.mb [Default: 1024]  
    _Memory size of one container._
  * yarn.sls.container.vcores [Default: 1]  
    _Number of CPU cores in one container._
* **Network Emulator configuration**
  * yarn.sls.networkemulator.enabled [Default: true]  
    _Enables or disables the network emulator. If disabled netSLS does no network emulation at all,
    thus behaving like plain SLS._
  * yarn.sls.networkemulator.zmq.url [Default: tcp://localhost:5500]  
    _URL of the zmq publisher. The host should be the same as in the RPC url.  The port depends on
    the configuration of netSLS._
  * yarn.sls.networkemulator.rpc.url [Default: http://localhost:5501]  
    _URL of the netSLS RPC server. The host should be the same as in the ZMQ url. The port depends
    on the configuration of netSLS._

## yarn-site.xml
  * yarn.resourcemanager.scheduler.class [Default: org.apache.hadoop.yarn.server.resourcemanager.scheduler.fair.FairScheduler]  
    _Select the job scheduler used by SLS._

## fair-scheduler.xml, capacity-scheduler.xml
  These files are used to configure the different job schedulers. Read the documentation on [fair
  scheduler](https://hadoop.apache.org/docs/r2.5.2/hadoop-yarn/hadoop-yarn-site/FairScheduler.html)
  and [capacity
  scheduler](https://hadoop.apache.org/docs/r2.5.2/hadoop-yarn/hadoop-yarn-site/CapacityScheduler.html)
  for details.

# Network Emulator
The host running the Network Emulator has three parts the need to be configured appropriately.

## network_emulator.cfg
This file configures the Network Emulator application itself. The default configuration and
parameter documentation can be found in the file _network_emulator/network_emulator.cfg_. If there
are no port conflicts on your system, the should be no need to modify this file.  
**Ensure that the PublisherPort(5500) and RPCServerPort(5501) are matching the ports used in the
sls-runner.xml**

## MaxiNet Access
The Network Emulator is a MaxiNet application and therefore requires the configuration of the
MaxiNet cluster. Copy the MaxiNet.cfg file from any of the MaxiNet hosts (_/etc/MaxiNet.cfg_) to
_network_emulator/MaxiNet.cfg_.

## SSH
The Network Emulator needs to run commands on all MaxiNet workers to track the progress of
transmissions. Therefore it requires password-less access to all MaxiNet workers.  
For every worker place the following entry in _~/.ssh/config_ (substitute _worker_hostname_, 
_maxinet_user_ and _a.b.c.d_ appropriately).
```
Host worker_hostname
  User maxinet_user
  HostName a.b.c.d
```
After that copy the ssh key to every MaxiNet worker:
```
ssh-copy-id worker_hostname
```
