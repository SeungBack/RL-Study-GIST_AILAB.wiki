html header: <script type="text/javascript" src="http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS-MML_HTMLorMML"></script>

# Abstract 

# Introduction

### Online reinforcement learning

- incrementally update parameter of the policy, value or model while observing a stream of experience.
- Ex) discard incoming data with a single update, SARSA, Q-learning
- prob 1) strongly correlated update -> break the i.i.d. assumption of SGD algorithms
- prob 2) rapid forgetting of possibly rare experiences -> It can be useful later on.

### Experience replay
- addresses the above two issues
- store experiences in a replay memory to break the temporal correlations between samples
- mixing more and less recent experience for the updates
- rare experience will be used more than once
- reduce the amount of experience required to learn (computation in memory <-> interaction with the environment)
- DQN use a large sliding window replay memory, sampled from it uniformly at random, and revisited each transition eight times on average 
- liberates agents from processing the transitions in the *exact order* they are experienced

## Prioritized Experience Replay
- RL agent can learn more effectively from some transitions than from others
- prioritizing the experiences based on significance can be more efficient and effective than uniform experience replay
- liberates agent from considering transitions with the same *frequency* that they are experienced
- significance, learning progress of experience is measured by the magnitude of the temporal-difference (TD) error

### Blind Cliff walk
- exemplifies the challenge of exploration when rewards are rare
- the chance that a random sequence of actions will lead to the reward is 2^-n
- good transitions are hidden in a mass of highly redundant failure cases

**baseline: uniform & oracle**
- Q-learning updates on transitions drawn from the same replay memory
- uniform: agent replays tansitions uniformly at random
- oracle: priortize transition by greedily selecting the transitions that maximally reduce the global loss in current state

### Prioritizing with TD-ERROR
- **TD error**: the criterion to measure the importance of each transition
- the amount the RL agent can learn from a transition in its current state (expected learning progress)
- the magnitude of a transition's TD error indicates how 'surprising' or unexpected the transition is
- cf) TD error can be a poor estimate when rewards are noisy

#### greedy TD-error prioritization
- in the replay memory, it stores the *last encountered TD error* along with each *transition*
- replay the transition with the *largest* absolute TD error from the memory
- Q-learning with this transition by updating the weights in proportion to the TD-error
- New transitions arrive without a known TD-error -> assign them a maximal priority to guarantee that all experience is seen at least once.

- prob 1) replay된 transition들의 TD error만 update 됨 
- first visit에서 TD error가 적으면 replay도 적게 됨
- prob 2) sensitive to noise spikes
- prob 3) small subset of the experience에만 집중하여 학습 -> over-fitting에 취약

#### stochastic sampling method






