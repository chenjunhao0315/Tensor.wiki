## Initialize network 

Declear the nerual network.

```cpp
Net nn;
```

## Add layers

It will add layer to neural network, checking the structure of input tensor at some layer, for instance, Concat layer, the input width and height should be the same as all input.
* [Supported Layers](Supported layers)

```cpp
nn.addLayer(LayerOption{{"type", "XXX"}, {"option", "YYY"}, {"input", "ZZZ"}, {"name", "WWW"}});    // The options are unordered
```

## Construct network

It will construct the static computation graph of neural network automatically, but not checking is it reasonable or not.

```cpp
nn.compile();
```

## Network summary

Show the breif detail between layer and layer.

```cpp
nn.summary();    // Show network shape
```