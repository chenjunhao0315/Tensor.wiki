## empty
Create an empty tensor with uninitialized data.
`otter::empty(shpae, dtype)`
`otter::empty_like(Tensor)`
```c++
auto t1 = otter::empty({1, 3, 28, 28}, otter::ScalarType::Float);
auto t2 = otter::empty_like(t1);
```

## ones
Create an tensor with all elements has value `1`
`otter::ones(shape, dtype)`
`otter::ones_like(Tensor)`
```c++
auto t1 = otter::ones({1, 3, 28, 28}, otter::ScalarType::Float);
auto t2 = otter::ones_like(t1);
```

## zeros
Create an tensor with all elements has value `0`
`otter::zeros(shape, dtype)`
`otter::zeros_like(Tensor)`
```c++
auto t1 = otter::zeros({1, 3, 28, 28}, otter::ScalarType::Float);
auto t2 = otter::zeros_like(t1);
```

## full
Create an tensor with all element has value we pass in
`otter::full(shpae, value, dtype)`
```c++
auto t1 = otter::full({1, 3, 28, 28}, value, otter::ScalarType::Float);
```

## linspace
Create a tensor with linspace like numpy
`otter::linspace(start, end, steps, dtype)`
```c++
auto t1 = otter::linspace(1, 10, 10, otter::ScalarType::Float);
cout << t1 << endl;
//  1
//  2
//  3
//  4
//  5
//  6
//  7
//  8
//  9
// 10
//[ FloatType{10} ]
```

## range
Create a tensor with range data, the difference between linspace is that the `step` in range is the `value` increase not the `division size`
`otter::range(start, end, step, dtype)`
```c++
auto t1 = otter::range(1, 10, 2, otter::ScalarType::Float);
cout << t1 << endl;
// 1
// 3
// 5
// 7
// 9
//[ FloatType{5} ]
```

## initializer list
Create a tensor with initializer list value
`otter::tensor(initializer_list, dtype)`
```c++
auto t1 = otter::tensor({1, 4, 9}, otter::ScalarType::Float);
cout << t1 << endl;
// 1
// 4
// 9
//[ FloatType{3} ]
```

## from blob
Create a tensor with data from outer data. **Note**: It didn't copy the data.
`otter::form_blob(data, shape, dtype)`
```c++
float data[] = {1, 4, 9};
auto t1 = otter::from_blob(data, {3}, otter::ScalarType::Float);
cout << t1 << endl;
// 1
// 4
// 9
//[ FloatType{3} ]
```