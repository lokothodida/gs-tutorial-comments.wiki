This part of the tutorial now concerns building a simple admin interface for managing the comments. It will allow an administrator to edit and delete comments.

The administration panel in this situation is handled exclusively by the function passed to the `register_plugin` function at the beginning.

```html+php
```

In essence, all we are doing is providing a switch statement or if-else statements that determine which page to view (based on the URL parameters) and which action to perform (which may be based on the URL parameters and/or form submission actions).

```html+php
```

We will create a `backend.class.php` file that will contain a class named `CommentsBackEnd`. This class will house the extra functions what we will use to implement the admin panel. For now, we will assume that the class has been created, and implement its public methods afterwards.

Below is the basic skeleton. There are methods whose purpose is to display the correct page.

```html+php
// admin panel
function comments_admin() {
  // ensure that the classes are loaded
  require_once(COMMENTSPLUGINPATH . 'comment.class.php');
  require_once(COMMENTSPLUGINPATH . 'backend.class.php');

  // "edit comments" page
  if (isset($_GET['edit'])) {
    // ...
    CommentsBackEnd::displayEditCommentsPage($_GET['edit']);
  // "delete comments" page
  } elseif (isset($_GET['delete'])) {
    // ...
    CommentsBackEnd::displayDeleteCommentsPage($_GET['slug'], $_GET['delete']);
  // main page
  } else {
    CommentsBackEnd::displayMainPage();
  }
}
```

Now, within the "edit comments" page, it will be possible for an admin to perform an action that edits a comment. Assuming that this data comes from a post form, it needs to be evaluated before showing the page information. It would also be helpful to display some sort of helpful error/success message. As you will see below, this will involve adding some methods to the `Comment` class as well.

```html+php
// admin panel
function comments_admin() {
  // ensure that the classes are loaded
  require_once(COMMENTSPLUGINPATH . 'comment.class.php');
  require_once(COMMENTSPLUGINPATH . 'backend.class.php');

  // "edit comments" page
  if (isset($_GET['edit'])) {
    // process the form if it was submitted
    if (!empty($_POST['editComment'])) {
      // edit the comment and display the error message
      list($succ, $msg) = Comment::editComment($_GET['edit'], $_POST['id'], $_POST);
      CommentsBackEnd::displayAdminMessage($succ, $msg);
    }

    // display the page
    CommentsBackEnd::displayEditCommentsPage($_GET['edit']);
  // "delete comments" page
  } elseif (isset($_GET['delete'])) {
    // ...
    CommentsBackEnd::displayDeleteCommentsPage($_GET['slug'], $_GET['delete']);
  // main page
  } else {
    CommentsBackEnd::displayMainPage();
  }
}
```

Similar reasoning goes for deleting a comment:

```html+php
// admin panel
function comments_admin() {
  // ensure that the classes are loaded
  require_once(COMMENTSPLUGINPATH . 'comment.class.php');
  require_once(COMMENTSPLUGINPATH . 'backend.class.php');

  // "edit comments" page
  if (isset($_GET['edit'])) {
    // process the form if it was submitted
    if (!empty($_POST['editComment'])) {
      // edit the comment and display the error message
      list($succ, $msg) = Comment::editComment($_GET['edit'], $_POST['id'], $_POST);
      CommentsBackEnd::displayAdminMessage($succ, $msg);
    }

    // display the page
    CommentsBackEnd::displayEditCommentsPage($_GET['edit']);
  // "delete comments" page
  } elseif (isset($_GET['delete'])) {
    // process the form if it was submitted
    if (!empty($_POST['deleteComment'])) {
      // edit the comment and display the error message
      list($succ, $msg) = Comment::deleteComment($_GET['slug'], $_POST['id']);
      CommentsBackEnd::displayAdminMessage($succ, $msg);
    }

    // delete comments
    CommentsBackEnd::displayDeleteCommentsPage($_GET['slug'], $_GET['delete']);
  // main page
  } else {
    CommentsBackEnd::displayMainPage();
  }
}
```

The signatures of the methods will become clearer once we implement said methods.

#### `backend.class.php`

```html+php
<?php

class CommentsBackEnd {
  // == STATIC ==
  // METHODS
  // show the landing page for the comments plugin
  public static function displayMainPage() {
    // ...
  }

  // show page for editing a comment (given the page slug)
  public static function displayEditCommentsPage($slug) {
    // ...
  }
  
  // show the page for deleting a comment (given the page slug and position of the comment in the xml file)
  public static function displayDeleteCommentsPage($slug, $commentId) {
    // ...
  }
  
  // show an error message in the admin panel
  public static function displayAdminMessage($status, $message) {
    // ...
  }
}
```

#### `comment.class.php



### Code at the end of this section
#### `comments.php`
```html+php
```

#### `backend.class.php`
```html+php
```