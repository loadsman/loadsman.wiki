### Get framework data

`POST /loadsman/framework/get-data`

*Format example*:

```json
{
  "data": {
    "name": "Laravel Framework",
    "version": "5.2.45",
    "features": [
      "rule-list"
    ]
  }
}
```

### Get all rules

`POST /loadsman/rules/get-many`

*Format example*:

```json
{
  "data": [
    {
      "uri": "api/ad-urls/get-many-for-user",
      "name": null,
      "router": "Laravel",
      "methods": [
        "POST"
      ]
    },
    {
      "uri": "api/users/get-many",
      "name": null,
      "router": "Laravel",
      "methods": [
        "POST"
      ]
    }
  ]
}
```