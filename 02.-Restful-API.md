# RESTful API

**Purpose**

The purpose of the Apiary API is to document the necessary URL's and paths for scraping data and to understand the attributes and the formats of the returned data.

**Design**

The design of the API is formatted into three main pillars which represent the three data models used in our webpage. For each pillar, we have included ways to retrieve a list of all the items of a certain pillar and also a way to get a single entity from a certain pillar. Also, all of the data retrieved will be outputted in the JSON format.

In order to get the data for all entries of a particular pillar, one simply needs to know the general path. A call to retrieve all entries for a particular pillar yields a list of all the attractions to ensure easy of access to data for the user. This form of doing so enables users to easily traverse through the data and facilitates a uniformity of the returns.

In order to get the data for a single entity of a pillar, one must specify the name of the specific entity. We chose this design because to search for item ID would be impossible because we do not expect our users to know the ID of specific items they are searching for in our API. The ID's in our API are numbered randomly and does not follow a uniform ID pattern.

**Cities Endpoint**

The cities endpoint generates a list of all the cities and the cities' information as a list in JSON format. hTis endpoint is intended for mass scraping of our cities data for ease of access and returns all city objects in the database.

**Specific City Endpoint**

The specific city endpoint generates a JSON object for the specific city's information. This endpoint is intended for retrieving a single city information for ease of singular data access.

**Attractions Endpoint**

The attractions endpoint generates a list of all the attractions and the attractions' information as a list in JSON format. This endpoint is intended for mass scraping of our attractions data for ease of access and returns all attraction objects in the database.

**Specific Attraction Endpoint**

The specific attraction endpoint generates a JSON object for the specific attraction's information. This endpoint is intended for retrieving a single attraction information for ease of singular data access.

**Restaurants Endpoint**

The restaurants endpoint generates a list of all the restaurants and the restaurants' information as a list in JSON format. This endpoint is intended for mass scraping of our restaurants data for ease of access and returns all restaurants objects in the database.

**Specific Restaurant Endpoint**

The specific restaurants endpoint generates a JSON object for the specific restaurant's information. This endpoint is intended for retrieving a single restaurant information for ease of singular data access.

The full description of the API can be found [here](http://docs.sweetspots.apiary.io/#).