Welcome to the storage-services wiki!

Storage services are the gateway for handling data related requests, either from local database or external data sources. Below is the list of URI for all resources that exist in storage services.  

1. GET /lifefit-ss/person/{personId}  HTTP/1.1  
   Accept: application/json  

2. GET /lifefit-ss/person/{personId}/goal  HTTP/1.1  
   Accept: application/json  

3. GET /lifefit-ss/person/{personId}/measurehistory/{measureId}  HTTP/1.1  
   Accept: application/json  

4. GET /lifefit-ss/person/{email}/{password}  HTTP/1.1  
   Accept: application/json  

5. GET /lifefit-ss/person/hp/{measureId}  HTTP/1.1  
   Accept: application/json  

6. PUT /lifefit-ss/person/{personId}/goal  HTTP/1.1  
   Accept: application/json  
   Content-Type: application/json  
   {  
     "idGoal":1
     "goalTarget": 4000  
   }  

7. POST /lifefit-ss/person/{personId}/goal  HTTP/1.1  
   Accept: application/json  
   Content-Type: application/json  
   {  
     "goalTarget": 4000  
   } 

8. POST /lifefit-ss/person/{personId}/hp  HTTP/1.1  
   Accept: application/json  
   Content-Type: application/json  
   {  
     "value": 200,  
     "measure": {  
        "idMeasure":1,  
        "measureName": "height",  
        "measureType": "double",  
        "goalFlag": null}  
   }  

