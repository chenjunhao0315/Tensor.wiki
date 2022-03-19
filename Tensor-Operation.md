## add
Element-wise addition
```
add(Tensor) -> Tensor
add(Scalar) -> Tensor
add_(Tensor) -> Tensor&    // inplace
add_(Scalar) -> Tensor&    // inplace
```
```c++
auto t1 = otter::range(1, 10, 2, otter::ScalarType::Float);
auto t2 = otter::range(11, 20, 2, otter::ScalarType::Float);
auto t3 = t1.add(t2);
cout << t3 << endl;
t3.add_(2);
cout << t3 << endl;
// 12
// 16
// 20
// 24
// 28
//[ FloatType{5} ]
// 14
// 18
// 22
// 26
// 30
//[ FloatType{5} ]
```
```
TensorC = TensorA + TensorB
```
```c++
auto t1 = otter::range(1, 10, 2, otter::ScalarType::Float);
auto t2 = otter::range(11, 20, 2, otter::ScalarType::Float);
auto t3 = t1 + t2;
cout << t3 << endl;
// 12
// 16
// 20
// 24
// 28
//[ FloatType{5} ]
```

## sub
Element-wise substraction
```c++
sub(Tensor) -> Tensor
sub(Scalar) -> Tensor
sub_(Tensor) -> Tensor&    // inplace
sub_(Scalar) -> Tensor&    // inplace
```
```c++
TensorC = TensorA - TensorB
```

## mul
Element-wise multiplication
```c++
mul(Tensor) -> Tensor
mul(Scalar) -> Tensor
mul_(Tensor) -> Tensor&    // inplace
mul_(Scalar) -> Tensor&    // inplace
```
```c++
TensorC = TensorA * TensorB
```

##div
Element-wise divition
```c++
div(Tensor) -> Tensor
div(Scalar) -> Tensor
div_(Tensor) -> Tensor&    // inplace
div_(Scalar) -> Tensor&    // inplace
```
```c++
TensorC = TensorA / TensorB
```

## remainder
Element-wise remainder
```c++
remainder(Tensor) -> Tensor
remainder(Scalar) -> Tensor
remainder_(Tensor) -> Tensor&    // inplace
remainder_(Scalar) -> Tensor&    // inplace
```
```c++
TensorC = TensorA % TensorB
```

## bitwise and
Bit-wise and
```c++
bitwise_and(Tensor) -> Tensor
bitwise_and(Scalar) -> Tensor
bitwise_and_(Tensor) -> Tensor&    // inplace
bitwise_and_(Scalar) -> Tensor&    // inplace
```
```c++
TensorC = TensorA & TensorB
```

## bitwise or
Bit-wise or
```c++
bitwise_or(Tensor) -> Tensor
bitwise_or(Scalar) -> Tensor
bitwise_or_(Tensor) -> Tensor&    // inplace
bitwise_or_(Scalar) -> Tensor&    // inplace
```
```c++
TensorC = TensorA & TensorB
```

## bitwise xor
Bit-wise xor
```c++
bitwise_xor(Tensor) -> Tensor
bitwise_xor(Scalar) -> Tensor
bitwise_xor_(Tensor) -> Tensor&    // inplace
bitwise_xor_(Scalar) -> Tensor&    // inplace
```
```c++
TensorC = TensorA ^ TensorB
```

## bitwise not
Bit-wise not
```c++
bitwise_not(Tensor) -> Tensor
bitwise_not(Scalar) -> Tensor
bitwise_not_(Tensor) -> Tensor&    // inplace
bitwise_not_(Scalar) -> Tensor&    // inplace
```
```c++
TensorB = ~TesorA
```

## neg
Element-wise neg
```c++
neg() -> Tensor
neg_() -> Tensor&
```
```c++
TensorB = -TesorA
```

## abs
Element-wise abs
```c++
abs() -> Tensor
abs_() -> Tensor&
```
```c++
TensorB = otter::abs(TesorA)
```

## sin
Element-wise sin
```c++
sin() -> Tensor
sin_() -> Tensor&
```
```c++
TensorB = otter::sin(TesorA)
```

## cos
Element-wise cos
```c++
cos() -> Tensor
cos_() -> Tensor&
```
```c++
TensorB = otter::cos(TesorA)
```

## tan
Element-wise tan
```c++
tan() -> Tensor
tan_() -> Tensor&
```
```c++
TensorB = otter::tan(TesorA)
```
## exp
Element-wise exp
```c++
exp() -> Tensor
exp_() -> Tensor&
```
```c++
TensorB = otter::exp(TesorA)
```

## sqrt
Element-wise sqrt
```c++
sqrt() -> Tensor
sqrt_() -> Tensor&
```
```c++
TensorB = otter::sqrt(TesorA)
```

## dot
Dot operation. **Note**: 1D tensor, same data type, same data size
```c++
dot(Tensor) -> Tensor
```