# Intro
There are many tools to help you decide optimum feeds and speeds when running your cnc. The problem is, those tools/tables are for more rigid machines than the i2R. The do help maximize chipload to reduce cycle times, but I am a hobby user and a few extra minutes don't matter a whole lot. 

**Notes**
My spindle speeds are approximate. The i2R has a VFD spindle that can be tough to set exactly. I usually get it in the ballpark, then adjust it down a bit until I can hear the machine is cutting well and the cutting action isn't too loud.  

Be careful when using roughing bits longer than 2.5" total length (Whiteside RD2100). The increased length can increase tool deflection and cause more chatter and even tool breakage. 

The wood section refers to Janka hardness. Check out [The Wood Database](https://www.wood-database.com/) for more information

The Feeds and Speeds are for 3D Carving. 2D Cutouts would use the same roughing speed, and would add a finishing pass at +5-10 ipm.

# Wood
## 2000 < Janka Hardness < 3000
Really hard wood (Ebony, ipe, hard maple, etc...)

## 1000 < Janka Hardness < 2000
Hardwood (Ash, soft maple, walnut, oak, etc...) 

**Roughing** 1/4 Carbide Spiral Upcut (Whiteside RD2100 or similar): 0.125" stepdown, 20ipm, 14krpm

**Finishing** 1mm ball point tapered spiral (SpeTool R1.0-D1/4 or similar): .012 stepover, 30ipm, 20krpm

## 500 < Janka Hardness < 1000
**Roughing** 1/4 Carbide Spiral Upcut (Whiteside RD2100 or similar): 0.125" stepdown, 25ipm, 14krpm

**Finishing** 1mm ball point tapered spiral (SpeTool R1.0-D1/4 or similar): .018 stepover, 35ipm, 20krpm

## Janka Hardness < 500
Softwood (pine, fir, poplar)

**Roughing** 1/4 Carbide Spiral Upcut (Whiteside RD2100 or similar): 0.125" stepdown, 35ipm, 14krpm

**Finishing** 1mm ball point tapered spiral (SpeTool R1.0-D1/4 or similar): .018 stepover, 40ipm, 20krpm

# Plastic
## HDPE
**Roughing** 1/4 Carbide Spiral Upcut (Whiteside RD2100 or similar): 0.125" stepdown, 25ipm, 14krpm

**Finishing** 1mm ball point tapered spiral (SpeTool R1.0-D1/4 or similar): .018 stepover, 35ipm, 20krpm

# Aluminum
