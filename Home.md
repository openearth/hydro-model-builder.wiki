Welcome to the hydro-model-builder wiki!

```
model-builder generate-model --model=wflow --region=region.json --options=wflow_options.json --output=<dir>

model-builder generate-model --model=imod --region=region.json --options=imod_options.json --output=<dir>

model-builder generate-model --model=fm-1d --region=region.json --options=fm_1d_options.json --output=<dir>

model-builder upload-?? ...


generate-model
    1. fetch all inputs specified in options.input and place them into model/input/ folder
    2. unzip model template files into model/output folder

Configure where do we get [rivers|raster|catchments|...], either from hydro engine or opendap, or ...

wflow_options_default.json
  <input>
    rivers
    catchments catchments.json [intersecting | upstream]
    raster dem dem.tif [resample=bilinear]
    raster soil-type soils.tif resample=bilinear
    time-series water-level
    ...    
    DEM 30m resampling=bilinear
    HAND ...
    ...
  <parameters>
    <time step>
    ...
  <geometry>
    <river network, ground-water layers, etc.>
  <initial conditions>
    ...
  <boundary conditions>
    ...
  <model specific types>
    ...
  
Model folder:
  wflow-123423/
     input/
       dem.tif
       river.json
       station1-water-level.json
       ...
       
     model/
       <model-specific-files, copied from a template and filled by the generator>
    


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