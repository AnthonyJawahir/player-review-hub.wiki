## QUERIES:

Query 1.

$reviews_query = new WP_Query
		(
		    array
		    (
			'posts_per_page' => 3,
			'post_type' => 'review',
			'order' => 'DESC'
		     )
		);

This code creates a custom WordPress query using the WP_Query class. 
It's used to fetch posts from the WordPress database according to specific criteria.
$reviews_query = new WP_Query(...)
This creates a new instance of the WP_Query class and stores it in the $reviews_query variable. 
You can later loop through the results using a while loop with have_posts() and the_post().

'posts_per_page' => 3
This limits the number of posts returned to 3.

'post_type' => 'review'
This tells WordPress to only fetch posts of the custom post type "review".
(This assumes a custom post type called review has already been registered elsewhere in your theme or plugin.)

'order' => 'DESC'
This sets the order of the posts to descending, meaning the newest posts (usually based on publish date) will appear first.

Query 2.

$games_query = new WP_Query
		(
		    array
		    (
			'posts_per_page' => 3,
			'post_type' => 'game'
		    )
		);

This code creates a custom query using the WP_Query class to fetch specific posts from the database.
$games_query = new WP_Query(...)
Creates a new instance of WP_Query and stores the result in the variable $games_query.

'posts_per_page' => 3
Limits the query to return only 3 posts.

'post_type' => 'game'
Tells WordPress to fetch posts from a custom post type named game (rather than regular blog posts, which are of post type post).


## USER ROLES & PERMISSIONS:
* Administrator - All permissions Username: orlando Password: gamerev
* Game Developer - Publish, Edit and Delete games, questions, answers and guides Username: gamedev Password: gdevpass
* Regular User - Publish, Edit and Delete reviews, questions, answers and guides Username: regularuser Password: reguserpass

## SEARCH FEATURE (Magnifying Glass)
- When the user clicks on the magnifying glass, they can search for all posts (of different types) that have the searched term. 

## BREADCRUMBS
- Breadcrumbs appear on subpages and make it easier for the user to navigate the website.

## WYSIWYG Text Editor (using TinyMCE)
- This text editor is available in the form to create a guide and not only allows the user to include media other than text but also provides them with a multitude of tools to make guide creation easier. For example, spellchecker, wordcount, image editing tools, file import/export tools etc.

## REVIEW/QUESTION/GUIDE/ANSWER CREATION FORM
- These forms allow the user to easily and carefully create new posts of the custom post types through the front end.

## RETURN TO PAGE TOP BUTTON
- The small button of a white arrow with a black circle background appears at the bottom right of the screen and returns the user to the top of the page when clicked. 

## HEADER NAVIGATION MENU
- This menu resides at the top of the page providing the user with easy access to links for the core webpages, search feature and signup/login/logout buttons.