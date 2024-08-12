Start off by cloning this repo to your local machine (do this wherever you would like the code):

`git clone git@github.com:SAEON/somisana-croco.git`

Then navigate to the root directory of the repo:
`cd somisana-croco`

## Create a new conda environment

The easiest way to include the python functions in your own scripts would be to create a new conda environment called 'somisana\_croco' with all the required dependencies already built in. This can be done using the `environment.yml` file in the root directory of the repo (this will ensure that all the required dependencies are added in one step):
```sh
mamba env create -f environment.yml
```
or use `conda` instead of `mamba` if you haven't moved to mamba yet

Then activate the environment
```sh
conda activate somisana_croco
```

and install the python library so it's available in your environment:
```sh
pip install --no-deps -e .

## Prefer to use your own environment?

If you'd prefer to use your own existing python environment, that's fine too. You just need to make sure you install any dependencies needed by the functions you want to use, and you'll need to do `pip install --no-deps -e .` from the root directory in this repo with your environment activated.

