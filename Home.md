#Tokenizing the data of webpage to find most discussed topics and visualizing it

`
##importing required libraries for this task

import urllib.request as request
import nltk
from bs4 import BeautifulSoup
from nltk.corpus import stopwords
import matplotlib.pyplot as plt

## Sending request to get the data from the kink
response = request.urlopen('https://en.wikipedia.org/wiki/SpaceX')

html = response.read()

## parsing the response to html
soup = BeautifulSoup(html,"html5lib")

## here we gonna delete all the HTML tags and we are fetching only data
text = soup.get_text(strip=True)

## implementing tokenizing with word
tokens = [ t for t in text.split()]

## duplication of tokens data to clean_tokens variable.
clean_tokens = tokens[:]

## Removing tokens .
for token in tokens:
    if token in stopwords.words('english'):
        clean_tokens.remove(token)
        

## Finding the frequency of the words
freq = nltk.FreqDist(clean_tokens)


newDict_tokens = freq.copy()

## As mentioned in the task we are Deleting some words which are repeated less than 5 times
for key,val in freq.items():
    if val < 5:
        newDict_tokens.pop(key)

## printing data

for key,val in newDict_tokens.items():
    print(str(key) + ":" + str(val))
    

    
## Data visualization using line graph
## showing top 10 repeated word 
newDict_tokens.plot(10,cumulative=False)

##creating new visualization

##creating new dict
kiran = dict(newDict_tokens)
kumar = {}
sorted_keys = sorted(kiran, key=kiran.get,reverse=True)
count =0

##sorting and taking only top ten values from the whole data
for t in sorted_keys:
    kumar[t] = kiran[t]
    count+= 1
    if count == 10:
        break

##getting values and printing
t = kumar.keys()
values = kumar.values()
plt.pie(values,labels=t)
`
##Images
![](https://github.com/Danthalakirankumar/NLP-ICE-1/blob/main/Screenshot%20(154).png)
![](https://github.com/Danthalakirankumar/NLP-ICE-1/blob/main/Screenshot%20(153).png)
