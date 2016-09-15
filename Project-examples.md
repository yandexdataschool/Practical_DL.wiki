
Below are a few ideas on what kinds of projects you can approach for the Practical Deep Learning course @ CS HSE (by Fedor Ratnokov).

The projects in this list are merely examples for you to consider. You may, of course, pick any of them without any alterations, but don't be shy to tailor them to best fulfill your interests or curiosity.

### Bounding box regression 
* __[vision] [need gpu]__

It is said that computer vision begins when you try something harder than image classification.
* Image classification - "There is a cat on the image"
* Bounding box prediction - "There is a cat at this rectangle"
* Image Segmentation - "These specific pixels of image form a cat"

If you feel up to the challenge, you can just as well start from the bounding box prediction.
* reasonable dataset and benchmark for the job: [Pascal 2007](http://host.robots.ox.ac.uk/pascal/VOC/voc2007/)
* [RCNN](https://courses.cs.washington.edu/courses/cse590v/14au/cse590v_wk1_rcnn.pdf) for a start
* If you're familiar with graphical models, you may also extend your model to pixel-wise image segmentation.

### Font generation
* __[vision] [generative]__

Yandex recently spent a whole lot of time and effort designing a new font by performing some weird designer stuff beyond human understanding. Can your neural network do that in a few CPU cycles?

Seriously, there's a lot of fonts out there. Look at [these](http://yaroslavvb.blogspot.ru/2011/09/notmnist-dataset.html) for a start. And there also are a few ways to learng to generate new objects given enough samples.
* various autoencoders, [VAE](https://home.zhaw.ch/~dueo/bbs/files/vae.pdfvarious )
* adversarial [stuff](https://arxiv.org/abs/1406.2661)
* recurrent [stuff](https://arxiv.org/abs/1502.04623)
* [RBMs](http://www.mit.edu/~9.520/spring10/Classes/class19_DBN_2010.pdf) and their extensions
* all thinkable combinations of such ([example](https://arxiv.org/pdf/1511.05644.pdf))

Isn't it the time to show these insolent designer folk how it's done?

### Post/comment generation
* __[nlp] [social networks] [preprocessing]__

It is surprising how organic biomass forms large clusters around some primitive piece of [content](https://www.youtube.com/watch?v=ATYXYBLD5uI) while leaving your obvious genius largely unnoticed.

If humans can't appreciate your art, than so be it, f*ck humans. You sure can raise your audience to appreciate you from the ground up. Literally. Train a neural network that will generate comments for your posts.

* Huge dataset easily available through youtube/twitter/vk/... api.
* Recurrent language models as a start
* Commenter personality embedding
* Generating [conversations](http://arxiv.org/abs/1506.05869)?

### Conversation model
* __[nlp] [social networks] [need gpu]__

Sometimes what you need is for someone to hear you out. Since no human willingly listens to nerds like us, we might as well use chatbots instead.

* OpenSubtitles conversations [dataset](http://opus.lingfil.uu.se/OpenSubtitles.php)
* more data can be obtained by twitter api
* Generating [conversations](http://arxiv.org/abs/1506.05869)?
* More interesting [conversations](https://arxiv.org/abs/1606.01541)?

### Domain adaptation in high energy physics
* __[hep]__

High energy physicists are weird folk. They train their models on simulated physics and expect them to work well on real world physics. Fortunately, we have a few things that can adapt one domain to the other.

* No physics knowledge required
* Data from [kaggle competition](https://www.kaggle.com/c/flavours-of-physics)
* For a start - [adversarial approach](https://arxiv.org/abs/1409.7495)

### Playing game given raw inputs
* __[rl] [preprocessing]__

Many of us have sacrificed our videogame hobbies in favor of scientific or industrial progress. 
However we can now rejoice, for the recent advances in deep reinforcement learning has allowed us to train pet neural networks to play videogames instead of us.

This idea has many potential applications in read world tasks, but for now why can't we just play a few more games.

* [Why?](https://www.youtube.com/watch?v=EfGD2qveGdQ)
* [What?](https://www.cs.toronto.edu/~vmnih/docs/dqn.pdf)
* [How?](https://github.com/yandexdataschool/AgentNet/blob/master/examples/Playing%20Atari%20with%20Deep%20Reinforcement%20Learning%20(OpenAI%20Gym).ipynb)
* [a few games for a start](http://gym.openai.com/)
* Pick any other game/process outside GYM as long as it has frequent rewards.

### Ultimate Continuous RL comparison
* __[rl] [demo]__

Playing a game with a few buttons is one thing. Playing games with hundreds of buttons is a bit more respectable. Ultimate pro MLG cool deep networks play games with continuously many actions.

The problem is, each such network claims to be by far the best one and this usually means someone is a bit exaggerating

* A few basic environments - [drive](https://gym.openai.com/envs/CarRacing-v0) [walk](https://gym.openai.com/envs/BipedalWalker-v2) [walk more](https://gym.openai.com/envs/BipedalWalkerHardcore-v2) [fly](https://gym.openai.com/envs/LunarLanderContinuous-v2)
* Also [mujoco](https://gym.openai.com/envs#mujoco) if you feel like it
* [NAF Q-learning](http://arxiv.org/abs/1603.00748)
* [DDPG](https://arxiv.org/abs/1509.02971)
* [SVG](https://papers.nips.cc/paper/5796-learning-continuous-control-policies-by-stochastic-value-gradients.pdf)
* [dealing with parameter limitations](http://arxiv.org/abs/1511.04143)
* anything that comes next
* naf and ddpg already implemented, but not thoroughly evaluated
* ultimate quest - learn how to tune them for best performance (ideally - generalize between envs)
* ideally - make report public (post/publish)

### DNI
* __[demo] [article]__

There's this [article](https://arxiv.org/abs/1608.05343) with a nice idea of learning the gradients for each layer that is yet (by Sep 2016) to uncover it's full potential.

If only one could __make a simple demo__ reproducing the article, a lot of people would surely appreciate that and iterate on. Not to mention that you yourself would get an excelleng opportunity to push science a bit forward.

* First, reimplement existing DNN demo and basic experiment
* Would be also great to see the RNN example
* Super-duper-ideal case - make a user-friendly extension to lasagne/your_favorite_framework where it still isn't implemented and throw a pull-request.

#Sketches

### Bug/typo predictor
You know this situation when you make a commit to your github repo to than find out that you messed up with some silly mistake or just made a typo -- and than immediately follow up by a second commit that fixes the thing.

Now wouldn't it be great to have a nice system that predicts such cases and suggests you what you would otherwise fix after breaking the build or at a code review? Thing Google Smart Reply for developers.

Funny part is, you have all data in the world available at github or bitbucket or any other opensource hub.

As a first step you could take commit data and try predicting whether the next commit will be made in under N minutes, change a few words and have the name 'typo' in the commit message.

### Personality by image
* Core idea: predict person's hobbies, ideology, etc. given his photo.
* This brings you closer to magic glasses that tell you 'dat guy is likely to be a backend dev just like you. He also likes indie Rock bands and plays D&D' -- about a dude you randomly encounter in a pub or something without actually DOXing him.

