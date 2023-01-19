As an admin, I would like to make season.
In a season, I can handle moderators, drivers, tracks, races, results

So we need:
POST - /season
POST - /season/{seasonId}/race OR /race/ with body in seasonId
  we have to take care to have a permission
UPDATE - /season/{seasonId}/race/{id}
GET  - /season/{seasonId}/race/{id} OR /race/{id} OR we should add it back all information in /season/{id} with OData