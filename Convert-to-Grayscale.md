The input file in this case is a color image and it gets converted to a grayscale image

## Command Line

### Original image:
![Original Image](https://lh3.googleusercontent.com/lAXmQ1FLVhHswps_dixQHIXRFc4tS8j2hx7dB7EdRvNBfiPQAwIhfagbLHz2lee-7l3ZWpyJWnTt0En_Q58KKjE1xbvPUIiwA3MldFvBEHBiseKpQVNFxF1pGLJ5NYfjfgaLKdgo5-c=w2400)

### Convert to grayscale:

`$loomis -command gray -i testdata/green-bee-eater-color.jpg`

### Grayscale image:
![Grayscale Image](https://lh3.googleusercontent.com/DIAKxZIosiJbja8mdu03rEQ1quk_pBxg9-qHT81Kz3pGUEefqXuTlQSZABJlyGwL2jAgJmtfZhLVSNmZEg_9sDSUYDzMrK5DX40KpLzW09-xnE7weAP4mRmISMbDFhMTSEeClvNaqZ8=w2400)

## Library Usage

```
newImage := pkg.ConvertToGrayscale(imgage)

image is of type image.Image
```