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

We will create a lot of private helper methods along the way to implement these procedures.

### (Private) Helper methods

### Dynamic methods

## Using the Comment class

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