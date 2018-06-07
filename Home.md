Welcome to the hydro-model-builder wiki!

```
model-builder --model=WFlow --region=region.json --options=wflow_options.json

wflow_options.json
  <parameters>
    <time step>
    ...
  <geometry>
    ... mesh, topology, etc.
  <static>
    DEM 30m resampling=bilinear
    HAND ...
    ...
  <initial conditions>
  

ModelBuilder
    ... call specific generator(s)
    



(abstract) ModelGenerator
  def generate(region, options)
  
  
  <options>
  

WFlowModelGenerator : ModelGenerator
  ... impledment
  
ModflowModelGenerator : ModelGenerator
  ... implement
```