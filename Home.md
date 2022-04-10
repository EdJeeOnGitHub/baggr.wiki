Welcome to the baggr wiki!

# Ed Notes

- `outcome = ` now accepts a vector argument for left and right censoring of survival models. Consequently, `outcome[1]` is used throughout 
original code to ensure compatibility with single length `outcome` arguments used elsewhere.
- `censoring` is hardcoded to be supplied by data - wasn't sure if/where we wanted to add another argument for this.
- Which brings me to wider question of do we want to assume censoring will always be present in survival models
- Currently, only implemented full micro data survival models.
- I'm not sure I'm extracting the right variances in the treatment effects extraction. (`pooling_metrics.R` for instance).
- I haven't dug into the `auto_prior.R` code and I just added `"survival"` to either the logit or mutau if statements everywhere wherever it made the most sense to me. 
- loo-cv and generated quantities completely unimplemented.
- `ppd = TRUE` unimplemented.