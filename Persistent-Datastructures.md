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

### Partial Persistence

Any pointer machine DS with `<= p = O(1)` pointers to any node can be made partially persistent with `O(1)` amortized factor overhead with `+ O(1)` change/space.

structure for pointer machine:
```go
// PNode is a persistent node
type PNode struct {
  fields: map[string]*PNode // field name points parent node
  entries: [32]PEntry // some constant number of modifications
}

// PEntry represents persistent modification (version, field, value)
struct PEntry {
  version: int64 // timestamp or tuple with pointer to root node to address root node overflows
  field: string
  value: interface{}
}

```

Proof:
1. Store back pointers for latest version of DS. Takes _"p"_ space
2. Store modifications to fields of DS. Takes _"2p"_ space

Updating datastructure:

```
if node is not full: 
  add new modification
else:
  1. make new node with all modifications applied.
  2. update back pointers of node -> node'
  3. recursively update pointers