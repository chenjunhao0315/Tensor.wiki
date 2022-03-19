## Initialize network 

Declear the nerual network.

```cpp
Net net;
```

## Add layers

It will add layer to neural network, checking the structure of input tensor at some layer, for instance, Concat layer, the input width and height should be the same as all input.
* [Supported Layers](Supported-layers)

```cpp
net.addLayer(LayerOption{{"type", "XXX"}, {"option", "YYY"}, {"input", "ZZZ"}, {"name", "WWW"}});    // The options are unordered
```

For example,

```c++
net.addLayer(otter::LayerOption{{"type", "Convolution"}, {"name", "conv_1"}, {"out_channels", "16"}, {"kernel", "3"}, {"padding", "1"}, {"stride", "2"}, {"batchnorm", "true"}, {"activation", "LRelu"}});
```

## Construct network

It will construct the static computation graph of neural network automatically, but not checking is it reasonable or not.

```cpp
net.compile();
```

## Network summary

Show the breif detail between layer and layer.

```cpp
net.summary();    // Show network shape
```