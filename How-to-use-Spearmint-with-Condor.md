# Installation

## Prerequisite

* Python with numpy, scipy, pymongo
* HTCondor
* MongoDB Instance

## Install Spearmint

```sh
git clone https://github.com/yjchang27/Spearmint.git
cd Spearmint
pip install -e .
```

# Usage

Codes used in the following explanation can be found in `./examples/condor/`.

## Setting up your experiment

1. Create a callable objective function.
1. Create a config file.
1. Do a dry-run to get a `expr_name.sub.template`.
1. Customize as you want.

## Running spearmint

1. Start up a MongoDB daemon instance
1. Run spearmint: `python main.py \</path/to/experiment/directory\>`

## Looking at the result

Spearmint does not support extra utility for result examination.

You may
* examine the terminal stdout and stderr,
* or directly load result from database.

# Example: branin function

![Branin function graph](http://www.sfu.ca/~ssurjano/branin.png)

![Branin function equation](http://www.sfu.ca/~ssurjano/branin2.png)

Branin function is one of the standard function to test optimization performance. The recommended values of a, b, c, r, s and t are: a = 1, b = 5.1 ⁄ (4π<sup>2</sup>), c = 5 ⁄ π, r = 6, s = 10 and t = 1 ⁄ (8π).

Branin function has three global minima:

![Branin function minimums](http://www.sfu.ca/~ssurjano/branin3.png)

(reference: <http://www.sfu.ca/~ssurjano/branin.html>)

## Creating target function

TODO

## Setup configuration file

TODO

## Customize submit file

TODO

## Run with spearmint

TODO

## Examine the results

TODO