## SITE MAP:
![image](https://github.com/user-attachments/assets/6ca5a175-7cca-4fe1-9979-ad8b12c0cb10)


## CUSTOM POST TYPES & CONTENT TYPES:
* Game - Fields include title, description/content, excerpt, featured_image, release_date, genre, game_developer(relationship). The Digital Content Type Category is Blog Post.
* Review - Fields include title, description/content, related_game(relationship), rating. The Digital Content Type Category is Review.
* Guide - Fields include title, description/content, additional_files, guide_category, guide_video, related_game(relationship). The Digital Content Type Category is How-to-Guide.
* Question - Fields include title, description/content, related_game(relationship). The Digital Content Type Category is QnA.
* Answer - Fields include title, description/content, related_question(relationship). The Digital Content Type Category is QnA.

## PAGE TEMPLATES:
Footer:
* footer-widgets.php
* site-info.php

Header:
* site-branding.php

Home:
* blog.php
* home-content.php
* front-page.php

Navigation:
* nav.php

Post:
(content files used for controlling the way the main content of the post is displayed)
* content.php
* content-audio.php
* content-gallery.php
* content-grid.php
* content-guide.php
* content-image.php
* content-none.php
* content-question.php
* content-review.php
* content-video.php
(related files used to display the posts that are related to other posts through custom relationships)
* related-answer.php
* related-game.php
* related-guide.php
* related-post.php
* related-question.php
* related-review.php
(single files used to display the content of an individual post when the post is clicked on)
* single-answer.php
* single-game.php
* single-guide.php
* single-post.php
* single-question.php
* single-review.php
(archive files used to control how all posts of a single type are displayed on one page)
* archive.php
* archive-game.php
* archive-guide.php
* archive-question.php
* archive-review.php 