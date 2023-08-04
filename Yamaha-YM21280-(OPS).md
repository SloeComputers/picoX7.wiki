# Function lookup ROMs
Ken Sherriff's analysis of a decaped YM21280 has revealed precise values for the function lookup tables used in the OPS implementation.

## log2-sine ROM
The [log-sine lookup table](https://www.desmos.com/calculator/t9qwsjodel) has the following contents.

![log-sine](https://github.com/AnotherJohnH/picoX7/blob/main/docs/ym21280-log-sine.png)

## 14-bit exp2 ROM

The [14-bit 2^x lookup table](https://www.desmos.com/calculator/ziq6ubmauh) has the following contents.

![14-bit 2^x](https://github.com/AnotherJohnH/picoX7/blob/main/docs/ym21280-exp14.png)

## 22-bit exp2 ROM

The [22-bit 2^x lookup table](https://www.desmos.com/calculator/qkyt1vnsbc) has the following contents.

![14-bit 2^x](https://github.com/AnotherJohnH/picoX7/blob/main/docs/ym21280-exp22.png)