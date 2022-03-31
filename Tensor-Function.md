## Convolution
`#include "Convolution.hpp"`

We provide an api for doing **2D** convolution.

`otter::convolution(input, weight, bias, stride, padding, dilation, transpose, output_padding, groups, benchmark) -> Tensor`

The relation of input data (N, C_in, H, W) and output data (N, C_out, H_out, W_out) can be described as:

<img src="https://render.githubusercontent.com/render/math?math={\out(N_i, C_{out_j})=\bias(C_{out_j})+\displaystyle\sum_{k=0}^{C_{in}-1}\weight(C_{out_j}, k)\star\input(N_i, k)}#gh-light-mode-only">
<img src="https://render.githubusercontent.com/render/math?math={\color{white}\out(N_i, C_{out_j})=\bias(C_{out_j})+\displaystyle\sum_{k=0}^{C_{in}-1}\weight(C_{out_j}, k)\star\input(N_i, k)}#gh-dark-mode-only">

where ⭐ is the valid 2D cross-correlation operator, **N** is a batch size, **C** denotes a number of channels, **H** is a height of input planes in pixels, and **W** is width in pixels.

* `stride` controls the stride for the cross-correlation, a tuple.
* `padding` controls the amount of padding applied to the input.
* `dilation` controls the spacing between the kernel points.
* `groups` controls the connections between inputs and outputs. in_channels and out_channels must both be divisible by groups. For example,
    * At groups=1, all inputs are convolved to all outputs.
    * At groups=2, the operation becomes equivalent to having two convolution side by side, each seeing half the input channels and producing half the output channels, and both subsequently concatenated.
    * At groups= `in_channels`, each input channel is convolved with its own set of filters, which is known as `depthwise convolution`

And the output shape is calculated as,

<img src="https://render.githubusercontent.com/render/math?math={H_{out}=\left\lfloor\dfrac{H_{in} + 2\times \stride[0]-\dilation[0]\times(\kernel\_\size[0] - 1) - 1}{\stride[0]} \+ 1\right\rfloor}#gh-light-mode-only">
<img src="https://render.githubusercontent.com/render/math?math={\color{white}H_{out}=\left\lfloor\dfrac{H_{in} + 2\times \stride[0]-\dilation[0]\times(\kernel\_\size[0] - 1) - 1}{\stride[0]} \+ 1\right\rfloor}#gh-dark-mode-only">
<br>
<img src="https://render.githubusercontent.com/render/math?math={W_{out}=\left\lfloor\dfrac{W_{in} + 2\times \stride[1]-\dilation[1]\times(\kernel\_\size[1] - 1) - 1}{\stride[1]} \+ 1\right\rfloor}#gh-light-mode-only">
<img src="https://render.githubusercontent.com/render/math?math={\color{white}W_{out}=\left\lfloor\dfrac{W_{in} + 2\times \stride[1]-\dilation[1]\times(\kernel\_\size[1] - 1) - 1}{\stride[1]} \+ 1\right\rfloor}#gh-dark-mode-only">

This api will do auto acceleration depend on the device, here is the list of implemented optimization
* Sgemm2dNeon
* Sgemm2dNeon_1x1s1
* Sgemm2dNeon_1x1s2
* Sw2dNeon_1x1s1
* DepthwiseNeon_3x3s1
* DepthwiseNeon_3x3s2
* DepthwiseNeon_5x5s1

Example,

```c++
auto input = otter::rand({1, 3, 5, 5}, otter::ScalarType::Float);
auto weight = otter::full({1, 3, 3, 3}, 1.0 / 9, otter::ScalarType::Float);  // box filter
otter::Tensor bias;
    
// stride = {1, 1} padding = {0, 0} dilation = {1, 1} groups = 1
auto out = otter::convolution(input, weight, bias, {1, 1}, {0, 0}, {1, 1}, false, {0, 0}, 1, false);
    
cout << input << endl;
cout << out << endl;
//(1,1,.,.) = 
//  0.4434  0.1354  0.7185  0.0643  0.5713
//  0.8293  0.6860  0.1006  0.0240  0.5553
//  0.2030  0.5925  0.5896  0.3522  0.1951
//  0.7603  0.1701  0.5909  0.9239  0.0584
//  0.6424  0.3117  0.5863  0.2628  0.0786
//
//(1,2,.,.) = 
//  0.8959  0.4858  0.8712  0.4030  0.7162
//  0.8584  0.6919  0.3953  0.2749  0.8040
//  0.1735  0.6146  0.1072  0.9997  0.6861
//  0.1716  0.7149  0.3797  0.5615  0.2074
//  0.0595  0.0839  0.9741  0.5214  0.9156
//
//(1,3,.,.) = 
//  0.7385  0.2843  0.5061  0.8139  0.0118
//  0.3182  0.6408  0.0148  0.4143  0.4507
//  0.0786  0.7719  0.4813  0.4062  0.4577
//  0.2534  0.4342  0.5592  0.7413  0.4797
//  0.6972  0.3430  0.1076  0.5624  0.2574
//[ FloatType{1,3,5,5} ]
//(1,1,.,.) = 
//  1.4696  1.3823  1.3317
//  1.3535  1.4704  1.3123
//  1.2724  1.5271  1.4492
//[ FloatType{1,1,3,3} ]
```


