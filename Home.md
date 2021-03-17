**Top 10 most common word pairs in sports from NY times article**

Step 1:
Import all required libraries and spark configuration
Step 2:
Read the article using spark 
Step 3:
Preporocessing of the data where we remove the unwanted symbols in the string.
Step 4:
The above articles contains the data of all categories but our task is to get the data only for the sports category:
* Get all the data belonging to the url's which has "sports" in it.
* After getting the sports data split the data of each paragraph using split function
* Convert all the values to lower case and remove the whitespaces in a string using strip() function.
* Remove stopwords from the sports category data. Take stopwords from nltk package in python
* Store all the word pairs in a dictionary with their count.
Step 5:
From step 4 which contains word pairs dictionary get the top 10 word pairs using counter library in python which return only top 10 word pairs 
Step 6:
Visualize the data using matplotlib bar graph where x-axis has word pairs and y-axis has its frequency

