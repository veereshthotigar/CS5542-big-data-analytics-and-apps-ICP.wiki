# Team Details:
1. Name: Veeresha Thotigar
2. Class ID: 26
3. Mail Id: vmt9mm@mail.umkc.edu

1. Name: Sai Sampath Kumar Raigiri
2. Class Id: 22
3. Mail Id: srtwr@mail.umkc.edu

### Objective:
Creating our own hybrid model (SIFT and CNN) to extract features from the image dataset and using NLTP to generate image captions based on key descriptors, features extracted. 


## Approach:
 - Extracted the key descriptors and features on the whole dataset
 - Built the vocabulary from the token dataset
 - Model is trained on the training data set
 - Captions had been generated on the training dataset
 - Tested the model

## Dataset explanation:

Downloaded the Flicker30K dataset, using NLTP filtered the keywords like chair, dress, and hat.
* Chair - 800
* Dress - 3796
* Hat - 2736

Later on, the dataset is resampled to training and test dataset

# Image Caption Generator

### Feature extraction

- Code

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_4/screenshots/extractfeatures_1.png)

- Output

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_4/screenshots/feature_extraction_3.png)

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_4/screenshots/feature_extraction_2.png)

### Generate Descriptions

- Code

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_4/screenshots/descriptions_1.1.png)

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_4/screenshots/descriptions_1.2.png)

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_3/screenshots/descriptions_1.3.png)

- Output

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_4/screenshots/descriptions_2.png)

### Model Training

- Code

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_4/screenshots/model_train_1.1.png)

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_4/screenshots/model_train_1.2.png)

- Output

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_4/screenshots/model_train_2.png)

### Caption generator

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_4/screenshots/caption_generator_2.png)

### Evaluation

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_4/screenshots/evaluation_2.png)


## References:

* Show and Tell Model Tutorial PPT : https://umkc.box.com/s/d64c1wkij58xbw7xsrvvmsc7nr4h68ow
* Show and Tell Model Source Code : https://umkc.box.com/s/6oxwvogjtbr6pvdvbhohon2twp4fv3r6