# Hello, welcome to my wiki! 

## **Graphs and Neo4J**

The COVID-19 pandemic saw widespread unemployment and financial strife across Malaysia: many families became unable to afford basic necessities, including food. During my work experience, I was tasked with building software to aid in food delivery by charting paths from foodbanks to the maximum possible number of needy homes: limitations included distance and carrier capacity.

For this, I learned about graph theory, graph databases (such as Neo4J) and modelled an abstracted version of Kuala Lumpur, keeping only the most salient information. My first and simplest version represented foodbanks and homes using two classes of nodes, and roads as the relationships connecting these nodes. I also learned Cypher (Neo4J's native query language) to query my graph. This built on my pre-existing knowledge of SQL gained from A-Level Computer Science, as Cypher uses commands similar to SQL albeit adapted for graph databases (instead of traditionally relational ones). 

My process (simplified) included locating unserviced homes, calculating all paths originating from a foodbank to these homes (within limitations), and returning the path traversing the most nodes. I improved on this by adding more parameters to more closely model real-world situations: mainly, I added a traffic parameter, which considerably altered the results produced,

I believe graph theory will revolutionise many industries in the future: by simply storing an additional dimension of information - the relationship between nodes - it is able to model various real-world situations with greater detail and applicability. 


## **[Web Scrapers](https://github.com/chloe-wong/ps_projects/tree/main/webscrapers)**

After writing webscrapers during my work experience to gather various types of information (engineering tables from datasheets, text from academic journals, and images from across the Web) I have worked on expanding my webscraping skillset in my own time. 

My AO3 webscraper (linked) automates the downloading of written works from Archive Of Our Own in a PDF format, which I later convert into text format for machine learning purposes: since majority of the website uses on static pages, I utilised BeautifulSoup. However, when scraping more dynamic websites, such as Google Images and Shutterstock, I chose to use Selenium. I believe it is important to select the most efficient and suitable tools for a given web-scraping task, for example looking at the complexity of the website or the amount of data being scraped when selecting what to use. 

My first few webscrapers often encountered traps or challenges: I have since learned to incorporate preventative measures into my webscrapers, such as random timers to simulate human web navigation behaviours. 

My practise on websites with varying structures and familiarisation with the process has made me confident in scraping any website. In future, I would like to work on cracking tougher challenges: for example, scraping websites built on complex JavaScript and bypassing CAPTCHAs (which I believe may be achievable by implementing RCNNs). I would also like to expand my repertoire of libraries by learning to use Scrapy.





## Pathfinding Algorithms 

## Emotion Classifier 
After experimenting with models . Before this project, I knew little about what processing was or why it was needed. I now understand it is important 

