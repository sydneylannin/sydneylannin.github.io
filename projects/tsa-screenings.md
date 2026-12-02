---
# ---- The card on the Projects page ----
title: Forecasting Daily TSA Screening Volume
tag: Machine Learning · Time Series
card-summary: Can a simple RNN predict how many people TSA will screen tomorrow, using the past two weeks of travel?
card-image: images/projects/tsa-screenings/card.png
color: blue

# ---- The top of the project page ----
eyebrow: INFO 4604 Applied Machine Learning · Solo
summary: Can a simple RNN predict tomorrow's national TSA screening volume from the past two weeks of travel data?

meta: Role | Solo project
meta: Methods | Recurrent neural network (SimpleRNN), one-hot encoding, 14-day look-back windows
meta: Tools | Python (pandas, TensorFlow/Keras, scikit-learn), Google Colab

# ---- The left side: visual summary of the project ----
# (the visual itself lives in files/tsa-screenings.html; charts in images/projects/tsa-screenings/)
embed: files/tsa-screenings.html
link: Open the full notebook in Colab | https://colab.research.google.com/drive/1bjXc2rRmCb3Fxa6XlUIQnHO6OnOzOJnU?usp=sharing
link: Data: TSA checkpoint travel numbers | https://www.tsa.gov/travel/passenger-volumes
---

## Why this question

When I travel with other people I usually find out that we have differing opinions on when the right time to get to the airport is. I like to be there well in advance- 2 hours for domestic flights and 3 for international- but my friends like to get to the airport with significantly less time. The problem is that I never really know how long getting through TSA will take (which is the most stressful part of flying, in my opinion), and predicting which days will experience heavy travel is difficult. I chose this research question because I wanted to see if I could build something that would solve this problem for me, and it relates to my passion for travel!

**Research question:** Can a simple RNN predict tomorrow's national TSA screening volume from the past two weeks of travel data?

**Why does this matter?** While yes, someone could use this model to inform their decisions on airport arrival time, more importantly, an airport or TSA could use this model to decide how to staff for that week. If airport officials know in advance that a day in July is predicted to be especially busy, they could increase the number of agents staffed to help guide travelers through TSA.

## The data

The data comes from TSA's checkpoint travel numbers article, which contains the quantity of passengers that pass through TSA checkpoints for every day from 2019-present. To get the data, I copy/pasted over the two columns for years 2022-2025. I ended in 2025 because currently, Christmas week of 2026 hasn't happened yet, and I knew those numbers would have a heavy effect on the data.

## Feature engineering

After plotting the raw data, I could see strong annual dips in the quantity of screenings every January, which makes sense for post holiday travel. However, there was an abnormally long lasting large dip in the early months of 2022. This is partly because of typical seasonal travel decline, but the dip can mainly be credited to a flare up of Covid during this time. This time would likely skew the data, and currently, the risk of a Covid flare that subsequently decreases travel to this extent isn't really a concern. So I removed January - May of 2022 from the data.

Travel follows a strong day by day pattern, so I knew which day of the week it is would have a huge weight on the quantity of screenings. For example, Friday tends to be a busier travel day whereas Tuesdays tend to be slow. I extracted the day of the week and one-hot encoded it into seven binary columns so the model would learn each day's patterns separately, without assuming any order between the days.

## Train/test split, scaling, and windowing

**Train/test split and scaling:** I made the test size 90, so the model tests against the last 90 days of data- October 3rd through December 31st, 2025. I chose 90 because this period includes major holidays and so I would be able to judge how well the model handles those events.

**Windowing:** I cut the data into 14 day periods (2 week intervals) to use for training the model. So the model will view 14 days at a time during training, covering two full week long cycles, so the model sees each pattern twice.

## Building and training

I tested a few variations of epochs and units before settling on 50 units and 30 epochs which performed with the lowest loss.

## How did the model do?

The model predicted the 90 test days and then I used two metrics to measure the error: Mean Absolute Error (MAE) to get the amount of passengers the model missed and Mean Absolute Percentage Error (MAPE) to turn each error into a percentage. The MAE was 151,200 people and the MAPE was 6.4%, meaning that on a typical day the model's guess was off by about 151,000 people, which is about 6.4% of a day's total number of people screened.

I then added a baseline, which is a simple guess made by a non model. For each test day, it predicts that screening quantity will equal the same as it did the week prior. So, next Friday's prediction is just this Friday's real count. The purpose of doing this is to make sure the model performs better than a basic guess. I measured the baseline's error with the same MAE and MAPE I used for the actual RNN. The baseline gave a MAPE percentage of 9.3%, so the RNN had much less error than the guess.

I plotted the actual vs. predicted number of people screened for the test period (October-December 2025) on a line chart and added the baseline for comparison. Then I printed the 5 dates with the largest errors. Those were November 27th, December 25th, December 20th, November 25th, and December 23rd.

## Findings

Based on the plots and the baseline guess, the model is fairly accurate when predicting tomorrow's national TSA screening volume when given the past two weeks of travel data! It closely follows the spikes and dips of the actual 90 day period it attempted to predict, and performs much better than just a guess.

Where the RNN struggles most is during holiday weeks. This is reflected in the 5 dates with largest errors; all fall within Thanksgiving or Christmas week 2025. The reason it struggles so much during these weeks is because I didn't give it any context that specific weeks during these months see massive spikes of holiday travel. So, the model treats those weeks like any other. The model guessed too low in 3 of the 5 dates with the largest error, but it made those guesses because it learned from the days of the week feature that Tuesdays and Saturdays experience less people through TSA. So it made the assumption that, because those three dates are on Tuesdays and Saturdays, they would follow this pattern, not knowing that holidays at this time have such an impact. On the other two dates (November 27th, December 25th) in the top 5 the model guessed too high. This is because those dates were Thursdays, which the model learned are high quantity days, so it expected those to be like any normal day.

The plot of the baseline shows that the guess also struggled to appropriately manage holidays. Because it copies the prior week blindly and doesn't have holiday context, a week with a holiday spike or dip is repeated on a normal day the next week. The RNN doesn't do this because it looks at a full 2 week period, so a single outlier day doesn't determine its predictions for the next week.

## Overall

For any normal week throughout the year, this model is pretty accurate! If an airport or TSA were deciding on staffing from this model, I would say they shouldn't use this because it misses holiday weeks and it only sees one day ahead. But, for a traveler, this model could serve as a judgement guide for planning their travel day. This model could also be improved on by adding a holiday feature and context, and making predictions for the whole week ahead.
