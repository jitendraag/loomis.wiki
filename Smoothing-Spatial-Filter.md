## Command Line

### Original image:
![Original Image](https://lh3.googleusercontent.com/DIAKxZIosiJbja8mdu03rEQ1quk_pBxg9-qHT81Kz3pGUEefqXuTlQSZABJlyGwL2jAgJmtfZhLVSNmZEg_9sDSUYDzMrK5DX40KpLzW09-xnE7weAP4mRmISMbDFhMTSEeClvNaqZ8=w2400)

### 5x5 uniform mask:

`$~/go/bin/loomis -command smooth_spatial -i testdata/green-bee-eater-grayscale.jpg`

Only 5x5 uniform mask is supported by command line at the moment

![5x5 uniform mask](https://lh3.googleusercontent.com/hW9769LcE6sXm9XvyOtMGCOD1POXLOds0Rr8mWZJH-6myOmc1HECXSYrBLwxKFrTTqidXp_FCDOf9kPD_PgaL9ENSqb0ngCjG2Y2KjwW8xp_D_SspjLNnFInleA6sh8binfEMJhLs58=w2400)


### 3x3 weighted mask:

![3x3 weighted mask](https://lh3.googleusercontent.com/QDdkvM1PjLzkicJ7wtoUqp-At3ywZ09nM5d2gcnxK_mASWoevHlj52VV_qXqsSQREmIDdZ6oPSKxE5iduXdko-PEzVghLJ1WPs2LbFOtZ50O0THtd_XRnz7YGQUCGb9Kv066PDit_hs=w2400)


## Library Usage

```
newImage := pkg.SmoothingSpatialFilter(image, pkg.ThreeByThreeWeighted)

image is of type image.Image
second argument is a mask (samples below)
```

## Masks:

**3x3 uniform mask - ThreeByThreeUniform**

| Pixel         | Values        | Cell  |
| ------------- |---------------| ------|
| 1             | 1             | 1     |
| 1             | 1             | 1     |
| 1             | 1             | 1     |


**5x5 uniform mask - FiveByFiveUniform**

| Pixel         | Values        | Cell  | Values        | Cell  |
| ------------- |---------------| ------|---------------|-------|
| 1             | 1             | 1     | 1             | 1     |
| 1             | 1             | 1     | 1             | 1     |
| 1             | 1             | 1     | 1             | 1     |
| 1             | 1             | 1     | 1             | 1     |
| 1             | 1             | 1     | 1             | 1     |

**3x3 weighted mask - ThreeByThreeWeighted**

| Pixel         | Values        | Cell  |
| ------------- |---------------| ------|
| 1             | 2             | 1     |
| 2             | 4             | 2     |
| 1             | 2             | 1     |