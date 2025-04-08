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


## USER ROLES:
* Administrator
* Game Developer
* Regular User

## SEARCH