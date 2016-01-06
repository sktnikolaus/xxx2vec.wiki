Welcome to the xxx2vec wiki!

In this repo, we are exploring different techniques to represent posts, paragraphs, documents in a common vector space using deep leaning. This is commonly seen as the 'extension' of the famous word2vec. Finally, we want to implement doc2vec (Le & Mikolov, 2014, other approaches: http://arxiv.org/abs/1507.07998, ), but we will first explore a modified version of word2vec based on google's Tensorflow.

Sample Data & Project's Goal: We use 2 different types of Reddit posts (http://www.reddit.com): posts within the 'democrats' subreddit and within the 'Republican' subreddit. We will investigate if we can obtain a difference of these posts in the vector space. 

1. Modified Word2Vec with Tensorflow - averaging word vectors to obtain paragraph vectors

The idea came from https://districtdatalabs.silvrback.com/modern-methods-for-sentiment-analysis. We simply average over all word vectors in one paragraph to obtain the vector representation of the paragraph. The result is displayed here:
![Word2Vec_averaged](https://cloud.githubusercontent.com/assets/11748161/11915227/bb5ea5c0-a651-11e5-96e3-d5e1e7cfc70f.png) 

It can be seen that there are some regions in the 2 dimensional vector space are more populated of posts of one type, however, no clear discrimination can be obtained. This shows that sufficient context cannot be captured by just averaging over the word vectors. Maybe that only works for very short posts and sentences as https://districtdatalabs.silvrback.com/modern-methods-for-sentiment-analysis suggests.

2.) Doc2Vec with gensim - adding a representation for paragraphs

We are trying now the suggested modification of word2vec that incorporates the 'paragraph vector' as Le & Mikolov described here: http://arxiv.org/pdf/1405.4053v2.pdf. By doing that, the model should learn representations of an aggregated level and improve the semantic meaningfulness.
The results are displayed here:

![Image 2](https://cloud.githubusercontent.com/assets/11748161/11972469/9f80a814-a901-11e5-8bef-dd08fd0e335a.png)

In order to actually explore the content and the semantic meaning in a better way, I made a small visualization here (http://doc2vec2.appspot.com/), where each paragraph vector representation is directly associated with the corresponding paragraph when hovering over the respective 'dot' in the 2 dimensional representation (after taking the two principal components of the vectors). When observing closely, some pattern similarities/semantic clusters are observable. 





