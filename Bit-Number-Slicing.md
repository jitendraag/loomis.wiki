We set the given bit to zero (for all pixels) with this method. This is different from [bit plane slicing](https://github.com/jitendraag/loomis/wiki/Bit-Plane-Slicing) where multiple bits were set to zero

## Command Line

### Original image:
![Original Image](https://lh3.googleusercontent.com/DIAKxZIosiJbja8mdu03rEQ1quk_pBxg9-qHT81Kz3pGUEefqXuTlQSZABJlyGwL2jAgJmtfZhLVSNmZEg_9sDSUYDzMrK5DX40KpLzW09-xnE7weAP4mRmISMbDFhMTSEeClvNaqZ8=w2400)

### 2nd bit:

`$loomis -command bitnumber_slicing -bit 2 testdata/green-bee-eater-grayscale.jpg`

![2nd bit](https://lh3.googleusercontent.com/CzWlcnnw6eFecsCj_r48NRGvCfli7G-ijZf0nijgkHKOISYFb3-ZJZsxJCGjkES-d1-suKeX5z6kkv6opZOw7WO7HbfQhMtYQXCqzUBnjhhc8PARZIgtUN9W47nSf9a9mbSxhts8hRs=w2400)

NOTE: Setting the third bit to zero seems to be losing more information than setting both 1 and 0 to zero. There may a bug in one of the implementations.

### 4th bit:

`$loomis -command bitnumber_slicing -bit 4 testdata/green-bee-eater-grayscale.jpg`

![4th bit](https://lh3.googleusercontent.com/vgXZMawqUM5_XCoNAFHpUvnY-Cizyl40aoWOr0amWftjN74GmhlvTIdSpMu2-10Lf4UZVhThe-XfhdO_wtkKG9qRcTTGYkSUNAwG-losJdykCOzY8HCyBOuah-wMvW8nvO95cOCwEm8=w2400)

### 7th bit:

`$loomis -command bitnumber_slicing -bit 7 testdata/green-bee-eater-grayscale.jpg`

![7th bit](https://lh3.googleusercontent.com/Z1BXxyekiIwOlcWtS9tSWMX41QAZTnK7Uh0DHNUaQi5elmnWFoWKbDGJ5vBiexxbZ8gGUSLWV_mmZOEg8zHNVWnMUe89v0bM3MajsGrB1LBYK2klHnyQBbunHBq4AEfVart3K-_scV0=w2400)

## Library Usage

```
newImage := pkg.BitPlaneSlicingBitNumber(image, bitNumber)

image is of type image.Image
numberOfBits is a number between 0 and 7 representing the bit that will be set to zero
```