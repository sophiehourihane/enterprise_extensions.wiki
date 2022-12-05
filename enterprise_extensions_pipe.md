# Welcome to the enterprise_extensions_pipe wiki!


## What is enterprise_pipe 
Enterprise pipe is a way to store configurations for PTA objects and (hopefully) make runs more reproducible.
Then configuration files can be shared between collaborators to keep track of runs

## Using `enterprise_extensions_pipe` 

What you will need before we start is
1) A pickle file containing your pulsars. An example is linked: TODO  
2) A json noise dictionary defining your white noise parameters. One can be obtained here: TODO

### Simplest example: make a `model_2a` config file

The simplest use of `enterprise_pipe` is to simply store configurations for `enterprise_extensions`. The config is very simple, it contains paths to your pickled pulsars, noise dictionary, and the configurations for different models.  

IMPORTANT! This assumes that your enterprise extension function has associated type hints. This is true of (currently 12/05/22) very few functions.

Put this inside of `model_2a.ini`
```ini
[input]
DATA_DIR = /PATH/TO/YOUR/DATA
pulsar_pickle = ${DATA_DIR}/PATH/TO/PICKLE/FILE
noise_dict_json = ${DATA_DIR}/PATH/TO/NOISE/DICT/JSON

[model_2a]
; ---------------------------------- specify module that this function is from
module=enterprise_extensions.models
; ---------------------------------- name of function in module
function=model_2a
; ---------------------------------- Lets the config know that this function returns a PTA object
pta_return=True
tm_marg=False
n_rnfreqs=30
n_gwbfreqs=14
gp_ecorr=True
individual_Tspan_for_red_noise=True
```

Now to create this PTA, we will call with these functions 

```python
from enterprise_extensions.pipe import data_class

params = data_class.RunSettings()
params.update_from_file('model_2a.ini')

# This function creates the PTA object! 
pta = params.create_pta_object_from_signals()

```

