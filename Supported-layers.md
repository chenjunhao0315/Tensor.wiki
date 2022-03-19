## Data layer

* Input layer options

> **channel** <br>
> **width** <br>
> **height**

## Vision layers

* Convolution layer options

> **out_channel** <br>
> kernel <br>
> kernel_width <br>
> kernel_height <br>
> stride (1) <br>
> stride_height (-1) <br>
> stride_width (-1) <br>
> dilation (1) <br>
> dilation_height (1) <br>
> dilation_width (1) <br>
> padding (0) <br>
> padding_height (0) <br>
> padding_width (0) <br>
> groups (1) <br>
> batchnorm (none) <br>
> activation (none)

* MaxPool layer

> kernel <br>
> kernel_width <br>
> kernel_height <br>
> stride (1) <br>
> stride_height (-1) <br>
> stride_width (-1) <br>
> dilation (1) <br>
> dilation_height (1) <br>
> dilation_width (1) <br>
> padding (0) <br>
> padding_height (0) <br>
> padding_width (0) <br>
> ceil_mode (false) (ceil or not when calculating output shape) <br>
> darknet_mode(flase) (ensure the pooling behaviour is same as darknet)

* AvgPooling layer
* UpSample layer

> **stride**

## Common layers

* Dropout layer

> probability (0.5)

## Activation layers

* LRelu layer

> alpha (1)

## Normalization layer

* BatchNormalization layer

## Utility layers

* Concat layer (multi layers)

> input (list of input name) <br>

* ShortCut layer (single layer)

> input (list of input name) <br>

## Loss layers

## Special layers