

## Motor sizing 



Volume = Mass/Density 

Mass = Total Volume * Density 

Total Volume= (volume of upper box) + (volume of rack) + (Volume of teeth) + (Volume of pinion) + (Volume of box) + (Volume of nobes)

Volume of upper box=67365.930 mm^3
Volume of rack = 96336.552 mm^3
Volume of teeth = 15329.166 mm^3
Volume of pinion = 8289.451 mm^3
Volume of box = 646022.910 mm^3
Volume of nobes = 24446.956 mm^3

Mass of upper box = volume (in m^3) * density(acrylic sheet)
Density of acrylic sheet = 1200 kg/m^3
            = 0.000067365 * 1200 * 2(no of box)
          m1= 0.161678 kg 

Mass of rack = volume (in m^3) * density(plastic)
Density of plastic = 1350 kg/m^3
           = 0.000096336552 * 1350 * 2
        m2 = 0.2601 kg

Mass of teeth = volume (in m^3) * density(plastic)
Density ofplastic = 1350 kg/m^3
             = 0.000015329166 * 1350 * 2
           m3=0.04138 kg           

Mass of pinion = volume (in m^3) * density(plastic)
Density of plastic =1350 kg/m^3
               = 0.00000828945 * 1350 * 2 
          m4   = 0.02238 kg


Mass of box = volume (in m^3) * density(foam sheet)
Density of foam sheet = 23 kg/m^3
              = 0.0006460229 * 23 *2 
             m5 = 0.029717 kg 

Mass of nobes = volume (in m^3) * density(nylon)
Density of nylon = 950 kg/m^3
                = 0.000024446956 *950 *6 
               m6 = 0.13934 kg 

Total mass = m1+ m2+ m3+ m4+ m5+ m6
            = 0.161678 + 0.2601 + 0.04138 + 0.02238 +0.029717 + 0.13934
            = 0.6545 kg


Force = mg (from newtons second law of motion)
      = 0.6545 kg * 9.8 m/s^2
      = 6.4141 kg.m/s^2
       = 6.4141 N.

Torque = F *r

r= 2cm =0.02 m

Torque   = 6.4141(N) * 0.02(m)
         = 0.128282 * 1.5(factor of safety)
         = 0.192423 N.m

         =  0.192423 * 100 /9.8
         = 1.9635 kg.cm


## Battery sizing 

we need 2 servo motors for our course project.


|Si.NO|component|Quantity|Operating voltage|Operating current|
|-----|---------|--------|-----------------|-----------------|
|1.|Servo Motor| 2 | 5V | 650 mA |

operating current in Servo motor = 650mA *2 
                                 = 1300 mA


Therefore,

Total current in Stepper motor=1300mA = 1.3 A

Therefore, we will be using  adapter of 5V , 2A configuration for servo motor.

