# EasyPrinter

## *** A CoreXY 3D printer based on simplicity ***
This 3D printer has interchangeable toolheads and a flying gantry. 

It utilizes the CoreXY mechanism for smooth and fast 3D printing. 

## Features

- CoreXY motion mechanism 
- around 250 mm of build volume in X, Y, and Z axes 
- Focus on simplicity. 
- Used the parts similar to Voron 2.4 to avail the usage of its kits with this.
- Sherpa Mini Extruder and X1C Hotend 
- MGN12H linear rails for smooth motion 
- Geared Z-axis for smooth motion in the Z-axis 

## ***Assembly***
 
![alt text](Images/Assembly.png)
## Belt Path

![alt text](Images/belt.png)


## Why it was made?
This Project was made for Fabricate YSWS in Hack Club ( THANK YOU HACK CLUB <3 )

## HOW TO BUILD THIS PROJECT:  
Easy Peasy.
- Order the parts from the BOM 
- Assemble the parts using screws and other parts by taking the CAD model as a reference. 
- Do the wiring carefully. 
- Assemble the tool head. 
- Upload the firmware of your choice. klipper or marlin
- Do some calibration and printing tests. 
- ITS READYYYYYYYYYYYYYYYYYYYYYY!

## AI usage 
AI used to learn concepts. 


## CREDITS:
- Autodesk Fusion 
- Voron 2.4 
- Simple Core 3D Printer by rolahaun
- Monolith gantry system 


## Draft Bom

