> Companion slide: http://slides.com/yjc/hello-spearmint/fullscreen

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

Next step is to build a configuration file named `config.json`.
As the file name suggests, it should be written in JSON format.
The following is the example of the typical configuration file.

```json
{
    "language"        : "PYTHON",
    "experiment-name" : "branin-distributed-example",
    "polling-time"    : 1,
    "resources" : {
        "my-machine" : {
            "scheduler"         : "local",
            "max-concurrent"    : 1,
            "max-finished-jobs" : 10
        },
        "cluster" : {
            "scheduler"         : "Condor",
            "max-concurrent"    : 20,
            "max-finished-jobs" : 50
        }
    },
    "tasks": {
        "branin" : {
            "type"       : "OBJECTIVE",
            "likelihood" : "NOISELESS",
            "main-file"  : "branin",
            "resources"  : ["my-machine", "cluster"]
        }
    },
    "variables": {
        "x" : {
            "type" : "FLOAT",
            "size" : 1,
            "min"  : -5,
            "max"  : 10
        },
        "y" : {
            "type" : "FLOAT",
            "size" : 1,
            "min"  : 0,
            "max"  : 15
        }
    }
}
```

The brief explanation on each slot is as follows:

1. **language**: Just use the "PYTHON". Other languages are all borken.
1. **experiment-name**: Write the unique name that can be differed from other experiment
1. **polling-time**: The frequency of spearmint checking whether job is over.
1. **resources**: Resources a spearmint can use to run a job
 * Each resource consists of name, scheduler, max-concurrent, max-finished-jobs. The only variables you will use for scheduler are `Condor` and `local`. It's case-sensitive, so be careful when writing.
1. **tasks**: It defines the algorithm a spearmint will use for optimization. Follow the provided format.
1. **variables**: Here, we put types and constraints for each hyperparameter.

## Run and Customize a submit file

Now you are ready to run the job. Try it!

```sh
python SPEARMINT_DIR/spearmint/main.py EXPERIMENT_DIR
```

When you run the job, you can see `experiment-name.sub.template` being created.
This file is a template for the actual condor submit files that spearmint will use.
Most of them are okay to use as they are but take a look at `request_cpu`, `request_memory`
since these values are crucial when Condor assigning jobs to matching machines.

## Examine the results

Spearmint does not provide a specific tool to examine the result.
Usually, `stdout` and `stderr` which is a typical terminal output of program would work as a single monitoring channel for how well spearmint is finding the global minimum.

You can code your own program to view the result. All the information are saved in MongoDB, and you can fetch data from it.