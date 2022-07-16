# Memory usage
> **Arduino UNO rev3** has 2048 byte of SRAM available  

The compiled code including constant variables (start-/end-time) use 210 byte.  
Each sample is a short integer meaning they use 2 byte each.  

This makes the theoretical limit:  
<img src="https://latex.codecogs.com/png.image?\dpi{150}&space;\bg_black&space;\inline&space;\dfrac{2048\text{&space;byte}-212\text{&space;byte}}{2\text{&space;byte}}=919\text{&space;samples}" title="919" />  

