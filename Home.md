# Short Name
Using Watson Studio to visualize query results from Watson Discovery News

# Short Description
Walkthrough of using Watson Studio in order to visualize query results from Watson Discovery News to understand the sentiment of Bitcoin.

# Offering Type
Analytics

# Introduction
Watson Discovery News is a service where Watson will automatically add news articles to a collection of documents that you can query. New documents are added every single day! This is great because it removes the legwork or having to scrape these sources yourself, and allows you to simply work on extracting value from the data. Using data science and creating visualizations allows you as the developer to uncover anomalies in the data and create alerts when key events occur.

# Authors
[Sam Couch](https://developer.ibm.com/code/community/advocates/sam.couch)

# Code
https://github.com/IBM/crypto-discovery-news-sentiment-analysis

# Demo
N/A

# Video
N/A

# Overview
In this example, we will use Watson Discovery News in order to query articles written about Bitcoin and visualize the sentiment of the articles. This should act as a baseline for integrating Watson Discovery into your own application. The use cases are endless, with Watson Discovery, and especially the "news" collection, you can harness the power of advanced queries in order to gain many insights.

# Flow
![](https://github.com/IBM/crypto-discovery-news-sentiment-analysis/raw/master/images/flow.png)

1. User signs up for IBM Cloud
1. User creates an instance of Watson Discovery
1. User creates new [Watson Studio](http://dataplatform.ibm.com/) project with Jupyter Notebook
1. The output of Watson Discovery News query is used in Jupyter Notebook to visualize the data

# Included Components
* [Watson Discovery](https://www.ibm.com/watson/developercloud/discovery.html)
* [Watson Studio](http://dataplatform.ibm.com/)

# Featured Technologies
* Python
* Jupyter Notebooks

# Blog 
https://medium.com/@SamuelCouch/understanding-cryptocurrencies-with-sentiment-analysis-pt-2-ece602bd3e2c