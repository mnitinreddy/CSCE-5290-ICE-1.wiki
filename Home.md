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
![](https://github.com/mnitinreddy/CSCE-5290-ICE-1/blob/main/code%202.PNG)



`tokens = [t for t in text.split()]`

#### this step tokenizes the the text 

`clean_tokens = tokens[:]`


`print(clean_tokens)`

#### result following tokenisation
![](https://github.com/mnitinreddy/CSCE-5290-ICE-1/blob/main/Capture%204.PNG)

`for token in tokens:`

    `if token in stopwords.words('english'):`

        `clean_tokens.remove(token)`
#### We utilized the stopwords function to get the list of all the known stop words in english and removed them from the list _clean_token_
![](https://github.com/mnitinreddy/CSCE-5290-ICE-1/blob/main/code%203.PNG)

`new_token = []`

`for f1 in clean_tokens:`
    `i=0`
    `for f2 in clean_tokens:`
        `if (f1 == f2):`
            `i=i+1`
        `if(i == 5):`
            `new_token.append(f1)`
            `break`

### The above code is written to eliminate the words that have frequency less than 5       

`freq = nltk.FreqDist(new_token)`
### The function nltk.FreqDist is used to get the frequency distribution of the clean_tokens set

`freq.plot(10, cumulative=False)`
### Used the plot function to virtualize our finding as line graph
![](https://github.com/mnitinreddy/CSCE-5290-ICE-1/blob/main/graph.PNG)

`bar_freq = {i:j for i,j in freq.items() if j > 60}`
`plt.bar(bar_freq.keys(), bar_freq.values())`
`plt.show()`
### Used the plt.bar function to virtualize our finding as bar graph
![](https://github.com/mnitinreddy/CSCE-5290-ICE-1/blob/main/graph2.PNG)
