# Wat is SparQL
SparQL is de database omgeving van het NMVW. De database bevat de volledige collectie van alle 4 de musea die onder deze vereniging vallen.

# De Collectie
De collectie bestaat uit alles dat digitaal gearchiveerd is door de musea. Het bevat veel informatie zoals titels, data, beschrijvingen, locatie, jaartal, tijdperken, onderdeel van verzameling etc.

De collectie kan aangesproken worden door middel van verschillende keywords. Zo is het mogelijk om bijvoorbeeld objecten binnen de collectie te vinden die gerelateerd zijn aan een eerder gevonden onderwerp.

Of zoals in het geval van deze applicatie: alle objecten die binnen een bepaalde Japanse Prefectuur voorkomen.

# De Query
De query die ik gebruik ziet er als volgt uit:

``PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>``
``PREFIX dc: <http://purl.org/dc/elements/1.1/>``
``PREFIX dct: <http://purl.org/dc/terms/>``
``PREFIX skos: <http://www.w3.org/2004/02/skos/core#>``
``PREFIX edm: <http://www.europeana.eu/schemas/edm/>``
``PREFIX foaf: <http://xmlns.com/foaf/0.1/>``

``SELECT ?cho ?title ?placeName ?type ?imageLink WHERE {``
   	``<https://hdl.handle.net/20.500.11840/termmaster22046> skos:narrower* ?place .``
  ``VALUES ?type {"Brief"}``
   	``?place skos:prefLabel ?placeName .``
   	``?cho dct:spatial ?place .``
	``?cho dc:type ?type .``
	``?cho dc:title ?title .``
    ``?cho foaf:depiction ?imageLink .``
 
  
    ``#    FILTER langMatches(lang(?title), "ned")``

``}``

De query haalt als allereerst allemaal prefixes op van verschillende domeinen.
Deze prefixes zijn door verschillende instanties gestandaardiseerd. Ze zijn er om te kunnen navigeren in de database door verschillende relaties aan te roepen. Door een combinatie van de prefixes te gebruiken kun je heel specifiek data opvragen uit de SparQL database. De uitput van deze database is in JSON format.