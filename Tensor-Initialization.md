## empty
`#include "TensorFactory.hpp"`

Create an empty tensor with uninitialized data.
* `otter::empty(shpae, dtype)`
* `otter::empty_like(Tensor)`
```c++
auto t1 = otter::empty({1, 3, 28, 28}, otter::ScalarType::Float);
auto t2 = otter::empty_like(t1);
```

## ones
`#include "TensorFactory.hpp"`

Create an tensor with all elements has value `1`
* `otter::ones(shape, dtype)`
* `otter::ones_like(Tensor)`
```c++
auto t1 = otter::ones({1, 3, 28, 28}, otter::ScalarType::Float);
auto t2 = otter::ones_like(t1);
```

## zeros
`#include "TensorFactory.hpp"`

Create an tensor with all elements has value `0`
* `otter::zeros(shape, dtype)`
* `otter::zeros_like(Tensor)`
```c++
auto t1 = otter::zeros({1, 3, 28, 28}, otter::ScalarType::Float);
auto t2 = otter::zeros_like(t1);
```

## full
`#include "TensorFactory.hpp"`

Create an tensor with all element has value we pass in
* `otter::full(shpae, value, dtype)`
```c++
auto t1 = otter::full({1, 3, 28, 28}, value, otter::ScalarType::Float);
```

## rand
`#include "TensorFactory.hpp"`

Create an tensor with `random uniform distribution [0, 1]` value
* `otter::rand(shape, Dtype)`
```c++
auto t1 = otter::rand({1, 3, 3}, otter::ScalarType::Float);
    
cout << t1 << endl;
//(1,.,.) = 
//  0.1932  0.4150  0.0523
//  0.4135  0.1081  0.4190
//  0.4378  0.6889  0.6776
//[ FloatType{1,3,3} ]
```

## randn
`#include "TensorFactory.hpp"`

Create an tensor with `random normal distribution mean = 0 std = 1` value
* `otter::randn(shape, Dtype)`
```c++
auto t1 = otter::randn({1, 3, 3}, otter::ScalarType::Float);
    
cout << t1 << endl;
//(1,.,.) = 
// -0.2092 -0.3018 -1.0520
// -0.0008  1.6103 -0.3539
//  0.4135 -0.9926 -0.5328
//[ FloatType{1,3,3} ]
```

## eye
* `otter::eye(n, dtype)`
* `otter::eye(n, m, dtype)`

Create a tensor with diagonal elements with `1`
```c++
auto t1 = otter::eye(2, otter::ScalarType::Float);
cout << t1 << endl;
// 1  0
// 0  1
//[ FloatType{2,2} ]
auto t2 = otter::eye(2, 3, otter::ScalarType::Float);
cout << t2 << endl;
// 1  0  0
// 0  1  0
//[ FloatType{2,3} ]
```

## initializer list
`#include "TensorMaker.hpp"`

Create a tensor with initializer list value
* `otter::tensor(initializer_list, dtype)`
```c++
auto t1 = otter::tensor({1, 4, 9}, otter::ScalarType::Float);
cout << t1 << endl;
// 1
// 4
// 9
//[ FloatType{3} ]
```

## from blob
`#include "TensorMaker.hpp"`

Create a tensor with data from outer data. **Note**: It didn't copy the data.
* `otter::form_blob(data, shape, dtype)`
```c++
float data[] = {1, 4, 9};
auto t1 = otter::from_blob(data, {3}, otter::ScalarType::Float);
cout << t1 << endl;
// 1
// 4
// 9
//[ FloatType{3} ]
```

## linspace
`#include "TensorFactory.hpp"`

Create a tensor with linspace like numpy
* `otter::linspace(start, end, steps, dtype)`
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
`#include "TensorFactory.hpp"`

Create a tensor with range data, the difference between linspace is that the `step` in range is the `value` increase not the `division size`
* `otter::range(start, end, step, dtype)`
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