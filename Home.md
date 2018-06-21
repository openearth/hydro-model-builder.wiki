# Welcome to the hydro-model-builder wiki!

## Command line interface mockup
```
model-builder generate-model --help
model-builder generate-model --template=wflow --region=region.json --options=wflow_options.json --output=<dir>
model-builder generate-model --template=imod --region=region.json --options=imod_options.json --output=<dir>
model-builder generate-model --template=fm-1d --region=region.json --options=fm_1d_options.json --output=<dir>
model-builder upload-?? ...
```

generate-model
    1. fetch all inputs specified in options.input and place them into model/input/ folder
    2. unzip model template files into model/output folder

Configure where do we get [rivers|raster|catchments|...], either from hydro engine or opendap, or ...
  
## Model folder
```
wflow-123423/
 input/
   dem.tif
   river.json
   station1-water-level.json
   ...
   
 model/
   <model-specific-files, copied from a template and filled by the generator>
```    

## Class structure
```
OptionsParser
   ... parses model generator options

ModelBuilder
    ... call specific generator(s)
    
(abstract) ModelGenerator
  def generate(region, options)

WFlowModelGenerator : ModelGenerator
  ... implement
  
ModflowModelGenerator : ModelGenerator
  ... implement
```