## Command Line

### Original image:
![Original Image](https://lh3.googleusercontent.com/DIAKxZIosiJbja8mdu03rEQ1quk_pBxg9-qHT81Kz3pGUEefqXuTlQSZABJlyGwL2jAgJmtfZhLVSNmZEg_9sDSUYDzMrK5DX40KpLzW09-xnE7weAP4mRmISMbDFhMTSEeClvNaqZ8=w2400)

### Histogram for original image:
![255 Intensity Levels Histogram](https://lh3.googleusercontent.com/DblW7nAp6TH83KPeYFBg3x-5ROS6USsPeYAX_3krthula8wJwPd7w_6XBsRzGuVyFrsxhn4HWaxczvm6JSMsrwtP2WDCe-Pqyda-M2j7hnmMyQ-XLM5txK9AfKbVxysKiEwLVHx9-5g=w2400)

### Histogram equalized image:

`$loomis -command histequalisation -i testdata/green-bee-eater-grayscale.jpg`

![Histogram Equalized image](https://lh3.googleusercontent.com/XIDazx3atrd6oqiIIj6J6Uj0WH08MexYBWG4nU8HOhsXoDM9K7Yz5asleJDW6ZrERNAC5LFV8rQu2VI8QHv1tPIHd2ubCA9Ni2jLTgl88eHQ5WpDRnu5dX7feHQ5ZNpmQCY7gbQWsa8=w2400)

### Equalized histogram:

![Equalized histogram](https://lh3.googleusercontent.com/1JzJ70hcaPLNuwW_Yv6xCQ9Qj_o49CbyEWRqyxaADEfL-GtACv64lqN1ykfkzFmEwqPH8IskiQphWh7FkXe1sX0mQx_ua2v0Pig-4DwechYm9FY3K96c7vOw942VAFQF6N0dE6K65Ag=w2400)

NOTE: I don't fully understand the peaks on either end of the histogram here. Might be a bug

## Library Usage

```
newImage := pkg.HistogramEqualisation(image)

image is of type image.Image
```