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

1. Create a callable objective function. i.e. `./examples/condor/branin.py`
1. Create a config file.

## Running spearmint

1. Start up a MongoDB daemon instance
1. Run spearmint: `python main.py \</path/to/experiment/directory\>`

## Looking at the result

Spearmint does not support extra utility for result examination.

You may
* examine the terminal stdout and stderr,
* or directly load result from database