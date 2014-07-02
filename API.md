# API Endpoints

### Issue Endpoints

`GET http://www.longboxed.com/api/v1/issues/`

`GET http://www.longboxed.com/api/v1/<issue_id>`

`GET http://www.longboxed.com/api/v1/thisweek/`

### Title Endpoints

`GET http://www.longboxed.com/api/v1/titles/`

`GET http://www.longboxed.com/api/v1/titles/<title_id>`

`GET http://www.longboxed.com/api/v1/titles/<title_id>/issues/`

`GET http://www.longboxed.com/api/v1/titles/autocomplete/`

### Publisher Endpoints

`GET http://www.longboxed.com/api/v1/publishers/`

`GET http://www.longboxed.com/api/v1/publishers/<publisher_id>`

`GET http://www.longboxed.com/api/v1/publishers/<publisher_id>/titles/`

### User Endpoints

`GET http://www.longboxed.com/api/v1/users/login`

`GET http://www.longboxed.com/api/v1/<user_id>/pull_list/`

`POST http://www.longboxed.com/api/v1/<user_id>/pull_list/`

`DELETE http://www.longboxed.com/api/v1/<user_id>/pull_list/`

`GET http://www.longboxed.com/api/v1/<user_id>/bundles/`