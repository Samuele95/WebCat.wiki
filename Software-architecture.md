WebCat has a containerized microservices architecture in a Docker environment, which can be summed up through the following diagram:

![architecture](https://github.com/Samuele95/WebCat/assets/94041647/05a69d1e-47b4-4622-af71-2594fd5a0856)

As stated before, every microservice is defined by a Docker container. Every container is part of a overall network and the microservices communicate through API Rest Endpoints. Let's now delve into the detail of each microservice.

# Web crawling and persistence microservice
This service is responsible for storing the websites prior to subsequent classification in a relational database. There is a _discovery_ module which is responsible for examining the content of the stored web pages and recursively extrapolating links to other resources, which will be automatically added to the database. The REST interface implements simple CRUD functionality for accessing the DB, as well as an endpoint for activating the web crawling module.

## UML

![packages](https://github.com/Samuele95/WebCat/assets/94041647/db34bf7b-d8dc-4114-b7b1-9b58fd548c26)

where the UML classes are defined as follows:

![classes](https://github.com/Samuele95/WebCat/assets/94041647/e53a2a2b-1b3e-434f-bd17-4e60b58927b6)

# Web scraping, tokenization and vectorization microservice
This service is responsible for acquiring the textual content of a web page and its tokenization and subsequent vectorization using the **BERT algorithm**. It exposes a single endpoint for a POST request through which the data relating to the site to be analyzed is provided, in the specific ID with which the site is stored in the database of the first microservice and the _url_ of the resource. The outcome of the computation is a JSON entity including the aforementioned information together with the vectorized content of the site's HTML page;

## UML

![packages](https://github.com/Samuele95/WebCat/assets/94041647/44f2817c-fcac-4d4c-89f8-3a903eee2e0e)

where the UML classes are defined as follows:

![classes](https://github.com/Samuele95/WebCat/assets/94041647/66719782-2671-4df1-90d5-68e20d7f968b)

# Clustering microservice
This service deals with the formation of a Self Organizing Map for the unsupervised clustering of websites based on their vectorized content. It exposes an endpoint for the POST request with which the service acquires a list of all the websites stored in the database of the first service and with the related vectorized content. In other words, it acquires the list of all the JSON produced by the web scraping service. The result is a list of as many JSONs associated with each website and including the database storage ID and the number of the identified category.

## UML

![packages](https://github.com/Samuele95/WebCat/assets/94041647/f41f0ac2-1ae7-4f14-a3fc-e0c5b6587bd5)

where the UML classes are defined as follows:

![classes](https://github.com/Samuele95/WebCat/assets/94041647/3144c5d6-0be9-434a-a82a-8b7ad7bfe6ab)

# User inteface microservice
This service has the fundamental purpose of guaranteeing the orchestration between the various REST calls towards the endpoints of the various microservices, specifically ensuring that the request by a user to start a clustering activity starts a process of acquisition of the data stored in the DB, which will then be forwarded to the web scraping service in the JSON format requested by them and whose output will be collected and provided to the classification service. The list of results of the classification service will contain the elements to update the information contained in the DB with the insertion of the data relating to the category for each website. The service offers both a dashboard-type graphical interface and a console interface.

## UML

![packages](https://github.com/Samuele95/WebCat/assets/94041647/c1a488ba-2905-43ee-ab92-561352e40c78)

where the UML classes are defined as follows:

![classes](https://github.com/Samuele95/WebCat/assets/94041647/d92aeac4-1ef9-4d77-a73b-30d1aec0b717)

