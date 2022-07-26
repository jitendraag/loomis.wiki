Power-Law or Gamma Transformation shows completely different treatment for gamma values less than 1 and more than 1

## Command Line

### Original image:
![Original Image](https://lh3.googleusercontent.com/DIAKxZIosiJbja8mdu03rEQ1quk_pBxg9-qHT81Kz3pGUEefqXuTlQSZABJlyGwL2jAgJmtfZhLVSNmZEg_9sDSUYDzMrK5DX40KpLzW09-xnE7weAP4mRmISMbDFhMTSEeClvNaqZ8=w2400)

### Levels = 128, Gamma = 0.8:

`$loomis -command power_law -levels 128 -gamma 0.8 testdata/green-bee-eater-grayscale.jpg`

![Levels = 128, Gamma = 0.8](https://lh3.googleusercontent.com/qSRB_TlO036MWYmIgt--PcCGTFvjp1ySsD92-VCX47wWoUkTnWyhM46vXsiIP29rNP-0G-RxAJY3iXThX_0GwEbIXWmV93WE_JMPs-wHhQA9TOGsbM4d8QlnksN7ahuAdLwn7oUlenE=w2400)


### Levels = 128, Gamma = 2.5:

`$loomis -command power_law -levels 128 -gamma 2.5 testdata/green-bee-eater-grayscale.jpg`

![Levels = 128, Gamma = 2.5](https://lh3.googleusercontent.com/bKe957ybfgPt7Y1cJc_3hPTzLHz_5hmmKYiVY79B1MEF9-ri3OFGLoGN0gBD8QxwNazDYQTVSKd9GqQzZKEe5updVl49D63nsTaZ3u-rEvdWEYFqU7rLZlMT4V4rZBoKDl2-uUa_1yU=w2400)

### Levels = 128, Gamma = 3.5:

`$loomis -command power_law -levels 128 -gamma 3.5 testdata/green-bee-eater-grayscale.jpg`

![Levels = 128, Gamma = 3.5](https://lh3.googleusercontent.com/gpxMVYbxrOIXftjlfzedgEXyQxjEwzcuDCyYA0R2Wvx0mX39mvtl3Cb93V-M2h_jyxGsdEYEi3Bf_jsdd3tYZ1NPLCb_FglHiiCy-DE_1FDYecGL5H26Qet4L_RKJ35qjt32oLGhOX4=w2400)

NOTE: The whitewashing of values at higher gamma tells me there is a scaling bug in my code while handling higher values of intensities after transformation.

## Library Usage

```
newImage := pkg.PowerLawTransformation(image, levels, gamma)

image is of type image.Image
levels is an integer representing number of intensities (2-255)
gamma is a float. Values less than 1 are allowed
```