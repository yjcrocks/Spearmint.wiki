# Installation

## Prerequisite

* Python with numpy, scipy, pymongo
* HTCondor
* MongoDB Instance

## Install Spearmint

```sh
git clone https://github.com/yjcrocks/Spearmint.git
cd Spearmint
pip install -e .
```

# Usage

Codes used in the following explanation can be found in `./examples/condor/`.

## Setting up your experiment

1. Create python script with a target function.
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

Make an empty directory.
This folder will work as a spearmint environment containing inputs and outputs.

Our objective function is `branin` function, which gets `x` and `y` as inputs
and results in a float value.
Here, we've written a sample code depicting the process.
Anything printed here will end up in the output directory.

```python
def branin(x, y):
  result = np.square(y - (5.1/(4*np.square(math.pi)))*np.square(x) + 
       (5/math.pi)*x - 6) + 10*(1-(1./(8*math.pi)))*np.cos(x) + 10
  result = float(result)

  print 'Result = %f' % result
  return {'branin' : result}
```

There are no constraints on the form of this function.
In case of an ML optimization, inputs would be hyperparameters 
and the return value would be a validation error.

Now we should write `main` function to give a proper interface to the spearmint.

```python
def main(job_id, params):
  print 'Anything printed here will end up in the output directory for job #%d' % job_id
  print params
  return branin(params['x'], params['y'])
```

The `main` function has `job_id` and `params` as a parameter, and should return a dictionary
containing the result.

## Setup configuration file

TODO

## Customize submit file

TODO

## Run with spearmint

TODO

## Examine the results

TODO