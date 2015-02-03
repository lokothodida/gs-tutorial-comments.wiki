The second part of this tutorial involves solidifying the codebase and employing some better programming practices to ensure that the code can be read, modified and maintained more efficiently. This involves separating certain bits of logic into a class. We will also do some basic validation and filtering on the comments to prevent unsafe content being injected into the comments files.

## How we will tidy the code
In the comments.php file, we want to minimize the amount of code used whilst keeping it expressive and easy to understand/debug. To do this, we will create a Comment class that will house a number of methods (functions) which will perform exactly the jobs that were done before. The new comments_main function will look like this:

```php
// main display
function comments_main() {
  // ensure that the class is loaded
  require_once(COMMENTSPLUGINPATH . 'comment.class.php');

  // useful variables
  $slug = get_page_slug(false);
  $file = COMMENTSDATAPATH . $slug . '.xml';

  // first, display the comments box
  Comment::displayCommentsBox();

  // now process the form if it has been submitted
  if (!empty($_POST['submitComment'])) Comment::addComment($slug, $_POST);

  // finally, display the comments
  Comment::displayComments($slug);
}
```

See how each of the major steps has been encapsulated in a method, but the step-by-step procedure is still clear? We've also not polluted the global namespace with lots of global helper functions. This is one of the major benefits of using classes to help structure the code.

## Creating the `Comment` class
Create a file in the plugins/comments folder called `comment.class.php`. This will be where the lion's share of this section will take place.

### Basic skeleton
So according to what has been shown above, we need to implement the following (public) methods in the class:

#### comment.class.php
```php
<?php

class Comment {
  // == STATIC ==
  // display the comments html box
  public static function displayCommentsBox() {
    // ...
  }

  // given a slug and comment data, append that comment to the existing ones
  public static function addComment($slug, array $data) {
    // ...
  }

  // given a slug, display the comments for that page
  public static function displayComments($slug) {
    // ...
  }
}
```

(We will also create a lot of private helper methods along the way to implement these procedures.)

##### `displayCommentsBox()`

Pretty simple job here - just copy and paste what we had from the original box procedure.

```html+php
...
// display comments box
public static function displayCommentsBox() {
  ?>
  <h3>Comments</h3>
  <form method="post" action="">
    <input name="author"/>
    <textarea name="content"></textarea>
    <input name="submitComment" type="submit"/>
  </form>
  <?php
}
...
```

##### `addComment()`

This is quite a bit more involved. We can first just copy-paste the code we initially had:

```html+php
...
// given a slug and comment data, append that comment to the existing ones
public static function addComment($slug, array $data) {
  // check if there is already a file to add the comment to
  if (!file_exists($file)) {
    $xml = new SimpleXMLExtended('<comments/>');
    $xml->saveXML($file);
  }

  // add the comment (as a 'comment' node)
  $xml = new SimpleXMLExtended($file, 0, true);

  $comment = $xml->addChild('comment');
  $comment->author = $_POST['author'];
  $comment->pubdate = time();
  $comment->content = $_POST['content'];

  $xml->saveXML($file);
}
...
```

Then fix the `$file` variable and change `$_POST` to `$data` (since `$_POST` is what will be passed to the function anyways). But the function can (and should) be more powerful than this if we want to have more flexible and extensible code. For example, the success of the file creation is partially dependent on the existence of the correct folder. But if there was an error in creating the folder, it would be helpful to know that before trying to create the comment file. The changes we will implement will do just this.

Firstly, let's assume that we have a method called `createDataDirectory` that attempts to create the data directory, and returns a pair of values - a success boolean (true if it succeeded) and a message stating what happened.

```html+php
...
// given a slug and comment data, append that comment to the existing ones
public static function addComment($slug, array $data) {
  // create the directory (if need be)
  list($succ, $msg) = self::createDataDirectory();

  ...
}
...
```

Now, if the directory was created successfully, we will create the correct comment file (if need be). Again, we will assume that there is a private method that will do this (we will implement them soon). This method will also return the filename of the created file.

