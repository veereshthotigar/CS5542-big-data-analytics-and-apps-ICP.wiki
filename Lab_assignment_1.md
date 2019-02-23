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
Basic NLP (Tokenization, Lemmatization) on top of image captions, the images Statistics based on each word after the processing, images based on words in project theme and perform SIFT Feature Extraction.

## Approach:
- Used Stanford education NLP library to perform Tokenization, Lemmatization
- Used SIFT feature extraction

## Code explanation:

- For Tokenization, Lemmatization

`//Reading a file
File captions = new File("/home/vthotigar/Flickr8k/token.txt");
BufferedReader bf = new BufferedReader(new FileReader(captions));
String caption;`

` // this is the text of the token
String word = token.get(CoreAnnotations.TextAnnotation.class);
 // this is the POS tag of the token
String lemma = token.get(CoreAnnotations.LemmaAnnotation.class);`

`//image copy
         if(lemma.equals("chair")){
                            Pattern pattern = Pattern.compile("[0-9a-z_]*.jpg");
                            Matcher matcher = pattern.matcher(caption);
                            if (matcher.find()){
                                chairImageList.add(matcher.group(0));
                                Path temp = Files.copy(Paths.get("/home/vthotigar/Flickr8k/Flicker8k_Dataset/" + matcher.group(0)), Paths.get("/home/vthotigar/Flickr8k/data/chair/" + matcher.group(0)), REPLACE_EXISTING);
                            }
                        }
                        if(lemma.equals("headphone")){

                            Pattern pattern = Pattern.compile("[0-9a-z_]*.jpg");
                            Matcher matcher = pattern.matcher(caption);
                            if (matcher.find()){
                                hpImageList.add(matcher.group(0));
                                Path temp = Files.copy(Paths.get("/home/vthotigar/Flickr8k/Flicker8k_Dataset/" + matcher.group(0)), Paths.get("/home/vthotigar/Flickr8k/data/headphone/" + matcher.group(0)), REPLACE_EXISTING);


                            }
                        }
                        if(lemma.equals("saxophone")){

                            Pattern pattern = Pattern.compile("[0-9a-z_]*.jpg");
                            Matcher matcher = pattern.matcher(caption);
                            if (matcher.find()){
                                spImageList.add(matcher.group(0));
                                Path temp = Files.copy(Paths.get("/home/vthotigar/Flickr8k/Flicker8k_Dataset/" + matcher.group(0)), Paths.get("/home/vthotigar/Flickr8k/data/saxophone/" + matcher.group(0)), REPLACE_EXISTING);

                            }
                        }`

- Sift feature extraction code
`sift = cv2.xfeatures2d.SIFT_create()
kp, des = sift.detectAndCompute(img_building, None)
img_kp = cv2.drawKeypoints(img_building, kp, img_building)

plt.figure(figsize=(15, 15))
plt.imshow(img_kp); plt.show()`

## Output:

-Image statistics
![Statistics](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_1/ScreenShots/image_statistics.png)

-Sift feature extraction for caption containing a token "chair"
![chair](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_1/ScreenShots/sift_chair.png)

-Sift feature extraction for caption containing a token "headphone"
![headphone](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_1/ScreenShots/sift_headphone_1.png)

-Sift feature extraction for caption containing a token "saxophone"
![saxophone](https://github.com/veereshthotigar/CS5542-big-data-analytics-and-apps-ICP/blob/master/Lab_1/ScreenShots/sift_saxphone_1.png)

## YouTube Link:

[Lab Assignment 1 video demonstration]( https://www.youtube.com/watch?v=4Hz0yCaqjYI )

## References:

* https://umkc.box.com/s/jr26mqyhwtrlbbwaoldmlut3wu9xbby9

