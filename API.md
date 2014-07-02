# API Endpoints

All arguments to the api are to be given as url parameters

### Issue Endpoints

`GET http://www.longboxed.com/api/v1/issues/?date=2014-06-24`

`GET http://www.longboxed.com/api/v1/issues/<issue_id>`

`GET http://www.longboxed.com/api/v1/issues/thisweek/`

### Title Endpoints

`GET http://www.longboxed.com/api/v1/titles/`

`GET http://www.longboxed.com/api/v1/titles/<title_id>`

`GET http://www.longboxed.com/api/v1/titles/<title_id>/issues/`

`GET http://www.longboxed.com/api/v1/titles/autocomplete/?query=<search_string>`

### Publisher Endpoints

`GET http://www.longboxed.com/api/v1/publishers/`

`GET http://www.longboxed.com/api/v1/publishers/<publisher_id>`

`GET http://www.longboxed.com/api/v1/publishers/<publisher_id>/titles/`

### User Endpoints

`GET http://www.longboxed.com/api/v1/users/login`

`GET http://www.longboxed.com/api/v1/users/<user_id>/pull_list/`

`POST http://www.longboxed.com/api/v1/users/<user_id>/pull_list/?title_id=<title_id>`

`DELETE http://www.longboxed.com/api/v1/users/<user_id>/pull_list/?title_id=<title_id>`

`GET http://www.longboxed.com/api/v1/users/<user_id>/bundles/`