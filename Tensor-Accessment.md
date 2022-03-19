## Tensor Accessor
Use the tensor accessor to access the tensor data
* `auto accessor = Tensor.accessor<dtype, dim>();`
```c++
auto t1 = otter::ones({1, 3, 3, 3}, otter::ScalarType::Float);
auto t1_a = t1.accessor<float, 4>();

// use t1_a[][][][][] as naive multi-dimension array
t1_a[0][0][0][0] = 2;
cout << t1 << endl;
//(1,1,.,.) = 
//  2  1  1
//  1  1  1
//  1  1  1
//
//(1,2,.,.) = 
//  1  1  1
//  1  1  1
//  1  1  1
//
//(1,3,.,.) = 
//  1  1  1
//  1  1  1
//  1  1  1
//[ FloatType{1,3,3,3} ]
```

Get the pointer from Tensor accessor.
* `TensorAccessor.data();`

```c++
auto t1 = otter::zeros({1, 3, 3}, otter::ScalarType::Float);
auto t1_a = t1.accessor<float, 3>();

float *ptr_c2 = t1_a[0][1].data();
ptr_c2[0] = 1;
ptr_c2[1] = 4;
ptr_c2[2] = 9;

cout << t1 << endl;
//(1,.,.) = 
//  0  0  0
//  1  4  9
//  0  0  0
//[ FloatType{1,3,3} ]
```

## Data pointer
Get the raw data pointer of tensor
* `scalar_t *ptr = Tensor.data_ptr<scalar_t>();`

```c++
auto t1 = otter::zeros({1, 3, 3}, otter::ScalarType::Float);

float *ptr = t1.data_ptr<float>();

for (int i = 0; i < 9; ++i) {
    *(ptr++) = i;
}

cout << t1 << endl;
//(1,.,.) = 
//  0  1  2
//  3  4  5
//  6  7  8
//[ FloatType{1,3,3} ]
```