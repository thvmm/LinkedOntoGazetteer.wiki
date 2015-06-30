### Welcome to the [LinkedOntoGazetteer](http://aqui.io/log)!

***

The LinkedOntoGazetteer, or LOG project, is an ontological gazetteer built upon the data sources available in the Web of Data.

# 1. API

For access the LOG data we created a API that exposes several endpoints. Following we present a brief documentations about the exposed services and some usage examples. Currently our application is deployed on: [http://sandwich.lbd.dcc.ufmg.br:8080/linkedOntoGazetteerWeb/](http://sandwich.lbd.dcc.ufmg.br:8080/linkedOntoGazetteerWeb/), if you want to explore the contents access: [http://aqui.io/log](http://aqui.io/log).

# 1.1. Methods Documentation

+ **retrievePlacesByName(String name):** Search every place associated with the name passed as a parameter. Equivalent Gremlin query:
    `g.V('name', name).out('isName').as('x').in('type').has('entityType', 'PLACE').select(['x'])`
      
    + **Parameters:**
        + _name_ - Place name
    + **Endpoint:** _/api/place/name/{name}_
    + **Return:** List of places and place attributes.
    
+ **retrieveAllEntitiesByName(String name):** Search for all entities related to a given name, independently of their class. Equivalent Gremlin query:    
    `g.V('name', name).out('isName')`

    + **Parameters:**
        + _name_ - Entity name
    + **Endpoint:** _/api/entity/name/{name}_  
    + **Return**: List of entity identifiers.

+ **isPlace(Long id):** Verify if the entity identified by _id_ is a place. Equivalent Gremlin query: 
	`g.v(id).in('type').has('entityType', 'PLACE').hasNext()`

    + **Parameters:**	
        + _id_ - Entity identifier        
    + **Endpoint:** _/api/isPlace/{id}_
    + **Return:** _True_ if _id_ is a place identifier. _False_ otherwise.

+ **retrieveNamesByPlaceId(Long placeId):** Search all names for a given place. Equivalent Gremlin query:
	`g.v(placeId).in('isName')`

    + **Parameters:**
        + _placeId_ - Place identifier
    + **Endpoint:** _/api/name/place/{placeId}
    + **Return:** List of names for the given place.

+ **retrieveRelatedEntities(Long placeId):** Search all non-place entities that have a relationship with the place identified by _placeId_. Equivalent Gremlin query:
	`g.v(placeId).in('related')`
    + **Parameters:**
		+ _placeId_ - Place identifier
    + **Endpoint:** _/api/entity/relatedPlace/{placeId}_
    + **Return:** List of non-places related with the place identified by _placeId_.
    
+ **retrieveRelatedPlacesByEntityName(String entityName):** Search for all places related to entities associated to a name equal to _entityName_. Equivalent Gremlin query:
	`g.V('name', entityName).out('isName').as('n').out('related').as('p').in('type').has('entityType', 'PLACE').select(['n','p']).dedup()`
    + **Parameters:**
		+ _entityName_ - A name related to an entity.
    + **Endpoint:** _/api/place/entity/name/{name}_
    + **Return:** List of places related with entities named as _entityName_. The list elements are pairs [n_id, p_id], where n_id is the entity identifier and p_id a place identifier.

+ **retrievePlacesInRectangle(Point a, Point b, String reference):** Search all places contained by a rectangle defined by the points _a_ and _b_. _reference_ specifies the source to be considered for the point location: GeoNames, DBPedia, Freebase or LinkedGeoData. Equivalent Gremlin query:
	`g.query().has(reference,WITHIN, Geoshape.box(a.x, a.y, b.x, b.y)).vertices()`
    + **Parameters:**
        + _a_ - Top left vertex
        + _b_ - Bottom right vertex
        + _reference_ - Source of location data: GeoNames, DBPedia, Freebase or LinkedGeoData
    + **Endpoint:** _/api/place/inRectangle/{reference}_
    + **Return:** List of places and their attributes.
    
+ **retrievePath(Long fromPlaceId, Long toPlaceId, int maxSize):** Search for a path in the graph, starting at _fromPlaceId_ until _toPlaceId_, using _containedBy_ edges. If the _maxSize_ is undefined, the default value is 5. Equivalent Gremlin query:
	`g.v(fromPlaceId).out('containedBy').loop(1){it.object.id != toPlaceId && it.loops < maxSize}.path`
    + **Parameters:**
        + _fromPlaceId_ - Place identifier
        + _toPlaceId_ - Place identifier
        + _maxSize_ - Maximum path size. Default value is 5
    + **Endpoint:** _/api/place/path/{fromPlaceId}/{toPlaceId}_
    + **Return:** List with vertex identifiers along the path. All possible paths with lengths under _maxSize_ are returned.

+ **isContainedBy(String pNameA, String pNameB):** Verify if a place whose name equals _pNameA_ is contained by another place whose name equals _pNameB_. Equivalent Gremlin query:
	`g.V('name', pNameA).out('isName').as('from').out('containedBy').as('to').in('isName').has('name', pNameB).select(['from','to']).dedup()`
    + **Parameters:**
        + _pNameA_ - Place name
        + _pNameB_ - Place name
    + **Endpoint:** _/api/place/name/containedBy/{pNameA}/{pNameB}_
    + **Return:** Pairs of place identifiers that follow the _contained by_ constraint. Returns all pairs, if the toponyms are ambiguous.
    
+ **isContainedBy(Long placeIdA, Long placeIdB):** Verify if the place identified by _placeIdA_ is contained by place _placeIdB_. Equivalent Gremlin query:
	`g.v(placeIdA).out('containedBy').filter{it.id == placeIdB}.hasNext()`
    + **Parameters:**
        + _placeIdA_ - Place identifier
        + _placeIdB_ - Place identifier
    + **Endpoint:** _/api/place/id/containedBy/{placeIdA}/{placeIdB}_
    + **Return:** _True_ if _placeIdB_ contains _placeIdA_. _False_ otherwise.
    
+ **retrievePlaceAdjacentListByName(String name):** Search all places named after the given parameter, and their graph-adjacent list. Equivalent Gremlin query:
	`g.V('name', name).out('isName').groupBy{it}{it.both('containedBy')}{it.findAll{it.in('type').has('entityType', 'PLACE')}}.cap`
    + **Parameters:**
        + _name_ - Place name
    + **Endpoint**: _/api/place/name/adjacentList/{name}_
    + **Return**: Adjacent lists of the places named _name_.
    
+ **retrievePlaceAdjacentList(Long placeId):** Retrieve the graph-adjacent list of a place identified by _placeId_. Equivalent Gremlin query:
	`g.v(placeId).both.filter{it.in('type').has('entityType', 'PLACE').hasNext()}.gather`
    + **Parameters:**
        + _placeId_ - Place identifier
    + **Endpoint:** _/api/place/id/adjacentList/{placeId}_
    + **Return:** Adjacent list of the places.


# 1.2. Usage samples

1.2.1 Sample 1 - Search by place name

	import  requests , json
	baseUrl = "http://sandwich.lbd.dcc.ufmg.br:8080/linkedOntoGazetteerWeb/"
	apiService = "api/place/name/"
	placeName = "BH"
	url = baseUrl + apiService + placeName

	r = requests.get(url)

	#Print  response  body  text
	print r.text

1.2.2 Sample 2 - Search by place name

	import requests, json
	baseUrl = "http://sandwich.lbd.dcc.ufmg.br:8080/linkedOntoGazetteerWeb/"

	apiService = "api/place/name/" 
	placeName = "BH"

	url = baseUrl + apiService + placeName
	r = requests.get(url)

	#Print the request status --- 200 is OK
	print "REQUEST STATUS:" + str(r.status_code)

	results = r.json()['results']

	for result in results:
			print "DBPedia ID: " + str(result['dbpediaId']) + "\t\tGeoNames ID: " + str(result['geonamesId']) + "\t\tFreebase ID: " + str(result['freebaseId'])