# Hello, welcome to my wiki! 

## **[Graphs and Neo4J](https://github.com/chloe-wong/ps_projects/wiki/Neo4J:-Pathfinding-for-Food-Aid)**

During my work experience, I designed a prototype software to optimise food aid delivery: this involved charting paths from foodbanks to the maximum possible number of needy homes: limitations included distance and carrier capacity.

For this, I used Neo4J to build a graph database modelling an abstracted version of Kuala Lumpur. My first and simplest version represented foodbanks and homes using two classes of nodes, and roads as the relationships connecting these nodes. I also learned Cypher (Neo4J's native query language) to query my graph. This built on my pre-existing knowledge of SQL gained from A-Level Comp Sci.

My process (simplified) included locating unserviced homes, calculating all paths originating from a foodbank to these homes (within limitations), and returning the path traversing the most nodes. I improved on this by adding more parameters to more closely model real-world situations: mainly, a traffic parameter, modelled as a weighted average between distance and time. 

I believe graph theory will revolutionise many industries in the future: by simply storing an additional dimension of information - the relationship between nodes - it is able to model various real-world situations with greater detail and applicability. 


## **[Web Scrapers](https://github.com/chloe-wong/ps_projects/tree/main/webscrapers)**

After writing webscrapers during my work experience to gather various types of information (e.g. engineering tables from datasheets, text from academic journals) I have worked on expanding my webscraping skillset in my own time. 

My AO3 webscraper (linked) automates downloading PDFs of written works for use in machine learning: I used BeautifulSoup for scraping these static pages. For more dynamic pages, like Shutterstock, I use Selenium. I ensure I select the most efficient/suitable tools for scraping a particular website, based on complexity, amount of data, and webpage structure. 

My first few webscrapers often encountered traps or challenges: I have since learned to incorporate preventative measures into my webscrapers, such as random timers to simulate human web navigation behaviours. In future, I would like to work on cracking tougher challenges: for example, scraping websites built on complex JavaScript and bypassing CAPTCHAs (which I believe may be achievable by implementing RCNNs).



## Pathfinding Algorithms 

## Emotion Classifier 
After experimenting with models . Before this project, I knew little about what processing was or why it was needed. I now understand it is important 

