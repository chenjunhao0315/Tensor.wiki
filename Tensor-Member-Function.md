## Resize
### resize
Resize a tensor with given `shape`
* `Tensor.resize_(shape) -> Tensor&`
* `Tensor.resize_as_(Tensor) -> Tensor&`
```c++
auto t1 = otter::empty({1, 3, 3}, otter::ScalarType::Float);
auto t2 = otter::empty({}, otter::ScalarType::Float);
auto t3 = otter::empty({}, otter::ScalarType::Float);
    
t2.resize_({1, 3, 3});
t2.print();
t3.resize_as_(t2);
t3.print();
//[FloatType [1, 3, 3]]
//[FloatType [1, 3, 3]]
```

## Copy
### clone
Use `.clone()` to make a deep copy.
* `Tensor.clone() -> Tensor`
```c++
auto t1 = otter::empty({1}, otter::ScalarType::Float);
auto t2 = t1;    // shadow copy
auto t3 = t1.clone();    // deep copy
cout << "t1 physical address: " << t1.data_ptr<float>() << endl;    // original data
cout << "t2 physical address: " << t2.data_ptr<float>() << endl;    // shadow copy
cout << "t3 physical address: " << t3.data_ptr<float>() << endl;    // deep copy
// t1 physical address: 0x105c08140
// t2 physical address: 0x105c08140
// t3 physical address: 0x105c0a140
```

### copy from other Tensor
* `Tensor.copy_(Tensor) -> Tensor&`
```c++
auto t1 = otter::range(1, 5, 2, otter::ScalarType::Int);
auto t2 = otter::empty_like(t1);
t2.copy_(t1);

cout << t1 << endl;
cout << t2 << endl;
// 1
// 3
// 5
//[ IntType{3} ]
// 1
// 3
// 5
//[ IntType{3} ]
```

## Permutation
### permute
Permute the axis in Tensor.
* `Tensor.permute(order) -> Tensor`

Example HWC -> CHW
```c++
auto t1 = otter::tensor({1, 2, 3, 1, 2, 3, 1, 2, 3, 1, 2, 3}).view({2, 2, 3});
cout << t1 << endl;
auto t2 = t1.permute({2, 0, 1});
cout << t2 << endl;
//(1,.,.) = 
//  1  2  3
//  1  2  3
//
//(2,.,.) = 
//  1  2  3
//  1  2  3
//[ IntType{2,2,3} ]
//(1,.,.) = 
//  1  1
//  1  1
//
//(2,.,.) = 
//  2  2
//  2  2
//
//(3,.,.) = 
//  3  3
//  3  3
//[ IntType{3,2,2} ]
```

### transpose
Transpose two axis.
* `Tensor.transpose(dim0, dim1) -> Tensor`
```c++
auto t1 = otter::range(1, 12, 1, otter::ScalarType::Float).view({3, 4});
auto t2 = t1.transpose(1, 0);
cout << t1 << endl;
cout << t2 << endl;
//  1   2   3   4
//  5   6   7   8
//  9  10  11  12
//[ FloatType{3,4} ]
//  1   5   9
//  2   6  10
//  3   7  11
//  4   8  12
```

## Index
### operator []
* Use operator `[]` to index the tensor.
```c++
auto t1 = otter::range(1, 8, 1, otter::ScalarType::Float);
auto t2 = t1.view({1, 2, 2, 2});
auto t3 = t2[0][0];
auto t4 = t2[0][1];
    
cout << t2 << endl;
cout << t3 << endl;
cout << t4 << endl;
//(1,1,.,.) = 
//  1  2
//  3  4
//
//(1,2,.,.) = 
//  5  6
//  7  8
//[ FloatType{1,2,2,2} ]
// 1  2
// 3  4
//[ FloatType{2,2} ]
// 5  6
// 7  8
//[ FloatType{2,2} ]
```

### slice
Slice the Tensor from row direction or cloumn direction. **Note**: direction: 0 -> row direction 1-> column direction
* `Tensor.slice(direction, start, end, step) -> Tensor`
```c++
auto t1 = otter::range(1, 18, 1, otter::ScalarType::Float).view({-1, 6});    // auto assign dimension 0
cout << t1 << endl;
auto t2 = t1.slice(1, 2, 6);    // slice the column direction from 2 to 5
cout << t2 << endl;
auto t3 = t1.slice(0, 1, 3);    // slice the row direction from 1 to 2
cout << t3 << endl;
//  1   2   3   4   5   6
//  7   8   9  10  11  12
// 13  14  15  16  17  18
//[ FloatType{3,6} ]
//  3   4   5   6
//  9  10  11  12
// 15  16  17  18
//[ FloatType{3,4} ]
//  7   8   9  10  11  12
// 13  14  15  16  17  18
//[ FloatType{2,6} ]
```

