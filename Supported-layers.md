## Data layer

* Input layer options

    > **channel** <br>
    > **width** <br>
    > **height**

## Vision layers

* Convolution layer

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

* Deconvolution layer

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

* ChannelShuffle layer

    > group (1)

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

* Slice layer

    > axis (1) <br>
    > start (none) <br>
    > end (none)

## Loss layers

## Special layers

* Yolov3DetectionOutput layer

    > mask (none) -> "0, 1, 2" <br>
    > **anchor** -> "w1,h1 w2,h2 w3,h3 ..." <br>
    > **anchor_scale** -> "8, 16, 32 ..." <br>
    > num_class (80) <br>
    > num_box (3) <br>
    > confidence_threshold (0.25) <br>
    > nms_threshold (0.45) <br>
    > scale_x_y (1.0) <br>
    > input_height (416) <br>
    > input_width (416)

* NanodetPlusDetectionOutput layer

    > prob_threshold (0.4) <br>
    > nms_threshold (0.5) <br>
    > stride ("8, 16, 32, 64") <br>