```html+php
...
// given a slug and comment data, append that comment to the existing ones
public static function addComment($slug, array $data) {
  // create the directory (if need be)
  list($succ, $msg) = self::createDataDirectory();

  // create the comments file (if need be, and if possible)
  if ($succ) list($succ, $msg, $file) = self::createCommentsFile($slug);
  ...
}
...
```

Now if *that* is successful, we can do as we did before with the XML file.

```html+php
...
// given a slug and comment data, append that comment to the existing ones
public static function addComment($slug, array $data) {
  // create the directory (if need be)
  list($succ, $msg) = self::createDataDirectory();

  // create the comments file (if need be, and if possible)
  if ($succ) list($succ, $msg, $file) = self::createCommentsFile($slug);

  // open the comments file and add the comment as a node
  if ($succ) {
    $xml = new SimpleXMLExtended($file, 0, true);

    // comment node
    $comment = $xml->addChild('comment');
    $comment->author = $_POST['author'];
    $comment->pubdate = time();
    $comment->content = null;
    $comment->content->addCData($_POST['content']);

    $succ = $xml->saveXML($file);

    if ($succ) {
      $msg = 'Comment added successfully';
    }
  }
  ...
}
...
```

Notice that I have made it so that the content is added with a CData block. This prevents the information from being parsed in the XML file, preventing harmful content being submitted without using `htmlentities()` to format the whole string.

Lastly, we return the success status and the accompanying message.

```html+php
...
// given a slug and comment data, append that comment to the existing ones
public static function addComment($slug, array $data) {
  // create the directory (if need be)
  list($succ, $msg) = self::createDataDirectory();

  // create the comments file (if need be, and if possible)
  if ($succ) list($succ, $msg, $file) = self::createCommentsFile($slug);

  // open the comments file and add the comment as a node
  if ($succ) {
    $xml = new SimpleXMLExtended($file, 0, true);

    // comment node
    $comment = $xml->addChild('comment');
    $comment->author = $_POST['author'];
    $comment->pubdate = time();
    $comment->content = null;
    $comment->content->addCData($_POST['content']);

    $succ = $xml->saveXML($file);

    if ($succ) {
      $msg = 'Comment added successfully';
    }
  }
  
  return array(
    'success' => $succ,
    'message' => $msg);
}
...
```

##### `createDataDirectory()`

The procedure is relatively straightforward and self-explanatory. Check if the folder exists; if not, create it with the correct permissions. Return the status and message.

```html+php
...
  private static function createDataDirectory() {
    $folder = COMMENTSDATAPATH;
    $succ   = true;
    $msg    = 'Directory already exists';

    // create the folder if it doesn't exist
    if (!file_exists($folder)) {
      $succ = mkdir($folder, 0755);
      if ($succ) {
        $msg = 'Directory created successfully';
      } else {
        $msg = 'Failed to create directory';
      }
    }

    return array(
      'success' => $succ,
      'message' => $msg);
  }
...
```

##### `createCommentsFile()`

