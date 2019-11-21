**Setting up experiments**

We take inspiration from [AllenNLP](https://allennlp.org/tutorials) and use JSONNet configuration files to effectively track experiments. To get started define a configuration file:

```json
{
"model_name": "name of model here",
"model_params": {
  "
 },
"dataset_params":
{
"batch_size":int,
"forecast_history":int,
"forecast_length":int 
},
"training_params":
{
}

"wandb":bool

}

```
Model parameters should include all necessary parameters to initialize your model. Dataset parameters include things like batch size, 

**Adding additional models**
All models should include be setup in the following format.  By

```
class TimeSeriesModel(TimeModelBase):
   def __init__(self):
      # include typical model init stuff here.