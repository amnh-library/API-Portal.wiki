The AMNH API Portal currently only hosts the unified AMNH Library API. This page will document a model of Library systems, the existing infrastructure and architecture of the Library API, and the Library MetaSearch prototype application that runs on top of the Library API.

---

## Library Systems

The AMNH Research Library holds an extensive collection of analog publications and archives, most of which can be found in catalogs available online ([**Sierra**](http://www.amnh.org/our-research/research-library/library-catalog)). Additionally, the full digitized text of Museum publications are available in the Library's digital repository ([**DSpace**](http://digitallibrary.amnh.org/handle/2246/6049)). The Digital Special Collections ([**Omeka**](http://lbry-web-007.amnh.org/digital/)) holds thousands of images from digitized photographic negatives, archives, and rare books. To support archive materials and primary resources, the Library has been creating unique entity records of museum expeditions and expedition personnel, departments, permanent halls, and temporary exhibitions ([**xEAC**](http://data.library.amnh.org:8082/orbeon/xeac/results/)). These entity records provide general descriptions offering context and sometimes links to related resources in the museum.

![database diagram for Whitney South Sea Expedition resources](https://github.com/amnh/HackTheStacks/blob/master/images/databases.png)
_**The library has resources about the Whitney South Sea Expedition in all of our systems. Currently you have to query each database separately to pull this set of information.**_

---

## Library API

The Library API leverages the APIs of the existing Library Systems to scrape relevant metadata about the data in those systems. These data are scraped once a week and stored in Elasticsearch indexes, where they become searchable information. The Library API primarily relies on the unique entity records from xEAC to return collated results; ultimately the goal is to return related search results based upon the relationships between xEAC entities, as per the image referenced in the previous section. An API server application then waits for RESTful requests to respond with data about People, Departments, Expeditions, and Exhibitions or for text or image search requests. The API server queries Elasticsearch for search requests or to provide detail results for individual unique xEAC entities.

### Elasticsearch

An [Elasticsearch](https://www.elastic.co/) server stores multiple indexes of relevant metadata, sometimes several indexes for a single Library System. Some or all of these indexes can be queried by the API server application. This Elasticsearch server can also be explored or create visualizations on internal AMNH networks using [Kibana](https://www.elastic.co/products/kibana). There are Python scripts that scrape the Library Systems using their individual APIs and then create the necessary search indexes; these scripts are within the "scrape" directory of this repository, and run as cron tasks on a weekly basis.

### API Server

The API server is a [node.js](https://nodejs.org/en/) [Express](http://expressjs.com/) application which runs as a systemd service on Library VM servers. The majority of the code in this repository is for the API server application. It receives and processes REST requests and queries Elasticsearch for search and detail results.

---

## Library MetaSearch

The Library MetaSearch application is a [React](https://facebook.github.io/react/) application that makes calls to the Library API Server to perform searches and return results. You can learn more about the Library Metasearch application in its [project wiki](https://github.com/amnh-library/metasearch/wiki).