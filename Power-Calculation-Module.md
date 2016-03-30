#Power Calculation Module
## Power Calculation
Due to restrictions of direct power measurement, the combined DAQ systems are utilized for power calculation. Power will be calculated using measured voltage and irradiance values. The IV-curve from the solar panel spec sheet is utilized to determine the appropriate current value based on the provided voltage and irradiance. Current and voltage will allow for power calculation.

Power calculation is performed using MATLAB programming. The behavior of the graph is modeled using its image. The MATLAB function is iv_power_calculation.m. 

`[v, i , p] = iv_power_calculation(voltage_measured, irradiance_measured)`

where
* v is the voltage used to determine the current
* i is the current based on the voltage-irradiance behavior
* p is the calculated power


### Running the function:
* Ensure the image file is in the MATLAB settings path
* Update the image file path in iv_power_calculation.m
* Pass in the voltage and irradiance input parameters
* Output parameters will be displayed in the command window
* Create variables to store the function output if desired

## Solar Panel Specs
The IV curve from the solar panel spec sheet is used.

