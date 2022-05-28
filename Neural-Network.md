## A simple neural network

Now, inference only. Maybe later will support simple training...

## Supported Layers

#### Data layer

* Input layer (raw data input)

#### Vision layers

* Convolution layer (depthwise support)
* Deconvolution layer (depthwise support)
* MaxPool layer
* UpSample layer

#### Common layers

* Dropout layer

#### Activation layers

* LRelu layer

#### Normalization layer

* BatchNormalization layer

#### Utility layers

* Concat layer (multi layers)
* ShortCut layer (single layer)
* Slice layer

#### Loss layers

#### Special layers

* Yolov3DetectionOutput layer
* NanodetPlusDetectionOutput layer

## Supported Trainers

## Supported Model
* [YOLO-fastest](https://github.com/dog-qiuqiu/Yolo-Fastest)
* [Nanodet-plus](https://github.com/RangiLyu/nanodet)
* [Simplepose](https://github.com/dog-qiuqiu/Ultralight-SimplePose)

## Network Operation
* [Construct a network](Network-Construct)
* [Data propagation](Network-Propagation)