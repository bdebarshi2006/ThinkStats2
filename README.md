ThinkStats2
===========

Text and supporting code for [Think Stats, 2nd Edition](http://greenteapress.com/thinkstats2/index.html)

## Installing the dependencies

Use `environment.yml` with conda:

```bash
conda env create -f environment.yml
```

This fork removed `code/requirements.txt`. It pinned versions from 2015 that have known security advisories (for example numpy 1.11.1), and current versions of numpy, pandas and scipy cannot be installed with its other pins.

Some book code uses functions that newer libraries removed: `scipy.misc.comb`, `np.float` and `np.int`, and `Series.iteritems`. If you get an error from one of these, use `scipy.special.comb`, `float`, `int` and `Series.items` instead.
