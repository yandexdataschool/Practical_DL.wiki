
Dear diary,
A few days ago (6, tbh) we finished the autumn course. 'twas mostly terrible.
Here are a few 'hits' and 'misses' i made.

### Overall
- Most people (70%+, self-assessed) are able to solve the standard "classify image/text"/"generate sequence"/whatever problems
- Some people (25%, self-assessed) are merely familiar with some keywords, which may or may not help them later in their research/job. I can't claim which extent of that was due to poor teaching and which was them not investing the time/effort.
- There are roughly 4-5 students who dove into the topic and went on studying it beyond the basic curriculum. That's awesome. But these are the people who would have done well even if i just told 'em "Guys, you may want to hack some deep learning. Here are some useful links" (no data to back that).
- projects failed (as an incentive). The only people who did them would have done them anyway.
- we really messed up with the grading system. The result was overcomplicated since we didn't discard the unhelpful rules

### Coverage
- maybe split week1 into two weeks: one about the core principles (& manual backprop) and one about the tricks (& theano)
 - [several student opinions] maybe need a dedicated [maybe optional] material on manual backprop
 - [several student opinions] add some words (and mb optional assignment) about other approaches to NN training. Contrastive divergence & RBM, DNI, irprop, alternative backprop techniques.
- [no data] generative models & lidl's seminar should be given after the basic bayesian methods seminar cuz of some dependencies
- [one student opinion] maybe shift deep RL part to an earlier timeslot and push generative models further?
- [jh self-assessment] probably need to cover autoencoders a bit earlier. Perhaps near the advanced vision section.
- [jh self-assessment] maybe add the differentiable data structures stuff from dl-course
- maybe rearrange lectures to mix the math-heavy stuff with a case-study stuff


### Lectures
- Surprisingly, student's own opinion supports informal lecture style. I still wonder if they are as efficient as normal ones, but at least they're not repelling ppl. There are some 2 Strong No's though (vs 11 strong yes).
- compile PDFs from the offset
- add some recommended reading after the lecture for those top10% self-motivated ppl
- [e. sokolov advice] add even more explanatory materials on convolutions @week2
- [jh self-assessment] lecture 4 is okay, but probably need more interactive part to facilitate RNN understanding
- [jh self-assessment] lectures 6, lecture 

### Seminars
- Students support the "What's wrong with this network" idea. Need to make more of these.
- May want to showcase some of the best homeworks [no data to back].

### Homeworks
- No data to back it, but i believe that "Fill in your code" style homeworks ought to be mixed with "Write me from scratch" ones to make students understand the whole pipeline.
- HW0 should remain simple to incentivize doing bonus stuff. Perhaps incentivize bonuses even more explicitly.
- splitting old mnist-hw into two was [seemingly] a good idea, both appeared as tasks of moderate complexity [from student responses]
- [grading table] base assignments (hw0-hw4) were accomplished by the majority of students, while the second part went largely unnoticed
- fix the hw5 mess up :)
- Publishing almost-solved HWs should be a no
- The same is valid about HW lore parts

### other
- maybe the current grading system actually discourages people from doing the second half of homeworks
- should think 5 freaking times before introducing a new grading rule mid-course
- moar autotests & checkers
- could've been much worse :)

## Exams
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

