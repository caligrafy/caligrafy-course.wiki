The most effective way to test the API is to use a service like [Postman](https://www.getpostman.com/). Postman is a great tool that allows to create `GET`, `POST`, `PUT` and `DELETE` requests without any extra coding.
We will use the example of the book application throughout.

1. Let's first create the routes
In the `/application/config/routing/web.php`, you will need to activate API access and define the routes
```php
try {
    // Activate the API access
    Auth::activateAPI();

    Route::get('/books', 'BookController@readAll'); // returns all books in the database books table
    Route::post('/books', 'BookController@create'); // expects a form with all book attributes to create a book record
    Route::put('/books/{id}', 'BookController@update'); // expects a form with all the book attributes to update for book with specified id
    Route::delete('/books/1', 'BookController@remove'); // deletes book with specified id

    Route::run();

} catch(Exception $e) {
  // error handling goes here
}
```
> If you don't want to give API access then you just need to comment out the `Auth::activateAPI()` method


2. Create a `books` table in your database and a `Book` model.

> If you need to know more about creating a `Model`, you can read further about it in the respective section of this documentation

3. Create the `BookController`

In order to output a result, whether an HTML page or a JSON output, you need to return a `View` from the `Controller`. When you first start your project, you most likely don't have any HTML pages or Pug pages created. You however might want to test your api service. In order to help you achieve that, you can return a view that has a `null` template name. 
```php
use Caligrafy\Controller;

class BookController extends Controller {
    public function readAll()
    {
       $this->associate('Book', 'books'); // define the context
       return view(null, $this->all()); // notice the null 
    }

    public function create()
    {
      $this->associate('Book', 'books'); // define the context
      $parameters = $this->request->parameters(); // get all the parameters posted
      $book = new Book();
      $book->title = isset($parameters['title'])? $parameters['title'] : $book->title;
      $book->author = isset($parameters['author'])? $parameters['author'] : $book->author;
      return view(null, $this->save($book));
    }

    public function update()
    {
      $this->associate('Book', 'books'); // define the context
      $book = $this->find(); // finds the book from id specified in the URI

      $parameters = $this->request->parameters(); // get all the parameters posted
      $book->title = isset($parameters['title'])? $parameters['title'] : $book->title; // take the title only if it is set in the post
      $book->author = isset($parameters['author'])? $parameters['author']: $book->author;
      return view(null, $this->save($book));
      
    }

    public function remove()
    {
      $this->associate('Book', 'books'); // define the context
      $book = $this->find(); // finds the book from id specified in the URI
      return view(null, $this->delete());
    }

}
```
In the future, when you have Pug template created, you just replace the `null` with the name of the template. And guess what? this does not impact the output of your api.

> If you need to know more about creating a `Controller`, you can read further about it in the respective section of this documentation

### Testing the API

Several ways can be used to test the API. We recommend using [Postman](https://www.getpostman.com/) as an API client to avoid extra coding.

+ For all requests through `Postman`, you need to do the following:
In the `Headers` tab, add an 'Accept' key and give it a value 'application/json'. 
This instructs the server that the client needs a JSON output.

+ For `GET` and `DELETE`, you can test them without any additional settings. All you need to do is enter the respective URI for each.

+ For `POST` you need to provide inputs through the `Body` of the request. There are different ways to do this in Postman
    + **Option 1** - In the `Body` tab, select `form-data`: this option allows you to mimic an HTML form that could support both text and files. You need to make sure that all the required inputs for the model are entered appropriately. If your application supports file uploading, then you would probably want to test the API using this option. 

         > After you add your `form-data` inputs, verify that in the `Headers` section, you have another key `Content-Type` that got added with value either `multipart/form-data` or `application/json`. If not, you should add it manually.
    
    + **Option 2** - In the `Body` tab, select `x-www-form-urlencoded`: this option allows you to send the entire content as a giant query string. This option could be used if you don't have large inputs (such as files) that need to be transferred to the server. Similarly, you need to make sure that all the required inputs for the model are entered appropriately. If your application supports file uploading, this option will not work. 
    
         > After you add your `x-www-form-urlencoded` inputs, verify that in the `Headers` section, you have another key `Content-Type` that got added with value `application/x-www-form-urlencoded`. If not, you should add it manually.

    - **Option 3** - In the `Body` tab, select `raw`: this option allows you to send a raw file using the format of your choice. The format could be changed to `Text` or `JSON` or `XML` etc. by clicking on the `Text` dropdown.
Then you could type directly in the body the content you want to send in the desired format. 

        > After you add your `raw` inputs in a format, verify that in the `Headers` section, you have another key `Content-Type` that got added with value `application/json` (if the format you chose was JSON). 

+ For `PUT`, since our framework spoofs a `POST` method, options 1 and 2 above won't work. Only option 3 could work. If your application supports file uploading, then you should test the API as a `POST` and add a `_method` key in the `Body` that has the value `PUT`. 
