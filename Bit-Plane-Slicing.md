We set the given number of least significant bits to zero with this method.

## Command Line

### Original image:
![Original Image](https://lh3.googleusercontent.com/DIAKxZIosiJbja8mdu03rEQ1quk_pBxg9-qHT81Kz3pGUEefqXuTlQSZABJlyGwL2jAgJmtfZhLVSNmZEg_9sDSUYDzMrK5DX40KpLzW09-xnE7weAP4mRmISMbDFhMTSEeClvNaqZ8=w2400)

### 2 bits:

`$loomis -command bitplane_slicing -bits 2 testdata/green-bee-eater-grayscale.jpg`

![2 bits](https://lh3.googleusercontent.com/_Foc5mMV4dMU-rDlnrNGGMalKUrC1mwRw5LkM2vUcr1q2eoxuR7MGPVBLwQJ8X6U6ZS_-X1SE0fe3sMUYvSYxThsG9f_00sP4EUf5qKqyshG9wcXVxMFG7IvniEbx2FJF_Bpv4q3xP8=w2400)


### 4 bits:

`$loomis -command bitplane_slicing -bits 4 testdata/green-bee-eater-grayscale.jpg`

![4 bits](https://lh3.googleusercontent.com/9o7lqYrZyKmr8cdODclo_YOtbw2ywYW1IqGSJ-eIr3n1S1OIOH8jop1hvyqMd58AA_mZ-2BEeWdutJbZpWR6qM546Ao0DlJNpKyugi8GX0gECPXk2W7JcncvekTyTakyitnucs6w-WE=w2400)

### 7 bits:

`$loomis -command bitplane_slicing -bits 7 testdata/green-bee-eater-grayscale.jpg`

![7 bits](https://lh3.googleusercontent.com/Q3JNTwGoUzTX0WBbL15FVUTWXVfV8XaME4LML9qND-EHEQ0lTujbFV-gmwFFTa04c58-JnjPSdPJGCvoWFlZIDXH5bUbv2W5u68VxBLfRSRwCKjmYWJmPvsJ7NpZkwxJ4AHJ25k9Ke0=w2400)

## Library Usage

```
newImage := pkg.BitPlaneSlicing(img, numberOfBits)

image is of type image.Image
numberOfBits is a number between 1 and 7 representing number of bits
```