The latest release of the Vertical Scroll Recent Comments (fork) allows theme authors to change the format of comment to be rendered on the website, using the filter `vsrc_format_comment`.

This filter will be called once for each comment to be displayed, and provided the following arguments:

- `$buffer` : The original HTML rendering by the plugin. This can be modified, returned as is, or ignored and a new format can be created.
- `$comment` : The Wordpress [WP_Commnent](https://developer.wordpress.org/reference/classes/wp_comment/) class instance representing the comment to be rendered.
- `$avatar` : The result of the Wordpress [`get_avatar()`](https://developer.wordpress.org/reference/functions/get_avatar/) call, for the comment author.
- `$disptype` : The configured display option - either the string `"NAME"` or `"IMAGE"`.
- `$height` : The configured comment display height, in pixels.
- `$title_length` : The configured max comment length, in characters.

The following example shows how to register a new filter that re-renders the comment and inserts the post title for the post that was commented upon. 

```
add_filter('vsrc_format_comment', function ($buffer, $comment, $avatar, $disptype, $height, $title_length) {
	ob_start();
	?>
	<p>
		<span class="vsrc-regimag"><?php echo $avatar?></span>
		<div style="font-weight:bold; font-size:80%;"><?php echo $comment->comment_author?>:</div>
		<?php echo $comment->comment_content?>
		<div style="font-weight:bold; font-size:80%; font-style:italic;">
		<?php echo vsrc_clean_title(get_the_title($comment->comment_post_ID), $title_length + 5); ?>
		</div>
	</p>
	<?php
	return ob_get_clean();
}, 10, 6);
```

Notice the use of the `vsrc_clean_title()`, which is exposed by the Vertical Scroll Recent Comments plugin to help theme authors - `vsrc_clean_title()` will take any text, and a max character count, and will trim the text to the maximum size, retaining only full words and adding an ellipsis ("…") at the end of the text - if trimming was done.