## Shape
### view
View a tensor as different shape. **Note**: Share the same physical memory
* `Tensor.view(shape) -> Tensor`
```c++
auto t1 = otter::range(1, 8, 1, otter::ScalarType::Float);
auto t2 = t1.view({1, 2, 2, 2});
cout << t1 << endl;
cout << t2 << endl;
// 1
// 2
// 3
// 4
// 5
// 6
// 7
// 8
//[ FloatType{8} ]
//(1,1,.,.) = 
//  1  2
//  3  4
//
//(1,2,.,.) = 
//  5  6
//  7  8
//[ FloatType{1,2,2,2} ]
```

### reshape
Reshape a tensor, very like `view`. 
* `Tensor.reshape(shape) -> Tensor`
```c++
auto t1 = otter::range(1, 8, 1, otter::ScalarType::Float);
auto t2 = t1.reshape({1, 2, 2, 2});
cout << t1 << endl;
cout << t2 << endl;
// 1
// 2
// 3
// 4
// 5
// 6
// 7
// 8
//[ FloatType{8} ]
//(1,1,.,.) = 
//  1  2
//  3  4
//
//(1,2,.,.) = 
//  5  6
//  7  8
//[ FloatType{1,2,2,2} ]
```

## Type conversion
### to
Convert data dtype in Tensor with casting.
* `Tensor.to(dtype) -> Tensor`
```c++
auto t1 = otter::tensor({1.5, 2.5, 3.5});
cout << t1 << endl;
auto t2 = t1.to(otter::ScalarType::Int);
cout << t2 << endl;
// 1.5000
// 2.5000
// 3.5000
//[ DoubleType{3} ]
// 1
// 2
// 3
//[ IntType{3} ]
```

## Fill
### fill
Fill the tensor with given value
* `Tensor.fill_(value) -> Tensor&`
```c++
auto t1 = otter::zeros({1, 3, 3}, otter::ScalarType::Float);

cout << t1 << endl;

t1.fill_(2);

cout << t1 << endl;
//(1,.,.) = 
//  0  0  0
//  0  0  0
//  0  0  0
//[ FloatType{1,3,3} ]
//(1,.,.) = 
//  2  2  2
//  2  2  2
//  2  2  2
//[ FloatType{1,3,3} ]
```

### zero
zero out the tensor
* `Tensor.zero_() -> Tensor&`
```c++
auto t1 = otter::randn({1, 3, 3}, otter::ScalarType::Float);

cout << t1 << endl;

t1.zero_();

cout << t1 << endl;
//(1,.,.) = 
// -2.5697 -1.5796 -0.9148
// -1.2958 -1.2380 -0.5764
// -0.4632  0.4414  0.4574
//[ FloatType{1,3,3} ]
//(1,.,.) = 
//  0  0  0
//  0  0  0
//  0  0  0
//[ FloatType{1,3,3} ]
```

## Random
### uniform distribution
Fill the tensor with uniform distribution `from=from to=to`
* `Tensor.uniform_(from, to) -> Tensor&`
```c++
auto t1 = otter::empty({1, 3, 3}, otter::ScalarType::Float);

t1.uniform_(-10, 10);

cout << t1 << endl;
//(1,.,.) = 
//  9.0097  0.3851 -7.2486
// -2.5745 -1.1471  5.6077
//  5.2257  1.5392 -4.6469
//[ FloatType{1,3,3} ]
```

### normal distribution
Fill the tensor with normal distribution `mean=mean std=std`
* `Tensor.normal_(mean, std)`
```c++
auto t1 = otter::empty({1, 3, 3}, otter::ScalarType::Float);

t1.normal_(0, 1);

cout << t1 << endl;
//(1,.,.) = 
//  0.3495 -0.8002 -1.1741
// -1.7065 -1.3658 -0.4467
// -0.3777  1.0415 -0.7888
//[ FloatType{1,3,3} ]
```