Tags:
- [image] computer vision
- [text] natural language processing
- [sound] speech processing
- [ts] time series processing
- [generative] involves generating something
- [experimental] is likely to cause complications (you need to either solve it or show that straightforward approach fails)
- [gpu] near-required to have some GPU (not that it isn't useful everywhere)



### 1. [lite] [image] NotMnist Classification 
 - Classify letters in the [dataset](http://yaroslavvb.blogspot.ru/2011/09/notmnist-dataset.html)

### 2. [lite] [image] Recognize human emotion
 - https://www.kaggle.com/c/challenges-in-representation-learning-facial-expression-recognition-challenge

### 3. [lite] [text] Classify review sentiment
 - https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews

### 4. [image] Classify leaves
 - https://www.kaggle.com/c/leaf-classification
 - Training NN from scratch is likely to fail

### 5. [image] [gpu] Classify fish species
 - https://www.kaggle.com/c/the-nature-conservancy-fisheries-monitoring

### 6. [image] [gpu] Classify satellite images
 - https://www.kaggle.com/c/dstl-satellite-imagery-feature-detection

### 7. [image] [gpu] Classify ocean life
 - https://www.kaggle.com/c/datasciencebowl

### 8. [image] Predict gender by handwriting
 - https://www.kaggle.com/c/icdar2013-gender-prediction-from-handwriting

### 9. [image] Predict restaurant score given photo
 - https://www.kaggle.com/c/yelp-restaurant-photo-classification/data

### 10. [image] [generative] NotMnist generation
 - Learn to generate new fonts like these ones in the [dataset](http://yaroslavvb.blogspot.ru/2011/09/notmnist-dataset.html)

### 11. [experimental] [ts]  Train financial model or prove it cannot be trained efficiently
 - https://www.kaggle.com/c/two-sigma-financial-modeling

### 12. [text] Classify salary given job description
 - https://www.kaggle.com/c/job-salary-prediction

### 13. [text] Score question answers
 - https://www.kaggle.com/c/transfer-learning-on-stack-exchange-tags

### 14. [text] Classify lame questions on stackoverflow
 - https://www.kaggle.com/c/predict-closed-questions-on-stack-overflow 

### 15. [text] Predict question tags on stackoverflow
 - predict tag fields for 100 most popular tags
 - loss: binary accuracy (separately for each tag)
 - Use dataset from https://www.kaggle.com/c/predict-closed-questions-on-stack-overflow 
 - both train and test will do

### 16. [experimental] [text] Classify the s**t outa wikipedia
 - https://www.kaggle.com/c/lshtc

### 17. [experimental] [ts] Classify malware
 - https://www.kaggle.com/c/malware-classification/

### 18. [ts] [generative] Generate molecules for given properties
 - For given average_mass, molecular_weight, alogp, xlogp generate molecule with nearly such properties
 - Bonus: also add molecular_formula as a condition
 - [SMILES](https://en.wikipedia.org/wiki/Simplified_molecular-input_line-entry_system) = molecule as a string 
 - data: https://yadi.sk/d/sYZnG5hK33ktL4
 - get more data: https://gist.github.com/justheuristic/fc86974d2c4d8cb86bb537f4235b53ab

### 19. [ts] [generative] Name of the game
 - Given [SMILES](https://en.wikipedia.org/wiki/Simplified_molecular-input_line-entry_system) = molecule as a string, generate molecule name (common_name)
 - CCN(CCOCC)S(=O)(=O)c1cc(sc1Br)CO __->__ 2-Bromo-N-(2-ethoxyethyl)-N-ethyl-5-(hydroxymethyl)-3-thiophenesulfonamide
 - Bonus: formula -> common_name
   - C_{11}H_{18}BrNO_{4}S_{2} __->__ 2-Bromo-N-(2-ethoxyethyl)-N-ethyl-5-(hydroxymethyl)-3-thiophenesulfonamide
 - data: https://yadi.sk/d/sYZnG5hK33ktL4
 - get more data: https://gist.github.com/justheuristic/fc86974d2c4d8cb86bb537f4235b53ab

### 20. [sound] [gpu] Identify speakers by voice
 - Identify speaker given pronunciation of a short phrase word
 - data: http://www.repository.voxforge1.org/downloads/SpeechCorpus/Trunk/
  - e.g. http://www.repository.voxforge1.org/downloads/SpeechCorpus/Trunk/Audio/Main/8kHz_16bit/
 - for starters, make sure your NN is able to distinguish between 2 people (overfit dataset)
 - It's probably a good idea to do metric learning and NOT classification on zillions of classes

### 21. [sound] Identify language by voice
 - A [small dataset](https://www.internationalphoneticassociation.org/content/ipa-handbook-downloads) of audiobooks 
 - Task - classify language given small (3-5s, you may adjust) extract.
 - Data augmentation OR external data usage may be cruicial
   - e.g. parse a lot of audiobooks
 - For starters, learn to distinguish between any 2 languages

### N-1. Homework as an exam task
 - Alternatively, you can pick any homework from the list
 - HW2, HW3, HW4, HW6, HW7, HW8, HW9, HW11, HW12
 - complete it the regular way. 
  - The implementation points will be awarded the same way you would otherwise get for the homework
   - which is luckily the same amount as for technical part of the project
   - lateness penalty not applied
 - You are expected to explain what exactly you were doing in the homework and answer basic questions on the implementation
