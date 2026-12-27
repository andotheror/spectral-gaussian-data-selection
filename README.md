# The Spectral Frontier of Gaussian Data Selection: When Does a Larger Pool Improve Regression?

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/spectral-gaussian-data-selection.html) | [DOI](https://doi.org/10.5281/zenodo.25678314)

When does selecting which Gaussian feature vectors to label improve linear regression over random sampling?

Consider n labels from a pool of m independent standard Gaussian vectors in dimension d, with n/d approaching γ ≥ 1. If log m grows sublinearly in d, optimal selection has the same leading prediction risk as random sampling. When γ > 1 and log(m/n) diverges in this regime, the first improvement is asymptotically γ/(γ−1) times the improvement from choosing the longest vectors. Exponentially large pools change the leading risk and can yield well-conditioned square designs. The proof characterizes attainable spectra through the probability of rare Wishart matrices while accounting for overlap among subsets.

Keywords: data selection, active linear regression, experimental design, random matrices, Wishart distribution, large deviations

[Supplementary material](supplement.zip)
