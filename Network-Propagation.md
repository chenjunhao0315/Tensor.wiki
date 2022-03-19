## Forward Propagation

The data flow of network is based on **Tensor**. To forward propagation, we need to create a extractor first and pass the input data in. Then use the extractor to extract the result.

```cpp
Tensor input = otter::ones({1, 3, 28, 28}, otter::ScalarType::Float);

auto extractor = nn.create_extractor();    // create an extractor
extractor.input("data", input);            // pass input data in
Tensor output;                             // tensor that output will be stored
extractor.extract("output", output, 0);    // extract the result
```

## Backward Propagation