| Part                                                                       | Type | Quantity | Unit price (INR) | Line total (INR) | Link                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Vendor            | Funding | Notes |
|----------------------------------------------------------------------------|------|----------|------------------|------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|---------|-------|
| 2020 aluminium extrusions                                                  | Part | 1        | 4000.00          | 4000.00          | https://www.3dprintronics.com/extrusions                                                                                                                                                                                                                                                                                                                                                                                                                        | 3D Printronix     | Grant   |       |
| 3D touch auto bed leveling probe                                           | Part | 1        | 1189.00          | 1189.00          | https://robocraze.com/products/3d-touch-auto-leveling-sensor-for-3d-printers?variant=42951184941280&country=IN&currency=INR&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&campaignid=22271813913&adgroupid=&keyword=&device=c&gad_source=1&gad_campaignid=22271815110&gbraid=0AAAAADgHQvbmonGkQJr32RH9m_tFEbCby&gclid=Cj0KCQiAxbjZBhCtARIsAKOx9-78Ecd3SwO_UNsEYc9tPhZjwupp5NEHHSTbWIPbDaODEkkmx2eu3BUaAuqaEALw_wcB | Robocraze         | Grant   |       |
| Octopus board plus TMC2209 drivers combo                                   | Part | 1        | 9500.00          | 9500.00          | https://biqu.equipment/products/bigtreetech-octopus-pro-v1-0-chip-f446?variant=40144817979490                                                                                                                                                                                                                                                                                                                                                                   | biqu equipment    | Grant   |       |
| Sherpa Mini extruder                                                       | Part | 1        | 3000.00          | 3000.00          | https://www.alibaba.com/product-detail/Trianglelab-All-Metal-Sherpa-Mini-10_1601589754218.html?spm=a2700.prosearch.normal_offer.d_image.442367af9rN6nn&priceId=2311b0f4d6794859973ef7b515999f5b                                                                                                                                                                                                                                                                 | Alibaba           | Grant   |       |
| Bambu x1c nozzle                                                           | Part | 1        | 3230.00          | 3230.00          | https://robu.in/product/bambu-lab-complete-hotend-assembly-with-hardened-steel-nozzle-0-8mm-for-x1c/                                                                                                                                                                                                                                                                                                                                                            | robu              | Grant   |       |
| 24 V power supply                                                          | Part | 1        | 2185.00          | 2185.00          | https://amzn.in/d/0gpJhEz2                                                                                                                                                                                                                                                                                                                                                                                                                                      | Amazon            | Grant   |       |
| 5 V power supply                                                           | Part | 1        | 1000.00          | 1000.00          | https://probots.co.in/apv-25-12-mean-well-smps-12v-2-1a-25-2w-led-power-supply-12.html?gad_source=1&gad_campaignid=15283483193&gbraid=0AAAAADyryWTXgFdbnbG-0DWN4aBh6_Wgo&gclid=Cj0KCQiAxbjZBhCtARIsAKOx9-4XiSAK4eftNLdF1Oo-wGOI1eAT3GvWvK-9FtoMF98KeHfJiOMTvPwaAkgYEALw_wcB                                                                                                                                                                                     | Pro bots          | Grant   |       |
| Raspberry Pi 3B Plus                                                       | Part | 1        | 5000.00          | 5000.00          | https://robocraze.com/products/3d-touch-auto-leveling-sensor-for-3d-printers?variant=42951184941280&country=IN&currency=INR&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&campaignid=22271813913&adgroupid=&keyword=&device=c&gad_source=1&gad_campaignid=22271815110&gbraid=0AAAAADgHQvbmonGkQJr32RH9m_tFEbCby&gclid=Cj0KCQiAxbjZBhCtARIsAKOx9-78Ecd3SwO_UNsEYc9tPhZjwupp5NEHHSTbWIPbDaODEkkmx2eu3BUaAuqaEALw_wcB | Robocraze         | Grant   |       |
| MM linear rails                                                            | Part | 7        | 1128.00          | 7896.00          | https://robokits.co.in/mechanical-parts/cnc-router-xyz-axis-part/astro-lm-guide-rail-block/lm-guideways-miniature-linear-guide-linear-slider-400mm-mgn12-mgn12h?cPath=448_955&                                                                                                                                                                                                                                                                                  | RoboKids India    | Grant   |       |
| 4010 blower fans                                                           | Part | 2        | 250.00           | 500.00           | https://robu.in/product/4010-24v-hotend-blower-fan/?gad_source=1&gad_campaignid=17427803012&gbraid=0AAAAADvLFWeDbYxscuvikaR3wFYtAhVEQ&gclid=CjwKCAiA_vPYBhA4EiwAiexW8mtalNKdmirwwiK2EhWuJIoq1qcBDBNkUutKLoy0-oAvPHZGd27qsxoCNX8QAvD_BwE                                                                                                                                                                                                                         | Robu              | Grant   |       |
| Extrusion accessories                                                      | Part | 1        | 3000.00          | 3000.00          | https://www.3dprintronics.com/extrusions                                                                                                                                                                                                                                                                                                                                                                                                                        | RoboKits          | Grant   |       |
| Screws and bolts rough quantity                                            | Part | 1        | 1500.00          | 1500.00          | https://onlyscrews.in/pages/hex-allen                                                                                                                                                                                                                                                                                                                                                                                                                           | Only screws.      | Grant   |       |
| pulleys                                                                    | Part | 1        | 2000.00          | 2000.00          | https://www.3dprintronics.com/extrusions                                                                                                                                                                                                                                                                                                                                                                                                                        | Multiple sources  | Grant   |       |
| Gantry flanged bearings                                                    | Part | 2        | 1550.00          | 3100.00          | https://amzn.in/d/095C4qUN                                                                                                                                                                                                                                                                                                                                                                                                                                      | Amazon            | Grant   |       |
| Aluminium plate and PEI sheet                                              | Part | 1        | 5000.00          | 5000.00          | https://www.alibaba.com/product-detail/Trianglelab-All-Metal-Sherpa-Mini-10_1601589754218.html?spm=a2700.prosearch.normal_offer.d_image.442367af9rN6nn&priceId=2311b0f4d6794859973ef7b515999f5b                                                                                                                                                                                                                                                                 | Alibaba and local | Grant   |       |
| Stepper motors gantry                                                      | Part | 2        | 1000.00          | 2000.00          | https://robocraze.com/products/17hs4401s-nema-17-stepper-motor?variant=40193555300505&country=IN&currency=INR&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&campaignid=22271813913&adgroupid=&keyword=&device=c&gad_source=1&gad_campaignid=22271815110&gbraid=0AAAAADgHQvbmonGkQJr32RH9m_tFEbCby&gclid=Cj0KCQiAxbjZBhCtARIsAKOx9-7ssS-hHKsneA641HW5nQwsxlpI5rD129iLkxkmca4Wo1_TUw28VooaAgO5EALw_wcB               | robocraze         | Grant   |       |
| Stepper motors, Z-axis                                                     | Part | 4        | 534.00           | 2136.00          | https://robocraze.com/products/17hs4401s-nema-17-stepper-motor?variant=40193555300505&country=IN&currency=INR&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&campaignid=22271813913&adgroupid=&keyword=&device=c&gad_source=1&gad_campaignid=22271815110&gbraid=0AAAAADgHQvbmonGkQJr32RH9m_tFEbCby&gclid=Cj0KCQiAxbjZBhCtARIsAKOx9-7ssS-hHKsneA641HW5nQwsxlpI5rD129iLkxkmca4Wo1_TUw28VooaAgO5EALw_wcB               | robu              | Grant   |       |
| Table and miscellaneous purchases [added a random link as a placeholder. ] | Part | 1        | 10000.00         | 10000.00         | https://onlyscrews.in/pages/hex-allen                                                                                                                                                                                                                                                                                                                                                                                                                           | nil               | Grant   |       |
| Total                                                                      |      |          |                  | 66236.00         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |                   |         |       |
