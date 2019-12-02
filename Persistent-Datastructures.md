# [Lecture](https://www.youtube.com/watch?v=T0yzrZL1py0&list=PLUl4u3cNGP61hsJNdULdudlRL493b-XZf&index=1)

## Topics

* Time travel
  * Persistence:  branching versions
  * Retroactivity: mutable past that affects latest
* Geometry
* Dynamic Optimality
* Memory Hierarchy
* Hashing

### Persistence

* Keep all versions
* Operations are relative to specific version
* Updates return a new version

### Levels of persistence

* **Partial Persistence**
  * Past versions are frozen and can only be queried. 
  * Latest version is mutable. 
  * Linear timeline of versions. (_Easiest to obtain_)
* **Full Persistence**
  * Any version can be updated and a new version is created. 
  * The data structure becomes a tree of versions. Also known as branching universe model. 
  * All version are independent and cannot be merged
* **Confluent persistence**
  * Multiple versions can be combined to create new versions. (_Still an open problem_)
* **Functional persistence**
  * Never modify nodes
  * Only make new nodes