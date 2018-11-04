# Abstract 

# Introduction

#### Online reinforcement learning

- incrementally update parameter of the policy, value or model while observing a stream of experience.
- Ex) discard incoming data with a single update
- prob 1) strongly correlated update -> break the i.i.d. assumption of SGD algorithms
- prob 2) rapid forgetting of possibly rare experiences -> It can be useful later on.

#### Experience replay
- addresses the above two issues
- store experiences in a replay memory to break the temporal correlations between samples
- mixing more and less recent experience for the updates
- rare experience will be used more than once
- reduce the amount of experience required to learn (computation in memory <-> interaction with the environment)
- DQN use a large sliding window replay memory, sampled from it uniformly at random, and revisited each transition eight times on average 
- liberates agents from processing the transitions in the *exact order* they are experienced

### Prioritized Experience Replay
- RL agent can learn more effectively from some transitions than from others
- prioritizing the experiences based on significance can be more efficient and effective than uniform experience replay
- liberates agent from considering transitions with the same *frequency* that they are experienced
- significance, learning progress of experience is measured by the magnitude of the temporal-difference (TD) error

