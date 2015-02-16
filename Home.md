[Roadmap](https://github.com/docker/swarm/blob/master/ROADMAP.md)

| Category      | Features            | |
|---------------|---------------------|----|
| Security      | * [x] TLS authentication| |
| Scheduler     | * [ ] Persistent state storage * [ ] Virtual Container ID * [ ] Rebalancing * [x] Affinity constraints & improved constraints expression (==, !=, regular expressions) * [ ] Global scheduling (schedule containers on every node) | Beta |
| Multi-tenancy | [0.1.0](/docker/swarm/wiki/0.1.0-"beta") | Beta |
| API Matching  | [0.0.1](/amylindburg/testing/wiki/0.0.1-"alpha")  | Alpha |
| Extensibility |

####Security
* [x] TLS authentication

####Scheduler
* [ ] Persistent state storage
* [ ] Virtual Container ID
* [ ] Rebalancing
* [x] Affinity constraints & improved constraints expression (==, !=, regular expressions)
* [ ] Global scheduling (schedule containers on every node)

####Multi-tenancy
* [ ] Master election
* [ ] Shared state

####API Matching
* [ ] Bring Swarm API on par with Docker API as much as possible
* [x] Support for `docker attach` (interactive sessions)

####Extensibility
* [ ] Pluggable scheduler
* [ ] Discovery backends
  * [x]    etcd
  * [x]    zookeeper
  * [x]    consul
  * [x]    hub 
  * [x]    file

---

###Releases

| Date        | Milestone           | Description |
|-------------|---------------------|----|
| TBD        | [1.0.0](/docker/swarm/wiki/1.0.0) | Production |
| TBD        | [0.2.0](/docker/swarm/wiki/0.2.0-"beta") | Beta |
| 02/17/2015 | [0.1.0](/docker/swarm/wiki/0.1.0-"beta") | Beta |
| 12/04/2014 | [0.0.1](/amylindburg/testing/wiki/0.0.1-"alpha")  | Alpha |

---

###[Waffle.io](http://waffle.io/docker/swarm)




