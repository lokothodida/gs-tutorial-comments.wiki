The first part of this tutorial handles the basic procedures that are needed to get the core functionality up and running. By the end, we will have a working comments box that will allow a front-end user to submit (but not edit) comments to a page on the site, and to view all of the comments submitted to that page. 

The code will be improved in Part 2 to be slightly more modular and more extendable before designing the administration panel and adding new features. This section's code is kept almost entirely procedural for the purpose of understanding the basic concepts used to set up the comments box.

### Code at the end of this section
#### comments.php
```HTML+PHP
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
  // useful variables
  $slug   = get_page_slug(false);
  $folder = COMMENTSDATAPATH;
  $file   = COMMENTSDATAPATH . $slug . '.xml';

  // first, display the comments box
  ?>
  <h3>Comments</h3>
  <form method="post" action="">
    <input name="author"/>
    <textarea name="content"></textarea>
    <input name="submitComment" type="submit"/>
  </form>
  <?php

  // now process the form if it has been submitted
  if (!empty($_POST['submitComment'])) {
    // check if the correct folder exists
    // if not, create it with the right permissions
    if (!file_exists($folder)) {
      mkdir($folder, 0755);
    }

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

  // next we gather and display the comments
  $comments = array();

  // gather the comments from the file
  if (file_exists($file)) {
    // parse the xml file and add the data to the comments array buffer
    $xml = new SimpleXMLExtended($file, 0, true);
    
    foreach ($xml as $comment) {
      $comments[] = array(
        'author' => $comment->author,
        'pubdate' => $comment->pubdate,
        'content' => $comment->content);
    }
  }

  // finally, display the comments
  if ($comments) foreach ($comments as $comment) {
    // output each comment
    ?>
    <div class="comment">
      <span class="author"><?php echo $comment['author']; ?></span>
      <span class="pubdate"><?php echo $comment['pubdate']; ?></span>
      <span class="content"><?php echo $comment['content']; ?></span>
    </div>
    <?php
  } else {
    // no comments
    ?>
    <div class="nocomments">
    No comments! Want to be the first to submit one?
    </div>
    <?php
  }
}

// admin panel
function comments_admin() {
  // to be implemented...
}

?>
```