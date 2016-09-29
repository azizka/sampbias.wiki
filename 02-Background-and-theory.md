#Background on biased sampling

Anyone with experience of logging species in nature - birders, conservation biologists, botanists, outdoor enthusiasts - immediately understands that we only have a fragmentary understanding of where species occur. Despite the great combined efforts from thousands of people over hundreds of years, for the majority of species on the planet we still lack a basic understanding of their precise distribution. One of the main causes for this is the fact that human observations are spatially biased, rather than randomly distributed over space. In practice, this means that most species observations (occurrence points) are made in or near cities, along roads and rivers, and near other human settlements (such as airports). Less observations come from the middle of a tropical rainforest or from a mountain top.   

While it is unrealistic to expect that spatial biases in biodiversity data will ever disappear, it is crucial that *researchers realise the intrinsic biases associated with the biodiversity data they are dealing with*. This is in turn the first step towards estimating to which extent these biases may affect their analyses, results and conclusions drawn from such data. 

#General concept
The idea of comparing species distribution to random sampling

#Distance calculation and statistical distributions

# Quantifying sampling bias using maximum likelihood

Under the assumption that organisms exist across the entire area of interest, we can expect the number of sampled occurrences to be distributed uniformly in space (even though, of course, the density of individuals and the species composition may be heterogeneous).  With Sampbias we assess if a set of occurrences significantly departs from a null uniform distribution and whether these discrepancies between expected and observed distributions can be explained by distance from factors that potentially bias their sampling probability (e.g. distance from cities or roads). 

Given the placement of a particular bias sources in the area of interest and assuming a uniform distribution of samples, the probability of a sampled occurrence located at a distance `x` from the closest bias source is a function of the amount of available area at that distance.
That is, the larger the area located at distance `x` from a bias source the more samples we expect.
For simplicity we discretize the area of interest in a number of grid cells and indicate with `f(x)` the function describing the number of available grid cells at any distance `x`, for `0 < x < max(x)`, where `max(x)` is the maximum observed distance from a bias source. The function `f(x)` is therefore calculated based on the distances of each grid cell from its closest bias source. 


The distribution of samples, in the absence of bias, should therefore represent a random sample from `f(x)` and reflect its shape, i.e. `d ~ f(x)` (see Fig. XXa **samp_bias_in_theory.pdf**).
However, in the presence of a bias, we expect the probability of finding occurrences to decrease with increasing distance from a bias source. This in turn will alter the resulting distribution of samples that no longer match the expected distribution. Here, we model the effect of sampling bias by assuming that the probability of sampling an occurrence decreases exponentially with increasing distance, following the function `b(x,l) = l exp(-lx)`, where `l` is the rate parameter. Under these assumption the expected distribution of samples is given by `g(x,l) ∝ f(x) b(x,l)`. 

The rate parameter `l` describes the strength of the bias effect. When  `l` is large the expected probability of sampling occurrences decreases very quickly as you move away from a bias source. In contrast, when the `l` parameter is small, the resulting exponential distribution effectively becomes more and more similar to a uniform distribution, indicating that increasing distance from e.g. a city does not affect the sampling probability.
We treat `l` as an unknown variable and estimate it using maximum likelihood from the data based on the probability density function described by `g(x,l)`. This essentially means finding the value of `l` that best explains any discrepancies between the expected distribution (`f(x)`) and the observed occurrences.

