**[Previous](https://github.com/ThomasSquall/PHP7MongoDriver/wiki/Insert-documents-into-a-collection)**
|
**[Next](https://github.com/ThomasSquall/PHP7MongoDriver/wiki/Listing-all-the-collections)**

## Find documents from a collection

As per insert, what you need is an adapter an nothing else.

Use one of the following methods to retrieve documents.

### Find method

Example:

``` php
$people = $adapter->find("people");

foreach ($people as $key => $person)
{
    echo "Person number $key:<br>";
    echo "Name: $person->name<br>";
    echo "Surname: $person->surname<br>";
    echo "Nationality: $person->nationalyty<br><hr>"
}
```

### Find one method

Example:

``` php
$people = $adapter->findOne("people");

$person = $people[0];

echo "Person:<br>";
echo "Name: $person->name<br>";
echo "Surname: $person->surname<br>";
echo "Nationality: $person->nationalyty<br><hr>"

```

**NB:** In both cases the returned object is a \MongoDriver\Result object which can be iterated like an array.
This is why with the findOne method you still need to use it as an array.

**[Previous](https://github.com/ThomasSquall/PHP7MongoDriver/wiki/Insert-documents-into-a-collection)**
|
**[Next](https://github.com/ThomasSquall/PHP7MongoDriver/wiki/Listing-all-the-collections)**