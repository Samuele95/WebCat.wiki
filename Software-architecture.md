WebCat has a containerized microservices architecture in a Docker environment.

# Web crawling and persistence microservice
This service is responsible for storing the websites prior to subsequent classification in a relational database. There is a _discovery_ module which is responsible for examining the content of the stored web pages and recursively extrapolating links to other resources, which will be automatically added to the database. The REST interface implements simple CRUD functionality for accessing the DB, as well as an endpoint for activating the web crawling module.

## UML
![packages](https://github.com/Samuele95/WebCat/assets/94041647/f04a391c-f5f2-4bd6-9bdf-737043ea7587)

where the UML classes are defined as follows:

![classes](https://github.com/Samuele95/WebCat/assets/94041647/d769cd5b-bc5f-4578-b647-b711462451d6)

# Web scraping, tokenization and vectorization microservice
This service is responsible for acquiring the textual content of a web page and its tokenization and subsequent vectorization using the **BERT algorithm**. It exposes a single endpoint for a POST request through which the data relating to the site to be analyzed is provided, in the specific ID with which the site is stored in the database of the first microservice and the _url_ of the resource. The outcome of the computation is a JSON entity including the aforementioned information together with the vectorized content of the site's HTML page;

## UML
![packages](https://github.com/Samuele95/WebCat/assets/94041647/d81a67e3-94f4-4682-b1e2-e8fb4c367abd)

where the UML classes are defined as follows:

![classes](https://github.com/Samuele95/WebCat/assets/94041647/87984f6b-df70-4c6c-9027-97e081dbdd4c)
