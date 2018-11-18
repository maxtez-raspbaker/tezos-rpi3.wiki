(part I)

Here is a little exercise to understand how the baking selection affects the bond requirement over one cycle.

_The question:_ what is the probability that a baker with 100 or 1000 rolls will bake "x" blocks over one cycle?\
_Facts and assumptions:_ the total number of rolls that can be selected for baking is 40000, 1 cycle = 4096 blocks\
_The answer:_ see the plots

with 100 rolls: https://drive.google.com/open?id=1RhAQKxSJwvaD2cBKujsC9__hcI0NwM1L

with 1000 rolls: https://drive.google.com/open?id=1Ox2nsIaubX2xNa666yoHtO3igwV4oD8J

The inset plot shows the probability to bake "x" blocks. For example with 100 rolls the probability to bake exactly 8 blocks in one cycle is ~11% and the required frozen deposit is ~4000 XTZ\
The larger plot shows the cumulative probability for one cycle, for example the probability to bake 8 or less blocks is ~30%, it means that with a deposit of ~4000 XTZ the probability to cover the entire bond is 30%.

Endorsement is not included.

***

(part II)

_The question:_ what is the reward per cycle for a baker that owns 1, 10 or 100 rolls?\
_Facts and assumptions:_ the total number of rolls that can be selected for baking is 40000, 1 cycle = 4096 blocks, 1 yr = 128 cycles, reward = 16 XTZ per block\
_The answer:_ see the plot

https://drive.google.com/file/d/1oKh_i0XcVLG9Ur-Xv6h8YQ4I6nJCm_gB

The plot shows different panels for a baker with 1, 10 ,100 rolls. For each case two panels are included. The first panel is the reward per cycle according to a random sampling. The second panels shows the average reward from cycle zero up to the selected cycle. The black horizontal line is the ideal average over a large number of cycles.

Endorsement is not included.

***

(part III)

_The question:_ would the reward in % of the # of a baker's rolls be the same for small and big xtz holders?

The following is the setup and the assumptions of the model to find out the answer.

setup:
- initial tot# rolls = 40000
- initial baker# rolls = 1,10,100,1000,10000
- reward = 16 xtz per block,
- 4096 blocks per cycle,
- tot# cycles=20, 200, 2000
- results are average of 20000 simulations going from cycle 1 to tot# cycle

assumptions:
- no endorsement rewards
- no increase of the tot# rolls except from the cycle by cycle rewards
- our baker's reward is not delegated elsewhere but it is kept until it forms a new roll
- all rewards are available immediately at the next cycle
- 3 end-member scenarios:     
a): rewards from all bakers contribute to increase the tot# rolls every cycle      
b): only rewards from our baker contribute to increase the tot# rolls every cycle      
c): rewards from all bakers except our baker contribute to increase the tot# rolls every cycle

A summary plot can be found [here](https://drive.google.com/file/d/1KeMD_mF9fW2o4_p2x3zuEzhKM6nY_iOy/view)     
The plot only includes the end-member scenario a): all rewards going into the tot_# of rolls, the others are more or less similar. Since the selection of the baking rolls is random, the outcome should be a probability distribution. But to make the story simpler, the plot shows only the average outcome from 20000 simulations.

The baker keeps piling up the rewards until a new roll is formed, only then, the baker's # of rolls is increased.
I think this is the critical assumption that make the plot for small bakers diverge on the long run.
Adding the endorsements probably won't change the overall picture but the divergence may happen earlier.


