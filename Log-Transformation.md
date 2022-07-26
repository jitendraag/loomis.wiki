Log transformation is usually applied on Fourier transformed images. I have used the same green bee-eater image and tried multiple constants.

## Command Line

### Original image:
![Original Image](https://lh3.googleusercontent.com/DIAKxZIosiJbja8mdu03rEQ1quk_pBxg9-qHT81Kz3pGUEefqXuTlQSZABJlyGwL2jAgJmtfZhLVSNmZEg_9sDSUYDzMrK5DX40KpLzW09-xnE7weAP4mRmISMbDFhMTSEeClvNaqZ8=w2400)

### Constant = 900:

`$loomis -command log_transformation -levels 900 testdata/green-bee-eater-grayscale.jpg`

![Constant = 900](https://lh3.googleusercontent.com/wh8nZdUDW16v3UgKOaG6xh1Xr0wx9JH1KIU5_dE6byz3LnHZR3KihK3e0Rs_j5FUdAFwapkUzHs2W_6GqWQsXxBRQccwnawLHA0SUZQ4OM77kBbSHqR95nO5SpIPkIZ1z-h62CDQXgk=w2400)


### Constant = 100:
`$loomis -command log_transformation -levels 100 testdata/green-bee-eater-grayscale.jpg`


![Constant = 100](https://lh3.googleusercontent.com/bqcC9-KZzAaodAsgfzAiVynIS5Y_Y3GKXC0aTuM7wNRyKyq6GfZu8NVmyX6BjnXqd5k7LqTpmRbkBYAcpveri-hUl94RdzdEvYuidnfey3O3jVZqQs99PgANYwmJ021ZqVuDrNFO4wA=w2400)

### Constant = 50:

`$loomis -command log_transformation -levels 50 testdata/green-bee-eater-grayscale.jpg`


![Constant = 50](https://lh3.googleusercontent.com/vdgZ53M8kiAcWpc5zlxk4ESu2x1O6IDuMcn5dbwNkKI3gKzBc2-S3g6NObswk4Wd2BuXonv60LPcqzlY2xhOdnRqh_oiViOQ59fi1X8fBkjgIgOY2Et3JVNF0a_Om5Cc3ihigiaqkC0=w2400)

## Library Usage

```
newImage := pkg.LogTransformation(image, constant)

image is of type image.Image
constant is an integer
```