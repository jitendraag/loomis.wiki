##Command Line

NOTE: This doesn't work as expected yet. When 2 intensity levels are selected, this method should generate a binary image with black and white but the way I have reduced intensity levels, the whole image turns dark.

### Original image:
![Original Image](https://lh3.googleusercontent.com/DIAKxZIosiJbja8mdu03rEQ1quk_pBxg9-qHT81Kz3pGUEefqXuTlQSZABJlyGwL2jAgJmtfZhLVSNmZEg_9sDSUYDzMrK5DX40KpLzW09-xnE7weAP4mRmISMbDFhMTSEeClvNaqZ8=w2400)

###64 levels:

`$loomis -command intensity_levels -i testdata/green-bee-eater-grayscale.jpg -levels 64`

![64 Intensity Levels](https://lh3.googleusercontent.com/hH5IMfCJqOr7-BuQGFlu4bw3GVluk8tn9Vmi72kW2GqQLMSbdjWaSDPcS6a27YRq2Iw61pY85Q7rg4oOupQFoXmHMJnHyR1forngVLq9g8KT7xhAYiFjwSSBffwtawx9sgvkh06m4y8=w2400)


###128 levels:
`$loomis -command intensity_levels -i testdata/green-bee-eater-grayscale.jpg -levels 128`

![128 Intensity Levels](https://lh3.googleusercontent.com/LpdnInqBYRtTJ2H9eGIqQlNeiHSTYao6mYfQsOWyjqAMTBxOhRS_rmImwqEINYwLcqCD38oDkRSYRmXyDYj-bqnU9M1A2NOjOqlg8Y-ycZcJjjMpoIv5SQtyZxYOcqRsKnDoxnDq0w4=w2400)

##Library Usage

```
newImage := pkg.ReduceIntensityLevels(img, levelCount)

image is of type image.Image
levelCount is an integer between 2 and 128 (stick to power of 2)
```