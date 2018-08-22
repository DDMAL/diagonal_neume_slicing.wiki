`Diagonal Neume Slicing` adds one Rodan job

---

## Diagonal Neume Slicing
Given a GameraXML file containing one or many glyphs, separates their appendages through recursive splitting. This is primarily intended for splitting *complex glyphs* into *simple glyphs*. Then it outputs a [`GameraXML`](https://gamera.informatik.hsnr.de/docs/gamera-docs/xml_format.html) file.

The sequence of this automated process is as follows:

  1. Image Rotation  
    * *The input image is copied and rotated clockwise by a given angle*


  2. Diagonal Projection  
    * *For each row in the y dimension and column in the x dimension, the number of black pixels present are returned as 1-D arrays*


  3. Slice Discovery  
    * *Local minima in each projection correlate to ideal candidates for slices. These extrema are then processed and ranked based on the user's settings.*


  4. Splitting  
    * *The best slice is rotated back onto the original image and the diagonal cut is made*


  5. Recursion  
    * *Steps 1-4 are recursively run on each resulting connected component until no more slices can be found*

### Inputs
**GameraXML** - a `GameraXML` file

### Outputs
**GameraXML** - a `GameraXML` file

### Settings
**Smoothing** - *How much convolution to apply to pixel projections*  
Linear convolution can be applied to the pixel projections used to find slices. This filters out smaller extremas that are less indicative of an overall trend. This is done through [numpy](http://www.numpy.org/)'s `convolve` function. More smoothing will result in fewer but better slices and vice versa. Smoothing is most useful for images that are noisey or distorted.

A value of 1 is equivalent to applying no convolution. High values above 10 can drastically affect the accurate position of slices and sometimes return none at all.

|  Type   | Min | Max | Default |
|:-------:|:---:|:---:|:-------:|
| Integer |  1  | 20 | 1 |

**Minimum Glyph Size** - *The minimum size in pixels a glyph can be*  
Any glyph whose width `ncols` or height `nrows` is less than this value are simply thrown out and not included in the output. This is useful for quickly dealing with messy layers full of specs, noise, and other misclassified layer errors.

|  Type   | Min | Max | Default |
|:-------:|:---:|:---:|:-------:|
| Integer | 0 | 2000 | 0 |

**Maximum Recursive Cuts** - *The maximum number of cuts a glyph can undergo*  
It's important to distinguish that this does not determine the number of cuts that will be applied to each input glyph. If no slices are found, the image is returned unprocessed.

|  Type   | Min | Max | Default |
|:-------:|:---:|:---:|:-------:|
| Integer | 1 | 100 | 10 |

**Angle** - *The angle of rotation applied to the image*  
Different angles might result in cleaner cuts for some types of neumes. If the results of diagonal slicing constantly cut off edges close to split positions, this might be worth experimenting with.  

|  Type   | Min | Max | Default |
|:-------:|:---:|:---:|:-------:|
| Integer | 0 | 90 | 45 |

**Minimum Slice Spread** - *The minimum spread from valley to peak a slice must have*  
During the projection processing stage, minima are only considered slices if the relatve distance between them and the lower of their two neighbouring maxima is greater than some proportion of the maximum value of the projection.

Lowering this value will result in more slices, whereas increasing it will prevent more slices between thiner/shorter glyph pieces.

|  Type   | Min | Max | Default |
|:-------:|:---:|:---:|:-------:|
| Float | 0.0 | 1.0 | 0.3 |

**Low Valley Threshold** - *Only enables cuts with minima below the threshold*  
This value is related to the maximum value of the projection. Setting this at 1 effectively turns the threshold off.

|  Type   | Min | Max | Default |
|:-------:|:---:|:---:|:-------:|
| Float | 0.0 | 1.0 | 1.0 |

**Minimum Segment Length** - *Minimum number of projection values that must exist between extrema*  
After projections are found, extrema are found by splitting the resulting 1-D array into many arrays everytime the contour of the values change. By setting the minimum segment length above 0, one can prevent extrema from being discovered if they lie within that many pixels of another extrema. This is useful for preventing tight cuts too close together.

This value is in number of pixels.


|  Type   | Min | Max | Default |
|:-------:|:---:|:---:|:-------:|
| Integer | 0 | 9999999 | 5 |

**Slice Prioritization** - *Prioritize cuts in one dimension over cuts in the other, or pick the overall best slice from both*  
After processing extrema from the horizontal and vertical projection of the rotated image, there are two lists of slice candidates for each axes, slices ranked internally by their spread. The choice here determines how these two lists are compared and which cut is ultimately chosen.

| | |
| :-: | :-|
| `None` | Both lists are weighted equally and the slice with the largest spread amongst either list is chosen |
| `Horizontal` | If any horizontal slices exist, they will be preferred to any vertical slice |  
| `Vertical` | If any vertical slices exist, they will be preferred to any horizontal slice |  
| `Multi-Cut` | If one list has more slices than the other, that list's best slice will be chosen first |

For square note neume notation, where time consistently moves from left to right, `Vertical` tends to give the best results. This is because it is more likely to have the same pitches multiple times, rather than stacked notes existing at the same moment. Overall, this choice determines the ordering for which splits are made.  

|  Type   | Options | Default |
|:-------:|:---:|:-------:|
| Choice | [`None`, `Horizontal`, `Vertical`, `Multi-Cut`] | `Vertical` |

---
