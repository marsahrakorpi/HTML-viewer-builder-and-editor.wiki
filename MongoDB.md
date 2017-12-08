# MongoDB Implementation

## MongoDB

More info about MongoDB can be found here: ["What is MongoDB?"](https://www.mongodb.com/what-is-mongodb).<br>
Library for MongoDB: [MongoDB Java Driver](https://mongodb.github.io/mongo-java-driver/).<br>
Cloud hosting with [mLab](https://mlab.com/).

## Why MongoDB?

Creating and Editing HTML Elements are handled through a MongoDB implementation, purely because I wanted to know how to implement MongoDB in a Java program. Opening a connection to a DB every time is horribly inefficient, and it means that **Element specific attributes are not available offline**. In a real production environment everything would be, for example, in local .json files to massively speed up the responsiveness of the program. It is also a simpler and easier solution. 

**The MongoDB implementation was done purely for learning reasons. It makes no sense in a production envirnoment.**

## Why MongoDB instead of MySQL?

As is explained at ["What is MongoDB?"](https://www.mongodb.com/what-is-mongodb)

- MongoDB stores data in flexible, JSON-like documents, meaning fields can vary from document to document and data structure can be changed over time

This works extremely well with HTML elements, because they do not share the same attributes as one another. Every element has its own specific attributes, and handling this in a relational SQL database is not a logical option. This is why a NoSQL database works perfectly, because every single element can have a varying amount and types of attributes. 

The other option that was considered for this project was [Apache CouchDB](http://couchdb.apache.org/). However, Mongo was a bit better with readily available hosting through [mLab](https://mlab.com/).

## .json

The HTML elements are stored in the MongoDB as .json, and are parsed in the program with the [JSON-Java](https://github.com/stleary/JSON-java) library.

Here are two examples of HTML elemnts in the database that have valid entries:

**\<img>**
```js
{
    "_id": {
        "$oid": "*************"
    },
    "name": "<img>",
    "description": "Defines an image",
    "tag": "<img src=\"\" alt=\"\" height=\"\" width=\"\">",
    "attributes": [
        {
            "src": [
                {
                    "unit": [
                        "URL"
                    ]
                },
                {
                    "action": [
                        "upload"
                    ]
                }
            ]
        },
        {
            "alt": [
                {
                    "unit": [
                        "text"
                    ]
                }
            ]
        },
        {
            "width": [
                {
                    "unit": [
                        "pixels"
                    ]
                }
            ]
        },
        {
            "height": [
                {
                    "unit": [
                        "pixels"
                    ]
                }
            ]
        },
        {
            "align": [
                {
                    "value": [
                        "top",
                        "bottom",
                        "middle",
                        "left",
                        "right"
                    ]
                },
                {
                    "unit": []
                }
            ]
        },
        {
            "border": [
                {
                    "unit": [
                        "pixels"
                    ]
                }
            ]
        },
        {
            "crossorigin": [
                {
                    "value": [
                        "anonymous",
                        "use-credentials"
                    ]
                }
            ]
        },
        {
            "hspace": [
                {
                    "unit": [
                        "pixels"
                    ]
                }
            ]
        },
        {
            "ismap": [
                {
                    "value": [
                        "true",
                        "false"
                    ]
                },
                {
                    "unit": []
                }
            ]
        },
        {
            "longdesc": [
                {
                    "unit": [
                        "URL"
                    ]
                }
            ]
        },
        {
            "vspace": [
                {
                    "unit": [
                        "pixels"
                    ]
                }
            ]
        }
    ]
}
```
**\<h1>**
```js
{
    "_id": {
        "$oid": "*************"
    },
    "name": "<h1>",
    "description": "Defines a heading of Size 1",
    "tag": "<h1>New Element<\/h1>",
    "attributes": [
        {
            "text": [
                {
                    "text": []
                }
            ]
        },
        {
            "align": [
                {
                    "value": [
                        "top",
                        "bottom",
                        "middle",
                        "left",
                        "right"
                    ]
                },
                {
                    "unit": []
                }
            ]
        }
    ]
}
```

Both elements have correct tag information, and their element specific attributes are specified.

Here is an example of an incomplete database entry:

**\<br>**
```java
{
    "_id": {
        "$oid": "*************"
    },
    "name": "<br>",
    "description": "Inserts a single line break",
    "tag": "<br>New Element<\/br>",
    "attributes": []
}
```

As can be noted here, the tag \<br>New Element<\/br> makes no sense, and will be incorrectly interpreted by the program. It will still be able to create the tag and it should display fine, because the [jsoup: Java HTML Parser](https://jsoup.org/) library is capable of handling invalid HTML.  It will, however, create text after the \<br> saying "new element" and add another \<br> after, because jsoup is trying to figure out what's going on with the HTML

***

An abridged version of parsing the .json respone from the database:

```java

JSONArray attrObj;
JSONObject object = new JSONObject(doc.toJson());

attrObj = object.getJSONArray("attributes");
    for (int i = 0; i < attrObj.length(); i++) {
	JSONObject objectFromArray = attrObj.getJSONObject(i);
			Iterator<String> iterator = objectFromArray.keys();
			while (iterator.hasNext()) {
                            JSONArray keyArray = objectFromArray.getJSONArray(key);
                            for (int j = 0; j < keyArray.length(); j++) {
                                 JSONObject lastObject = keyArray.getJSONObject(j);
                                 String type = lastObject.names().get(0).toString();
                                 //Depeding on the type of the attribute, it will start building the UI.
                                 //Having set values or being able to input px, em, % etc will have different results
                            }
                        }  
    }
```