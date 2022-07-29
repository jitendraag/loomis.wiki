## Command Line

### Original image:
![Original Image](https://lh3.googleusercontent.com/DIAKxZIosiJbja8mdu03rEQ1quk_pBxg9-qHT81Kz3pGUEefqXuTlQSZABJlyGwL2jAgJmtfZhLVSNmZEg_9sDSUYDzMrK5DX40KpLzW09-xnE7weAP4mRmISMbDFhMTSEeClvNaqZ8=w2400)

### Median order:

`$loomis -command nonlinear_smooth_spatial -i testdata/green-bee-eater-grayscale.jpg`

Only the median order mask and window size 5 is supported by the command line at the moment

![Median order](https://lh3.googleusercontent.com/dgkmQMSbn6vqPv9I81Wv3mFeE75n1M9u7YGsqoLmlZKsEbMfynIfuPN0TGjZQlB-xskDu7I9tl0e6vNHy0Ff5NAIPFoXkmayIBOoSqnTWmniBdVeXx8m0Zii-fDfQFbRkKbcbVKfXJo=w2400)

### Max order:

![Max order:](https://lh3.googleusercontent.com/5FUBsuScG1vhwup_fxFnjTcIu2DOqXVup-pSLiC1qZzp0NPwmtstTVc2mKfN_CQdiWa3myhviFHfPMKMPGiIva7lqHS_QQTUFp13mMmBxyCr5Xh0ZhCf42Inkz2K6sF8Jkh3NxGnLS4=w2400)

### Min order:

![Min order:](https://lh3.googleusercontent.com/-tRvex5vLcV71or56B-BroxIbA6obwcjiEVf9AXmiq3225T_O2Kj74gdBNBl1_o-klmTsEeyUu3FgRbsrU2aXDD6Q4JATFtqtaoISYbK0TYXfsxTdM1w5d0PJZ2aTsimqgCF5Lhgaqo=w2400)

## Library Usage

```
newImage := pkg.NonlinearSmoothingSpatialFilter(image, 5, pkg.MedianOrder)

image is of type image.Image
second argument is a window size.
third argument is a mask with 'order' algorithms like Median, MinOrder, MaxOrder
```