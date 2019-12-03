**Setting up experiments**

We take inspiration from [AllenNLP](https://allennlp.org/tutorials) and use JSONNet configuration files to effectively track experiments. To get started define a configuration file in the following format:

```
{
"model_name": string,
"model_type": string 
"model_params": {
  ""
 },
"dataset_params":
{
   "training_path": string 
   "validation_path": string 
   "test_path": string
   "batch_size":integer,
   "forecast_history":integer,
   "forecast_length":integer 
},
"training_params":
{
   "criterion":string
   "optimizer": string
   "lr": number
   "epochs": integer

}
"GCS":{
   "run_save_path": string,
   "project_id": string
   
}

"wandb":boolean

}

```
Model parameters should include all necessary parameters to initialize your model for instance if your model init function is `def __init__(self, hidden_layer_dim, encoder_layers)` then you model_params would be 
```
"model_params":
   {
    "hidden_layer_dim: integer
    "encoder_layers": integer
   }
```
. Dataset parameters include things like batch size, 

**Adding additional models**
All models should include be setup in the following format.  By

```
class TimeSeriesModel(TimeModelBase):
   def __init__(self):
      # include typical model init stuff here.