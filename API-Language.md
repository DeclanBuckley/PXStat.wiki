## Create
This method without any parameters will return the featured models from the front page of OurBricks. If the ``q`` parameter is given, it will instead search the database for the given query. This resource accepts only ``GET`` requests.

**Authentication:** 
  `Anonymous` 

**Privilege :** 
  `None` 

**Method:** 
  `PxStat.System.Settings.Language_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `LngIsoCode `| string | | Blah blah blah |
| `LngIsoName `| string | | Blah blah blah |

**Return:** `Array` of `Object`

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `LngIsoCode `| string | Blah blah blah |
| `LngIsoName `| string |Blah blah blah |

## Read
This method without any parameters will return the featured models from the front page of OurBricks. If the ``q`` parameter is given, it will instead search the database for the given query. This resource accepts only ``GET`` requests.

**Authentication:** 
  `Anonymous` 

**Privilege :** 
  `None` 

**Method:** 
  `PxStat.System.Settings.Language_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `LngIsoCode `| string | | Blah blah blah |
| `LngIsoName `| string | | Blah blah blah |

**Return:** `Array` of `Object`

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `LngIsoCode `| string | Blah blah blah |
| `LngIsoName `| string |Blah blah blah |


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


<h3 class="subsection-title">Methods</h3>
<dl>

<dt>
<h4 class="name" id="commitWiki"><span class="type-signature">&lt;static> </span>commitWiki<span class="signature">(repo, cb)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Commits all changes that were applied to the wiki due to re-generating the API docs.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>repo</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>information about the wiki repo to be committed</p>
<h6>Properties</h6>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>url</code></td>
<td class="type">
<span class="param-type">String</span>
</td>
<td class="description last"><p>github url to the repo</p></td>
</tr>
<tr>
<td class="name"><code>dir</code></td>
<td class="type">
<span class="param-type">String</span>
</td>
<td class="description last"><p>directory into which the repo is currently checked out</p></td>
</tr>
</tbody>
</table>
</td>
</tr>
<tr>
<td class="name"><code>cb</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>called back when wiki is committed</p></td>
</tr>
</tbody>
</table>

