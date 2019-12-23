**ICLR Climate Workshop February 4th**
- Have dataset ready and fully prepared.
- Have simple DA-RNN + Transformer baseline
- Finalize evaluation metrics
- Explore if one neural network given lat and longitude can predict for all streams/rivers (i.e. one network for them all v.s. separate network for each)
- Explore (if there is time) different configurations of transformer (i.e 1DConv vs LinearLayer etc)

**Transfer learning on time series paper** 
- Ideally this would be complete for ICML deadline of 2/1 but that is likely not possible at this point given that the dataset is not even ready. However, goal would be publication in main track of major ML conference not only workshop track.
- Evaluate the effects of pre-training on solar/wind data and other "semi-related" time series data
- Evaluate if neural networks trained on specific basins in one part of the country can effectively predict basins in other regions of the country given only limited time series data. Explore exactly where this threshold is (i.e. if pre-trained on n rivers is training on 1 year of data, 1 week, 1 day, enough for target river???).
- Investigate if pre-taining on flow data could improve neural network performance on time series data (i.e wind, solar, even medical). Transfer learning has proven highly effective in for DL on images (even completely unrelated) would be good to study on time series.

**Flash flood damage forecasting/Dataset (i.e. task 2)**
- Build dataset for forecasting damage done by flash floods.
- Construct out of aerial imagery + previously built time series dataset + flash flood (SNAP) data
- Study multimodal deep learning models that incorporate static aerial images with dynamic time series data
- If possible also predict maximum flood depth (though don't know of source for this data)

```python
class MultiAttnHeadSimple(torch.nn.Module):
    def __init__(self, number_time_series:int, seq_len:int=10, d_model:int=128, num_heads:int=8, dropout:int=0.1):
        """A self-attention ""
        super().__init__()
        self.dense_shape = torch.nn.Linear(number_time_series, d_model)
        self.pe = SimplePositionalEncoding(d_model)
        self.multi_attn = MultiheadAttention(embed_dim=d_model, num_heads=num_heads, dropout=dropout)
        self.final_layer = torch.nn.Linear(d_model, 1)
        self.length_data = seq_len
    def forward(self, x:torch.Tensor, mask:torch.Tensor=None):
    """
    Preforms forward pass 
    :param x torch.Tensor: A tensor with dimensions (B, L, M). 
    Where B is the batch size, L is the length of the time series, 
    and M is the number of time series. 
    :param mask: A mask to mask out subsequent time steps 
    See https://pytorch.org/docs/master/_modules/torch/nn/modules/transformer.html#Transformer for more info
    """
        x = self.dense_shape(x)
        x = self.pe(x)
        x = x.permute(1,0,2)
        if mask is None:
            x = self.multi_attn(x, x, x)[0]
        else: 
            x = self.multi_attn(x, x, x, attn_mask=mask)[0]
        x = self.final_layer(x)
        return x.view(-1, self.length_data)
```