This is also rather self-explanatory and borrows code from before. Using the provided slug, create the file (if it doesn't exist). Return the success status and what happened.

```html+php
...
  // create a file to store comments in
  private static function createCommentsFile($slug) {
    $file = COMMENTSDATAPATH . $slug . '.xml';
    $succ = true;
    $msg  = 'File exists';

    // create the file if it doesn't already exist
    if (!file_exists($file)) {
      $xml = new SimpleXMLExtended('<comments/>');
      $succ = $xml->saveXML($file);
      
      if ($succ) {
        $msg = 'File created successfully';
      } else {
        $msg = 'Error creating file';
      }
    }

    return array(
      'success' => $succ,
      'message' => $msg);
  }
...
```

##### `displayComments()`

This is arguably the most involved function, but again, it will be broken into helper methods. Most of it simply code from before. In this case, we get the comments in an array (from a helper function), then loop through the array, displaying the comments.

```html+php
...
// display comments
public static function displayComments($slug) {
  $comments = Comment::getComments($slug);

  if ($comments) foreach ($comments as $comment) {
    self::displayComment($comment);
  } else {
    // no comments
    ?>
    <div class="nocomments">
    No comments! Want to be the first to submit one?
    </div>
    <?php
  }
}
...
```

##### `getComments()`

This function will get the comments from a given slug name (if such comments exist). The logic is very much like the loop we had in the old code, but instead of using an array to represent an individual comment, each comment will be represented by an object (using the `Comment` class still; we will implement this soon).


```html+php
...
// get comments for a particular page
public static function getComments($slug) {
  $comments = array();  // buffer
  $file     = COMMENTSDATAPATH . $slug . '.xml';

  if (file_exists($file)) {
    $xml = new SimpleXMLExtended($file, 0, true);

    // parse each comment node as a Comment object
    foreach ($xml as $node) {
      $comments[] = new Comment($node);
    }
  }

  return $comments;
}
...
```

##### `displayComment()`

This helper method is almost identical to the code we had before, except because we are using an object with publicly accessible methods instead of an array, we have changed the the code slightly.

```html+php
...
// display a comment
public static function displayComment(Comment $comment) {
  ?>
  <div class="comment">
    <span class="author"><?php $comment->get('author'); ?></span>
    <span class="pubdate"><?php $comment->get('pubdate'); ?></span>
    <span class="content"><?php $comment->get('content'); ?></span>
  </div>
  <?php
}
...
```

#### Dynamic methods

An array will hold the data for an individual comment, but we will use a public getter function to retrieve the information.

```html+php
...
// == DYNAMIC ==
// PROPERTIES
private $data = array();
...
```

##### `__construct()`

The constructor will initialize the `$data` array with the content from the SimpleXML node.

```html+php
...
// initialization
public function __construct(SimpleXMLElement $node) {
  $this->data['author']  = $node->author;
  $this->data['pubdate'] = $node->pubdate;
  $this->data['content'] = $node->content;
}
...
``` 

##### `get()`

The getter will call information from the `$data` array if the array key exists, otherwise it will give a null value. We will also have a `$return` flag so that by default `get()` will echo the value, but with `$return` set to true, it returns it.

```html+php
...
// echos (or returns) comment data
public function get($field, $return = false) {
  $content = isset($this->data[$field]) ? $this->data[$field] : null;

  if ($return) {
    return $content;
  } else {
    echo $content;
  }
}
...
```

This will make the code forward compatible with possible changes in the future (this will prevent you from getting 'Unidentified Index' errors from the `$data` array).

### Code at the end of this section
#### comments.php
```html+php
<?php

// get correct id for plugin
$thisfile = basename(__FILE__, '.php');

// load the language file (with en_US by default if there is no translation for the active language)
i18n_merge($thisfile) || i18n_merge($thisfile, 'en_US');

// register the plugin
register_plugin(
  $thisfile,
  i18n_r('comments/PLUGIN_TITLE'),
  '0.1',
  'Lawrence Okoth-Odida',
  'https://github.com/lokothodida',
  i18n_r('comments/PLUGIN_DESCRIPTION'),
  'pages',            // for ease, we will access the back-end from the 'Pages' page
  'comments_admin'    // function we will define below for the back-end
);

// define some useful constants
define('COMMENTSPLUGINPATH', GSPLUGINPATH . 'comments/');    // path to plugin folder
define('COMMENTSDATAPATH', GSDATAOTHERPATH . 'comments/');   // path to data folder
define('COMMENTSADMINURL', 'load.php?id=comments');          // admin panel url

// add admin panel sidebar link
add_action('pages-sidebar', 'createSideMenu', array($thisfile, i18n_r('comments/MANAGE_COMMENTS')));

// front-end hook (runs at the bottom of the content)
add_action('content-bottom', 'comments_main');

// == FUNCTIONS ==
// main display
function comments_main() {
  // ensure that the class is loaded
  require_once(COMMENTSPLUGINPATH . 'comment.class.php');

  // useful variables
  $slug = get_page_slug(false);
  $file = COMMENTSDATAPATH . $slug . '.xml';

  // first, display the comments box
  Comment::displayCommentsBox();

  // now process the form if it has been submitted
  if (!empty($_POST['submitComment'])) Comment::addComment($slug, $_POST);

  // finally, display the comments
  Comment::displayComments($slug);
}

// admin panel
function comments_admin() {
  // to be implemented
}

?>
```

#### comment.class.php
```html+php
<?php

class Comment {
  // == STATIC ==
  // METHODS
  // add a comment to the page with $slug
  public static function addComment($slug, array $data) {
    // create the directory (if need be)
    list($succ, $msg) = self::createDataDirectory();

    // create the comments file (if need be, and if possible)
    if ($succ) list($succ, $msg, $file) = self::createCommentsFile($slug);

    // open the comments file and add the comment as a node
    if ($succ) {
      $xml = new SimpleXMLExtended($file, 0, true);

      // comment node
      $comment = $xml->addChild('comment');
      $comment->author = $_POST['author'];
      $comment->pubdate = time();
      $comment->content = null;
      $comment->content->addCData($_POST['content']);

      $succ = $xml->saveXML($file);

      if ($succ) {
        $msg = 'Comment added successfully';
      }
    }
    
    return array(
      'success' => $succ,
      'message' => $msg);
  }

  // display comments box
  public static function displayCommentsBox() {
    ?>
    <h3>Comments</h3>
    <form method="post" action="">
      <input name="author"/>
      <textarea name="content"></textarea>
      <input name="submitComment" type="submit"/>
    </form>
    <?php
  }

  // display comments
  public static function displayComments($slug) {
    $comments = Comment::getComments($slug);

    if ($comments) foreach ($comments as $comment) {
      self::displayComment($comment);
    } else {
      // no comments
      ?>
      <div class="nocomments">
      No comments! Want to be the first to submit one?
      </div>
      <?php
    }
  }

  // display a comment
  public static function displayComment(Comment $comment) {
    ?>
    <div class="comment">
      <span class="author"><?php $comment->get('author'); ?></span>
      <span class="pubdate"><?php $comment->get('pubdate'); ?></span>
      <span class="content"><?php $comment->get('content'); ?></span>
    </div>
    <?php
  }

  // create the main directory to house the comments
  private static function createDataDirectory() {
    $folder = COMMENTSDATAPATH;
    $succ   = true;
    $msg    = 'Directory already exists';

    // create the folder if it doesn't exist
    if (!file_exists($folder)) {
      $succ = mkdir($folder, 0755);
      if ($succ) {
        $msg = 'Directory created successfully';
      } else {
        $msg = 'Failed to create directory';
      }
    }

    return array(
      'success' => $succ,
      'message' => $msg);
  }

  // create a file to store comments in
  private static function createCommentsFile($slug) {
    $file = COMMENTSDATAPATH . $slug . '.xml';
    $succ = true;
    $msg  = 'File exists';

    // create the file if it doesn't already exist
    if (!file_exists($file)) {
      $xml = new SimpleXMLExtended('<comments/>');
      $succ = $xml->saveXML($file);
      
      if ($succ) {
        $msg = 'File created successfully';
      } else {
        $msg = 'Error creating file';
      }
    }

    return array(
      'success' => $succ,
      'message' => $msg);
  }

  // get comments for a particular page
  public static function getComments($slug) {
    $comments = array();  // buffer
    $file     = COMMENTSDATAPATH . $slug . '.xml';

    if (file_exists($file)) {
      $xml = new SimpleXMLExtended($file, 0, true);

      // parse each comment node as a Comment object
      foreach ($xml as $node) {
        $comments[] = new Comment($node);
      }
    }

    return $comments;
  }

  // == DYNAMIC ==
  // PROPERTIES
  private $data = array(); // holds comment data

  // METHODS
  // initialization
  public __construct(SimpleXMLExtended $node) {
    $this->data['author'] = $node->author;
    $this->data['pubdate'] = $node->pubdate;
    $this->data['content'] = $node->content;
  }

  // echos (or returns) comment data
  public get($field, $return = false) {
    $content = isset($this->data[$field]) ? $this->data[$field] : null;

    if ($return) {
      return $content;
    } else {
      echo $content;
    }
  }
}
```