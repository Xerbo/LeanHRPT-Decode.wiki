![LeanHRPT logo](https://i.ibb.co/sFsw2v1/logo-main.png)

# Presets

Presets in LeanHRPT refer to mathematical expressions constructed using muparser that are used to calculate an output image from a series of different inputs. This gives the user an ability to create images that are more complex than what basic RGB compositing would normally allow without having to further put the data through another software like GIMP or Photoshop.

This page will focus on describing the default presets included with LeanHRPT. To learn about the expression syntax and how to make your own, see the [Custom presets](https://github.com/Xerbo/LeanHRPT-Decode/wiki/Custom_Presets) page.

## NIR - False color Near-Infrared

The NIR preset maps a visible red and a near-infrared band into an RGB composite. As it is applicable to all four HRPT satellite types, it is often considered to be the default false color composite for HRPT _(and LRPT)_.

NOAA/POES, Meteor-M, MetOp, FengYun-3;  
`rgb(ch2, ch2, ch1)`

## SWIR - False color Shortwave-Infrared

Similar to NIR, uses a shortwave-infrared band together with near-infrared and visible red to create an RGB composite. Provides more pleasing land color. A side effect of the SWIR preset is that some clouds gain a cyan tint which may be unwanted.

NOAA/POES, Meteor-M, MetOp;  
`rgb(ch3, ch2, ch1)`

FengYun-3;  
`rgb(ch6, ch2, ch1)`

## WA - False color Water Absorbtion band

Comparable to SWIR. Uses a shorter wavelength band on the border of NIR and SWIR that resolves clouds and land differently which may be desirable in certain situations.

FengYun-3 only;  
`rgb(ch10, ch2, ch1)`

## RGB - Visible light color

Maps three visible light bands of the imager directly onto the according RGB channels of the image.

FengYun-3 only;  
`rgb(ch1, ch9, ch7)`

## CSWIR - False color Combined Shortwave-Infrared

Combines the NIR and SWIR composites to keep SWIR's different land distinction while eliminating the cyan cloud tint.

NOAA/POES, Meteor-M, MetOp;  
`rgb(max(ch3*0.8,ch2), ch2, ch1)`

FengYun-3;  
`rgb(max(ch6*0.8,ch2), ch2, ch1)`

## NCNIR - Natural Color Near-Infrared

Combines NIR together with visible light bands to create a more pleasing image. Provides better landmass contrast than RGB.

FengYun-3 only;  
`rgb(0.7*ch1+0.3*ch2 , 0.7*ch9+0.3*ch2 , 0.7*ch7+0.3*ch1)`


## NCSWIR - Natural Color Shortwave-Infrared

Combines SWIR together with visible light bands to create a more pleasing image. Provides better landmass contrast than RGB and can be a preferred alternative of NCNIR.

FengYun-3 only;  
`rgb(0.7*ch1+0.3*max(ch6,ch2), 0.7*ch9+0.3*ch2, 0.7*ch7+0.3*ch1 )`

## NDVI - Normalized Difference Vegetation Index

Calculates the vegetation index of the observed land using a visible red band and near-infrared band. The resulting monochrome image indicates denser vegetation as brighter pixels.

NOAA/POES, Meteor-M, MetOp, FengYun-3;  
`bw((ch2-ch1)/(ch2+ch1))`

## NDVI+NIR - Normalized Difference Vegetation Index + False color Near-Infrared

Combines the result of the NDVI expression with NIR false color to provide an image that is better to "look at". The normally green vegetated areas of NIR are exaggerated based on the NDVI formula. Note that this is mainly for informative and aesthetic purposes and not very useful for actual NDVI measurements.

NOAA/POES, MetOp;  
`rgb(ch2,max(ch2,0.2+((ch2-ch1)/(ch2+ch1))),ch1)`

Meteor-M;  
`rgb(ch2,max(ch2,0.3+2*((ch2-ch1)/(ch2+ch1))),ch1)`

FengYun-3;  
`rgb(ch2,max(ch2,0.5*((ch2-ch1)/(ch2+ch1))),ch1)`