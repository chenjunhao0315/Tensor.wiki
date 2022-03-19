## Tensor
It is a tensor library which suports symbolic operation.

### Data type
Tensor support seven data types and we use `ScalarType` to indicate which data type stored in `Tensor`. Below is the conversion table
```
ScalarType::Byte   -> uint8_t
ScalarType::Char   -> int8_t
ScalarTtpe::Short  -> int16_t
ScalarType::Int    -> int
ScalarType::Long   -> int64_t
ScalarType::Float  -> float
ScalarType::Double -> double
```