# What is enterprise_pipe 
Enterprise pipe is a way to store configurations for PTA objects and (hopefully) make runs more reproducible.
Then configuration files can be shared between collaborators to keep track of runs

Shouldn't our config files be just as flexible as enterprise is? 

# Using `enterprise_extensions_pipe` 

What you will need before we start is
1) A pickle file containing your pulsars. An example is linked: TODO  
2) A json noise dictionary defining your white noise parameters. One can be obtained here: TODO

## `model_2a` config file 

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

### Test yourself: Make a `model_3a` config file and compare the likelihood value to those from `xxx`


## Add a continuous wave to a `model_2a` PTA

The beauty of `enterprise_pipe` is that it is easy to add different models together 
WARNING: There is currently (12/05/22) a caveat that all pulsars will have the same model applied to them

We are going to start with the same `model_2a` [config](#model_2a-config-file) that we had before but we are going to add on a `CWSignal`. 

Those familiar with enterprise will recognize a few issues: 
1. Adding a CW to requires multiple calls to functions throughout enterprise that we have not yet imported 
2. Those aforementioned functions do not have type hints 

We'll address these one by one. 

### 1. Adding a CW to requires multiple calls to functions throughout enterprise that we have not yet imported
To import a module that we will want to call, we add a section `[modules]`. Because it will become necessary, lets import `enterprise.signal.parameter` as `parameter`

```ini

[modules]
; import enterprise.signals.parameter as parameter
parameter = enterprise.signals.parameter

```
Now anywhere in the config file you need that module you can call it using `parameter`

### 2. Many functions do not have type hints 
To this point I would say: the actual situation is much more dire. Even if all functions had type hints there is no clear way to parse (e.g.) `parameter.Uniform` from a string. 

Have no fear, what we will do instead is use python to convert the config file string into actual python code.

So, say we want to define `cos_gwtheta` to a uniform parameter between (-1, 1) named `'o_cos_gwtheta'` then we can do
```ini
cos_gwtheta =EVAL:parameter.Uniform(-1, 1)('0_cos_gwtheta')
```

### 3. What if our PTA (or signal) creating function hinges on the return of another? 
Do you remember the `pta_return` flag from this [config](#model_2a-config-file). Those are the important arguments inside of each header that tells `data_class` how to handle that object. For a function returning a `pta` use `pta_return=True`, for a function returning a `signal` use `signal_return=True`, for one returning neither of those, use `custom_return=NAME_OF_RETURNED_OBJECT`

```ini

[cw_delay]
; either you can specify what module this function belongs to or you can import it here 
module=enterprise_extensions.deterministic
; name of function
function=cw_delay
; name of residual 
custom_return=cw_delay_residual
evolve=True
psrTerm=True
cos_gwtheta=EVAL:parameter.Uniform(-1,1)('0_cos_gwtheta')
gwphi=EVAL:parameter.Uniform(0,2*np.pi)('0_gwphi')
log10_h =EVAL:parameter.Uniform(-18, -11)('0_log10_h')
log10_mc =EVAL:parameter.Uniform(7,10)('0_log10_mc')
log10_fgw=EVAL:parameter.Uniform(np.log10(1e-9), np.log10(10**-7.6))('0_log10_fgw')
phase0 =EVAL:parameter.Uniform(0, 2*np.pi)('0_phase0')
psi =EVAL:parameter.Uniform(0, np.pi)('0_psi')
cos_inc =EVAL:parameter.Uniform(-1, 1)('0_cos_inc')
p_phase =EVAL:parameter.Uniform(0, 2*np.pi)
p_dist =EVAL:parameter.Normal(0, 1)
tref=EVAL:53000*86400

```

To call something that has been stored in `custom_return` we use this, and we will finish off this example: 

```ini

[CWSignal]
module=enterprise_extensions.deterministic
function=CWSignal
signal_return=True
; note cw_wf=CUSTOM_RETURN:cw_delay_residual is equivalent
cw_wf=CUSTOM_RETURN:${cw_delay:custom_return}
psrTerm=True
name=cw0 

```

Note that this function had a `signal_return=True`. That is because this function creates a signal as opposed to a whole PTA object. What is the difference? Well... 

 

