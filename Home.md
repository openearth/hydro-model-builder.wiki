Welcome to the hydro-model-builder wiki!

```
model-builder generate-model --model=wflow --region=region.json --options=wflow_options.json --output=<dir>

model-builder generate-model --model=imod --region=region.json --options=imod_options.json --output=<dir>

model-builder generate-model --model=fm-1d --region=region.json --options=fm_1d_options.json --output=<dir>

model-builder upload-?? ...


* Define schema or at least specification and error-checking?

wflow_options.json
  <parameters>
    <time step>
    ...
  <geometry>
    ... mesh, topology, etc.
    ... boundaries
  <static>
    DEM 30m resampling=bilinear
    HAND ...
    ...
  <initial conditions>
    ...
  <boundary conditions>
    ...
  <model specific types>
    ...
  
OptionsParser
   ... parses model generator options

ModelBuilder
    ... call specific generator(s)
    
(abstract) ModelGenerator
  def generate(region, options)
  
  
  <options>
  

WFlowModelGenerator : ModelGenerator
  ... implement
  
ModflowModelGenerator : ModelGenerator
  ... implement
```