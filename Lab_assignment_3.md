## Team Details:
**Member 1:**
* Name : Veeresh M Thotigar
* Class ID: 26
* Mail Id: vmt9mm@mail.umkc.edu

**Member 2:**
* Name: Sai Sampath Kumar Raigiri
* Class Id: 22
* Mail Id: srtwr@mail.umkc.edu

### Professor: Dr.Yug Yung Lee.

### Course: CS5542-Big data analytics and applications.

## Objective:

Creating our own Show and Tell Model on the flicker8k dataset and data Analytics based on Unsupervised Learning


## Approach:
 - Extracted the feature on the whole dataset
 - Generated the description from the tokens dataset
 - Trained the model on train dataset
 - Generate the new captions on train data
 - Evaluate the model train and test data
 - K-Means Clustering the dataset ( Data Analytics based on Unsupervised Learning )

## Dataset explanation:

Downloaded the Flicker8k dataset and randomly pooled out 1011 images along with tokens, further it is divided into testing and training data of 308 and 705 respectively.

# Image Caption Generator

### Feature extraction

- Code

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_3/screenshots/extractfeatures_1.png)

- Output

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_3/screenshots/feature_extraction_3.png)

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_3/screenshots/feature_extraction_2.png)

### Generate Descriptions

- Code

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_3/screenshots/descriptions_1.1.png)

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_3/screenshots/descriptions_1.2.png)

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_3/screenshots/descriptions_1.3.png)

- Output

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_3/screenshots/descriptions_2.png)

### Model Training

- Code

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_3/screenshots/model_train_1.1.png)

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_3/screenshots/model_train_1.2.png)

- Output

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_3/screenshots/model_train_2.png)

### Caption generator

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_3/screenshots/caption_generator_2.png)

### Evaluation

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_3/screenshots/evaluation_2.png)

# Data Analytics based on Unsupervised Learning

- Code

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_3/screenshots/kmeans_1.png)

- Output

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_3/screenshots/kmeans_2.png)

![](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_3/screenshots/kmeans_3.png)

## References:

* Show and Tell Model Tutorial PPT : https://umkc.box.com/s/d64c1wkij58xbw7xsrvvmsc7nr4h68ow
* Show and Tell Model Source Code : https://umkc.box.com/s/6oxwvogjtbr6pvdvbhohon2twp4fv3r6
* SciKit Learn ML-Clustering Algorithms : 
https://scikit-learn.org/stable/modules/clustering.html
* Example of Clustering Usage : 
http://tweettopicexplorer.neoformix.com/#n=NYTimes