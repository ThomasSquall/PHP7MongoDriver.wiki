**[Previous](https://github.com/ThomasSquall/PHP7MongoDriver/wiki/Find-documents-from-a-collection)**
## Listing all the available collections

With the adapter instantiated just run

``` php
$collections = $adapter->listCollections();
```

To see the name of the available collections you could run the following:

``` php
$collections = $adapter->listCollections();

foreach ($collections as $key => $collection)
{
    echo "Collection number $key name: $collection->name <br>";
}
```

**[Previous](https://github.com/ThomasSquall/PHP7MongoDriver/wiki/Find-documents-from-a-collection)**