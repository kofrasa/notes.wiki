## AWS re:Invent 2018: Close Loops & Opening Minds: How to Take Control of Systems, Big & Small ARC337
Link: https://www.youtube.com/watch?v=O8xLxNje30M

## Patterns
### 1. Checksum all things
- Config validity
### 2. Cryptographic Authentication
- Encrypt and authenticate everything
- Rotate credentials
- Prevent human access to production credentials
- Never allow a non-production control-plane to talk to the production data plane
### 3. Cells, Shells, and Poison Tasters
- Divide control plane into regions, availability zones, cells
- Compartmentalize control plane so that the data plane is insulated from control plane crashes
- Poison tasters: check up front that is a change is safe
### 4. Asynchronous Coupling
- Synchronous systems are very strongly coupled
- A problem in a synchronous downstream dependency has immediate impact on upstream callers
- Retries from upstream callers can all too easily fan-out and amplify problems
- Asynchronous coupling systems tend to be more tolerant
- Can make partial progress even when some components are  unavailable
- Workflow and queues can be tuned to have deterministic retry behaviours
### 5. Closed Feedback Loops
### 6. Small Pushes and Large pulls
- Never connect big fleet to small fleet. This make cold start impossible
### 7. Avoid Cold Starts and Cold Caches
- Caches are bi-modal systems. Super fast when they have entries, and slow when they are empty
- A thundering herd hitting a cold cache can prevent it from ever getting warm
- Retry storms often need to be moderated by throttles
- Work out if you really need a cache at all
- Pre-warm caches before accepting requests
- Consider serving stale entries when backends are unavailable
### 8. Throttles
- Throttles and rate-limits are often needed to moderate problem requestors and to dampen fluctuating systems
- Example: Amazon ELB and Amazon EC2
- Take careful work to ensure throttling does not impact end customer experience
### 9. Deltas
- Keep versions of data
### 10. Modality and Constant Work
- Keep exercising code paths
- Let systems publish key metrics and all important state
- Do not model monitoring in relational database