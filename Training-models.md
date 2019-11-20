** Setting up experiments **
We take inspiration from [AllenNLP](https://allennlp.org/tutorials) and use JSONNet configuration files to effectively track experiments. To get started define a configuration file

```json
{
"model_name": "name of model here",
"model_params": {
 } 
}

```

**Adding additional models**
All models should include be setup in the following format

```
class TimeSeriesModel(TimeModelBase):
   def __init__(self):
      # include typical model init stuff here.