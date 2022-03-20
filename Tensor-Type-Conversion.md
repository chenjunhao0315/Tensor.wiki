## Type conversion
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