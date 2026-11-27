# Deep Learning Competitions 2025

During the University of Padova's Deep Learning course, we had the option to participate in two individual Kaggle competitions:

1. **Image Classification**
2. **Weather Forecasting**

The rules were quite simple: both competitions had to be completed individually, and we were not allowed to use transfer learning, external datasets, or pretrained models. All training had to be done from scratch. We were, however, allowed to use LLMs and external resources for ideas and inspiration.

Finishing in the top 25% of a competition earned you 2 extra points towards your final grade.

I managed to finish **5th out of 135 participants** in the first competition and **22nd out of 92 participants** in the second one. I'm confident I could have done better in the weather forecasting competition, but it took place during exam season, and I already knew I had secured the two extra points.
## Image Classification Competition

The dataset consisted of small RGB images, each with a resolution of 40 × 40 pixels. The data was divided into a `train_dataset` folder and a `test_dataset` folder.

We could only use the training dataset to train our models. All evaluations were performed on the test dataset, which was used for both the public and private (final) leaderboards.

Each image belonged to one of 20 possible classes, and the goal was to achieve the highest classification accuracy possible.

### My Results

- **Accuracy:** 0.819
- **Final Position:** 5th out of 135 participants

### Code

Here is my code for the competition:
[Deep learning challenge 1](https://github.com/francesferrabee678/Deep-learning-competitions-2025/blob/main/Deep%20learning%20challenge%201.ipynb)

## Weather Forecasting Competition

For this competition, we were provided with a dataset containing daily weather measurements collected over time from multiple weather stations.

The dataset included:

- **422 weather stations**
- **76 weather-related variables** recorded for each station
- **695 days** of historical measurements

The task was to forecast all future weather variables for every station over a **30-day horizon**.

As with the image classification competition, we could only train using the provided training dataset. Evaluations were performed against a private future dataset, which determined our final leaderboard positions.

The evaluation metric was **Mean Absolute Scaled Error (MASE)**. In this case, lower is better: the lower the error, the higher the leaderboard score.

### My Results

- **MASE:** 1.029
- **Final Position:** 22nd out of 92 participants

### Code

Here is my code for the competition:

[Deep learning challenge 2](https://github.com/francesferrabee678/Deep-learning-competitions-2025/blob/main/Deep%20learning%20challenge%202.ipynb)
