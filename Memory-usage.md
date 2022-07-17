> **Arduino UNO rev3** has 2048 byte of SRAM available  

The compiled code including constant variables (start-/end-time) use 210 byte.  
Each sample is a short integer meaning they use 2 byte each.  

This makes the theoretical limit:  
<img src="https://latex.codecogs.com/png.image?\dpi{200}&space;\bg_black&space;\inline&space;\dfrac{2048\text{&space;byte}-212\text{&space;byte}}{2\frac{\text{byte}}{\text{sample}}}=919\text{&space;samples}" title="\bg_black \inline \dfrac{2048\text{ byte}-212\text{ byte}}{2\frac{\text{byte}}{\text{sample}}}=919\text{ samples}" />

