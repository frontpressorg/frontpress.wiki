## Configuration file ``frontpress.json``

There are a few options you can configure on your ``frontpress.json`` file.

| Property name   	| What it is?                                                            	| Sample value                                                           	| Is required? 	|
|-----------------	|------------------------------------------------------------------------	|------------------------------------------------------------------------	|--------------	|
| restApiUrl      	| The root of your wordpress rest endpoint url.                          	| https://public-api.wordpress.com/rest/v1.1/sites/en.blog.wordpress.com 	| true         	|
| pageSize        	| How many posts by page.                                                	| 5                                                                      	| false        	|
| disqusShortname 	| Your disqus shortname                                                  	| frontpress                                                             	| false        	|
| overrides       	| An object with propeties to override default values from endpoint api. 	| Take a look the table bellow                                           	| false        	|


### Overrides

Overrides are part of frontpress.json file and it is object with propeties to override default values from endpoint api. For instance, even if your blog's titlé is 'My blog Title', here you can override this value.

| Override property | What is it?                      | Sample value.                                                                   |
|-------------------|----------------------------------|---------------------------------------------------------------------------------|
| title             | Blog title, homepage title tag | "Frontpress - This title is overwritten by frontpress.json configuration file." |

**None** of overrides values are required.

**Sample** ``frontpress.json``` file:

````javascript
{
  "restApiUrl": "https://public-api.wordpress.com/rest/v1.1/sites/en.blog.wordpress.com",
  "pageSize": "5",
  "disqusShortname": "frontpress",
  "overrides": {
    "title": "Frontpress - This title is overwritten by frontpress.json configuration file."
  }
}
````
