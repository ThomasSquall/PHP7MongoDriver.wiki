**[Previous](https://github.com/ThomasSquall/PHP7MongoDriver/wiki/Connect-to-your-database)**
|
**[Next](https://github.com/ThomasSquall/PHP7MongoDriver/wiki/Find-documents-from-a-collection)**

## Insert documents into a collection

Once you have instantiated your adapter you are ready to populate your database.

To do so just call one of the following methods.

### Insert method

Example using array:

``` php
$person =
[
    'name' => 'Thomas',
    'surname' => 'Cocchiara',
    'nationality' => 'Italian'
];

$adapter->insert('people', $person); // people is the collection
```
Example using class:

``` php
class Person
{
    var $name;
    var $surname;
    var $nationality;

    public function __construct($name, $surname, $nationality)
    {
        $this->name = $name;
        $this->surname = $surname;
        $this->nationality = $nationality;
    }
}

$person = new Person('Thomas', 'Cocchiara', 'Italian');

$adapter->insert('people', $person); // people is the collection
```

### Bulk insert method

Example using array:

``` php
$thomas =
[
    'name' => 'Thomas',
    'surname' => 'Cocchiara',
    'nationality' => 'Italian'
];

$another =
[
    'name' => 'Another',
    'surname' => 'Awesome',
    'nationality' => 'Developer'
]

$adapter->bulkInsert('people', [$thomas, $another]); // people is the collection
```
Example using class:

``` php
class Person
{
    var $name;
    var $surname;
    var $nationality;

    public function __construct($name, $surname, $nationality)
    {
        $this->name = $name;
        $this->surname = $surname;
        $this->nationality = $nationality;
    }
}

$thomas = new Person('Thomas', 'Cocchiara', 'Italian');
$person = new Person('Another', 'Awesome', 'Developer');

$adapter->bulkInsert('people', [$thomas, $another]); // people is the collection
```

**NB:** If the collection does not exist it will be automatically generated.

**NBx2:** You can add objects containing different fields, the collection will automatically fit, but it's not suggested as it will be difficult to work with them later.

**[Previous](https://github.com/ThomasSquall/PHP7MongoDriver/wiki/Connect-to-your-database)**
|
**[Next](https://github.com/ThomasSquall/PHP7MongoDriver/wiki/Find-documents-from-a-collection)**