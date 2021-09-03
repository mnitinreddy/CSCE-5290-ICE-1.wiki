# Welcome to the CSCE-5290-ICE-1 wiki!

`from bs4 import BeautifulSoup`

#### BeautifulSoup function is used to extract HTML text from the URL and parse it

`import urllib.request`
### this function is used to call the url on which we need to perform NLP 

`from matplotlib import pyplot as plt`
### Used to plot the graph

`import nltk`
`from nltk.corpus import stopwords`

#### This line is to import the known stopwords. Stopwords can be best described as words that when added or removed do not necessarily change the meaning of a text sentence but are grammatically needed for the sentence to be correct. 

`response = urllib.request.urlopen('https://en.wikipedia.org/wiki/SpaceX')`

`html = response.read()`

`print(html)`
#### prints the complete html text of the imported URL. Below is the snip of the output

![](https://github.com/mnitinreddy/CSCE-5290-ICE-1/blob/main/code%201.PNG)

`soup = BeautifulSoup(html,"html5lib")`

#### in BeautifulSoup variable _soup_ , the html related tags and syntaxes are removed

`text = soup.get_text(strip=True)`

`print(text)`
### below is the output after the application of BeautifulSoup

#### The output of above block

`tokens = [t for t in text.split()]`

#### text.split is used to split the text into tokens

`clean_tokens = tokens[:]`


`print(clean_tokens)`

![](https://github.com/Govind007007/CSCE-5290-NLP-ICE-1/blob/8b2730675c26a0c22e02aea3d419cf71bb207585/op3.JPG)

#### output after tokenising

`for token in tokens:`

    `if token in stopwords.words('english'):`

        `clean_tokens.remove(token)`
#### We have used the stopwords.words('english') to get the list of stop words in the english language and then we compared the resulted tokens with the #### existing set and removed the stopwords with the help of clean


`new_token = []`

`for f1 in clean_tokens:`
    `i=0`
    `for f2 in clean_tokens:`
        `if (f1 == f2):`
            `i=i+1`
        `if(i == 5):`
            `new_token.append(f1)`
            `break`
      ####the above codeblock is written inorder to eliminate the values of       

`freq = nltk.FreqDist(new_token)`
#### nltk.FreqDist is used to get the frequency distribution for the clean_tokens set



`freq.plot(10, cumulative=False)`


####The plot from matplotlib is used for plotting the graph
![](https://github.com/Govind007007/CSCE-5290-NLP-ICE-1/blob/8b2730675c26a0c22e02aea3d419cf71bb207585/op4.JPG)