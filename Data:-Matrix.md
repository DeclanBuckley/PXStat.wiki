
Matrix API Details



## Description
This method without any parameters will return the featured models from the front page of OurBricks. If the ``q`` parameter is given, it will instead search the database for the given query. This resource accepts only ``GET`` requests.





| Namespaces | Class | Method | Authentication | Privilege | Parameters |
| :--- | :--- | :--- | :--- | :--- | :--- |
| PxStat.System.Settings | Language_API | Read | Anonymous | None |{"LngIsoCode":"char(2)"} |




**Data examples**

Partial data is allowed.

```json
{
    "LNG_ISO_CODE": "en"
}
```

Example response:

```json
[
  {
    "content" : "Here is an instruction how to deploy this project.",
    "format" : "markdown",
    "slug" : "deploy",
    "title" : "deploy"
  },
  {
    "content" : "Our development process is described here.",
    "format" : "markdown",
    "slug" : "development",
    "title" : "development"
  },{
    "content" : "*  [Deploy](deploy)\n*  [Development](development)",
    "format" : "markdown",
    "slug" : "home",
    "title" : "home"
  }
]
```


