### **STOCK PREDICTION USING LARGE TWITTER DATA**

## **Team Members (Group: 4)** 

• Sahaja Adevalli (Class id: 01) • Sreevalli Tata (Class id: 23) • Zeal Patel (Class id: 18)

## Project Objective:

The objective of the project is to use various techniques of machine learning which will give more accurate, precise and simple ways to find variations and issues related to stock prices and the market prices. Also, we will be using large Twitter data to do sentimental analysis because it can reflect public thought at some extend.


## Increment 1 Objective:

The objective of the increment is to extract data from Twitter API by downloading tweets in JSON. The result you receive from the Twitter API is in a JSON format and has quite an amount of information attached. We are using Tweepy library as it is more efficient compared to others. Also, we have streamed the data and filtered it using stream. Filter.

We are using # tags uniquely separated by three set of keywords + hashtags like #stockmarket #bitcoin #money #trading #forextrader #investment #wallstreet #stocks #entrepreneur #forex #trader #investor #investing #cryptocurrency #invest #business #daytrader #binaryoptions #forexsignals #profit #success #finance #wealth #makemoneyonline #forexlifestyle #forextrading #motivation #millionaire #entrepreneurship #daytrading, to extract the data from twitter. We have extracted around 20,000 tweets.

Also, we have done preprocessing of data which is filtering of data if not there is a higher chance that you are working with noisy and inconsistent data.

## Responsibilities:

Zeal Patel: 
•	Searching for tags of stock market and try different hashtags to collect tweets in python. 
•	Using Tweepy library and Twitter API.

Sahaja: 
•	Processing data for raw JSON to future usable format. 
•	Understand different parameter of data.

Sreevalli: 
•	Learning about JSON tweet format, possible data transforming, deciding which attribute can be used where.


## Work to be done in upcoming increment:

•	Calculating Polarity value to do the sentimental analysis, the sentiment property returns a named tuple of the form Sentiment (polarity, subjectivity). The polarity score is a float within the range [-1.0, 1.0]. The subjectivity is a float within the range [0.0, 1.0] where 0.0 is very objective and 1.0 is very subjective.


## Implementation:

**Python code:**

We have imported json and library. TwitterStreamer() is the main class in which authentication, data streaming, and filtering of data is done.
![](https://github.com/Sreevallitata/Python-Project/blob/master/Code%201.jpeg)
 
In class stdOutListener we are dumping the tweets extracted into JSON object format. Finally we are storing the output in tweets7.json file.
![](https://github.com/Sreevallitata/Python-Project/blob/master/Code%202.jpeg)
 
**Output:**

![](https://github.com/Sreevallitata/Python-Project/blob/master/Output.jpeg)

**Code:**  https://github.com/Sreevallitata/Python-Project

**Video:**
https://drive.google.com/open?id=1pn79opwrqjF9sxOQsrOw5MYKz2E8cIDY
