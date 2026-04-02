Downsampling is performed using the function `beast_pype.tree_time_scale.temporal_pruning_sampler`. Normalizing the absolute residual from the tree time clock model is used as a method of giving each sample a probability of being removed and a random draw is made.


The normalized absolute residuals are given by:

$$
r_i^{\text{norm}} = \frac{|r_i|}{\sum_{j=1}^n |r_j|}
$$

where $r_i$ is the $i_{th}$ residual and $n$ is the total number of residuals.