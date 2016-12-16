##Unnecessarily grumpy intro
Hard to admit it, but our attempt to incentivize projects wasn't as popular as we hoped (if you are among few heroes who jumped in - know that you're awesome). Additionally, HSE CS department forced us to roll some kind of an exam at the end of the course. So here it goes, our kinda-sorta-optional-HSE-exam.

##Rules & grading
Instead of the regular exam with tests and questions, we'd ask you to pick a problem from the list (or suggest your own), develop a solution for that problem and make sure you understand what exactly you wrote and why.

##Skipping the exam
Any person with at least 40 points can skip the examination. If so, no bonus points will be awarded and the [final grade](https://github.com/yandexdataschool/HSE_deeplearning/wiki/Grading#final-grade) will be determined by your score at the course deadline (26 dec 16).

If you already have enough points for A grade __please do skip the exam__ even if you feel masochistic. There are bound to be more productive ways to spend your time. Consider ICLR workshops :)

##Grading
Baseline for working solution is 10pts, explaining basics of how you made it is +5pts, up to +5pts for answering questions on it, which adds up to 20pts.

Any clever tricks, useful (not just nice) visualizations and creativity will result in some bonus points, at approximately the same rate as in homework assignments.

##What is a good solution
Any self-respecting solution
* Should solve the problem you picked, not something else :) 
* Should evaluate quality in some way (even for generative models, at least evaluate test loss and give samples)
* Should have an applier notebook/app that uses pre-trained model
* Should be explainable by you in under 10 minutes (russian or english, no preference)
* Should either attempt or provide motivation for not attempting the relevant approaches covered in the base _practical_ assignments course.
* Should at least attempt deep learning solution. Showing thoat non-DL solution is better in some way will result in bonus points as long as your DL solution isn't unreasonably flawed.
* Should _not_ contain paragraphs of comments to remind you how every screw works. (unless you won't do without them)
* Should _not_ cause spontaneous eye bleeding (100-page debug prints is a no)
* It's okay to use other person's code as long as you understand it as well as if you wrote it. Would be great if you mention that person, even if he's your groupmate :)

##Understanding
Ideally, one should be able to explain
* What architecture you used and some basic motivations (why convolutional? why recurrent? why use batch normalization?)
* Dark knowledge of what exactly is the optimal nonlinearity / training curriculum is appreciated, but not expected
* Exact math and formulae derivations are, again, appreciated, but not expected
* The basic rule is that you should be able to explain any non-default steps you made. 
  * Random sampling is default, prioritized sampling needs explaination
  * Regular optimization methods are default, applying some ada* for all layers except embedding and vanilla sgd for embedding needs some motivation, or at least intuition
  * Using any external data/networks needs some explaination
* A rule of thumb: if you actually developed the solution without mindlessly copypasting blobs of code, you should be okay even if you forget a thing or two.

##The list

### [lite] [image] NotMnist Classification 
 - Classify letters in the [dataset](http://yaroslavvb.blogspot.ru/2011/09/notmnist-dataset.html)

### [lite] [image] Recognize human emotion
 - https://www.kaggle.com/c/challenges-in-representation-learning-facial-expression-recognition-challenge

### [lite] [text] Classify review sentiment
 - https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews

### [image] Classify leaves
 - https://www.kaggle.com/c/leaf-classification
 - Training NN from scratch is likely to fail

### [image] [gpu] Classify fish species
 - https://www.kaggle.com/c/the-nature-conservancy-fisheries-monitoring

### [image] [gpu] Classify satellite images
 - https://www.kaggle.com/c/dstl-satellite-imagery-feature-detection

### [image] [gpu] Classify ocean life
 - https://www.kaggle.com/c/datasciencebowl

### [image] Predict gender by handwriting
 - https://www.kaggle.com/c/icdar2013-gender-prediction-from-handwriting

### [image] Predict restaurant score given photo
 - https://www.kaggle.com/c/yelp-restaurant-photo-classification/data

### [image] [generative] NotMnist generation
 - Learn to generate new fonts like these ones in the [dataset](http://yaroslavvb.blogspot.ru/2011/09/notmnist-dataset.html)

### [experimental] [ts]  Train financial model or prove it cannot be trained efficiently
 - https://www.kaggle.com/c/two-sigma-financial-modeling

### [text] Classify salary given job description
 - https://www.kaggle.com/c/job-salary-prediction

### [text] Score question answers
 - https://www.kaggle.com/c/transfer-learning-on-stack-exchange-tags

### [text] Classify lame questions on stackoverflow
 - https://www.kaggle.com/c/predict-closed-questions-on-stack-overflow 

### [text] Predict question tags on stackoverflow
 - predict tag fields for 100 most popular tags
 - loss: binary accuracy (separately for each tag)
 - Use dataset from https://www.kaggle.com/c/predict-closed-questions-on-stack-overflow 
 - both train and test will do

### [experimental] [text] Classify the s**t outa wikipedia
 - https://www.kaggle.com/c/lshtc

### [experimental] [ts] Classify malware
 - https://www.kaggle.com/c/malware-classification/



### [ts] [generative] Generate molecules for given properties
 - [SMILES](https://en.wikipedia.org/wiki/Simplified_molecular-input_line-entry_system) = molecule as a string 
 - data: https://cactus.nci.nih.gov/download/nci/NCI-Open_09-03.sdf.gz
 - origin: https://cactus.nci.nih.gov/download/nci/ (2003 dataset)
### [ts] Predict chemical properties of molecules
 - 

Tags:
- [image] computer vision
- [text] natural language processing
- [ts] time series processing
- [generative] involves generating something
- [experimental] is likely to cause complications (you need to either solve it or show that straightforward approach fails)
- [gpu] near-required to have some GPU (not that it isn't useful everywhere)


