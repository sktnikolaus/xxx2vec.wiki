Welcome to the xxx2vec wiki!

In this repo, we are exploring different techniques to represent posts, paragraphs, documents in a common vector space using deep leaning. This is commonly seen as the 'extension' of the famous word2vec. Finally, we want to implement doc2vec (Le & Mikolov, 2014), but we will first explore a modified version of word2vec based on google's Tensorflow.

Sample Data & Project's Goal: We use 2 different types of Reddit posts (http://www.reddit.com): posts within the 'democrats' subreddit and within the 'Republican' subreddit. We will investigate if we can obtain a difference of these posts in the vector space. 

1. Modified Word2Vec with Tensorflow - averaging word vectors to obtain paragraph vectors
The idea came from https://districtdatalabs.silvrback.com/modern-methods-for-sentiment-analysis. We simply average over all word vectors in one paragraph to obtain the vector representation of the paragraph. The result is displayed here:
![Word2Vec_averaged](https://cloud.githubusercontent.com/assets/11748161/11915227/bb5ea5c0-a651-11e5-96e3-d5e1e7cfc70f.png) 





