Gaussian is probably one of the most used smoothing filter

## Command Line

### Original image:
![Original Image](https://lh3.googleusercontent.com/DIAKxZIosiJbja8mdu03rEQ1quk_pBxg9-qHT81Kz3pGUEefqXuTlQSZABJlyGwL2jAgJmtfZhLVSNmZEg_9sDSUYDzMrK5DX40KpLzW09-xnE7weAP4mRmISMbDFhMTSEeClvNaqZ8=w2400)

### 5x5 mask, 1st standard deviation:

`$loomis -command gaussian_spatial -i testdata/green-bee-eater-grayscale.jpg`

Only the 5x5 size mask where sigma=1 is supported by the command line at the moment

![5x5, sigma = 1](https://lh3.googleusercontent.com/gV9NDIKiJyum76mXvD00jvjJ9h7ZF2C60LE58HeNvMjp4_EO3lonPwYWZamZXjhr-DVR977xm35vdA_-bExi7eZxzKfsbvo4ZOVEI_mFw-6hcsyEj43frmU9S5B9_3Q8zMaAqxw60Vo=w2400)

## Library Usage

```
newImage := pkg.GaussianSpatialFilter(image, pkg.GaussianFiveByFiveSigmaOne)

image is of type image.Image
second argument a 5x5 gaussian mask. 3x3 masks and other sigma masks can be made and supplied too
```