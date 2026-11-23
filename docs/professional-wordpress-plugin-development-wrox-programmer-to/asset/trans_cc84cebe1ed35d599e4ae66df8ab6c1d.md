

```php
/* A function that returns a link to the site's terms of service page. */
function boj_terms_of_service_link() {
    return '<a href="http://example.com/tos" title="'
        . esc_attr__( 'Visit the Terms of Service page', 'boj-plugin' ) . '" >'
        . __( 'Terms of Service', 'boj-plugin' ) . '</a>';
}

/* Display the output of the boj_terms_of_service_link() function. */
echo boj_terms_of_service_link();
?>
```

## esc_attr_e() 函数

esc_attr_e() 的工作方式与 esc_attr__() 函数相同，只不过它会将翻译内容直接显示在屏幕上。例如，你可能会在 WordPress 后台显示一个指向仪表盘页面的链接，因此需要确保链接的 title 属性能够正确工作。你也可以使用前面提到的 _e() 函数。

```php
<a href="<?php echo admin_url( 'dashboard.php' ); ?>">
    title="<?php esc_attr_e( 'Visit the WordPress dashboard', 'boj-plugin' ); ?>">
    <?php _e( 'Dashboard', 'boj-plugin' ); ?></a>
```

## esc_html__() 函数

esc_html__() 是 WordPress 函数 esc_html()（参见第 6 章）的翻译等效函数。在 HTML 不适合使用的场景中，你需要使用此函数。该函数返回其输出以供在 PHP 中使用。

假设一个表单提交了 <textarea> 中的内容，其中提供了一条默认文本消息。你需要转义用户提交的输入，或者转义翻译人员提供的默认消息。

```php
<?php
function boj_get_text_message() {
    /* If the user input any text, escape it. */
    if ( !empty( $_POST['boj-text'] ) )
        $message = esc_html( $_POST['boj-text'] );

    /* If no text was input, use a default, translated message. */
    else
        $message = esc_html__( 'No message input by the user.', 'boj-plugin' );

    return $message;
}
?>
```

## esc_html_e() 函数

esc_html_e() 的行为与 esc_html__() 函数相同，只不过它会将翻译后的文本直接显示在屏幕上，而不是返回它。例如，你可能正在向 <textarea> 中添加带有一些默认文本的表单，但希望确保不会显示任何 HTML。

```php
<textarea name="boj-text" id="boj-text">
<?php esc_html_e( 'Please input a description.', 'boj-plugin' ); ?>
</textarea>
```

## _x() 函数

有时，你需要为翻译提供上下文。_x() 函数使插件开发者能够在插件中多次使用同一文本字符串。此函数的目的是为特定文本字符串的使用提供上下文。

假设你正在创建一个 SEO 插件，在多个位置使用文本“SEO”。在此示例中，你在后台的文章编辑器屏幕上为 SEO 设置添加了一个元框（参见第 4 章，“在 WordPress 中集成”）。你可以为该特定“SEO”实例提供上下文。

```php
<?php
add_action( 'admin_menu', 'boj_add_seo_meta_box' );

function boj_add_seo_meta_box() {
    add_meta_box(
        'boj-seo-meta-box',
        __( 'SEO', 'meta_box', 'boj-plugin' ),
        'boj_seo_meta_box_callback',
        'post',
        'advanced'
    );
}

function boj_seo_meta_box_callback() {
    _e( 'An example meta box.', 'boj-plugin' );
}

?>
```

## _ex() 函数

_ex() 是在需要为文本字符串标注特定上下文时使用的函数。它的工作方式与 _x() 函数相同，只不过它会直接输出结果，而不是返回它。

你可能在插件的多个位置使用相同的文本，但每个实例的含义不同。术语“Post”在博客系统中既用作名词也用作动词。在进行国际化时，你需要通过使用上下文来标记两者的区别。

使用第二个参数 $context，为翻译人员提供关于术语在此实例中如何使用的上下文。

以下示例展示了“Post”术语的两种用法，以及它如何既可作名词也可作动词。

```php
<?php
/* Displaying "Post" as a noun. */
_ex( 'Post', 'noun', 'boj-plugin' );

/* Displaying "Post" as a verb. */
_ex( 'Post', 'verb', 'boj-plugin' );
?>
```

编写高质量的文本很重要。在使用上下文翻译函数之前，问问自己文本本身是否可以以更直观的方式编写。与其使用“Post”这样的通用术语，不如让插件用户和翻译人员更容易理解。Post 作为名词可以更好地写为 Select a post，Post 作为动词可以更好地写为 Submit post。因此，在这两种情况下你都不需要使用 _ex() 函数。你可以改用 _e() 函数。

```php
<?php
_e( 'Select a post', 'boj-plugin' );
_e( 'Submit post', 'boj-plugin' );
?>
```

## esc_attr_x() 函数

esc_attr_x() 是两个早期翻译函数的结合体：esc_attr__() 和 _x()。它使你能够翻译文本、为翻译提供上下文，并为 HTML 属性进行转义。此函数返回翻译后的文本以供在 PHP 中使用，但没有用于将文本打印到屏幕上的类似函数。

在以下示例中，该函数显示指向 WordPress 后台的链接。在链接的 title 属性中使用 esc_attr_x() 函数，以便正确转义任何不需要的字符，并为文本字符串“Admin”提供上下文。

```php
<?php
function boj_plugin_display_post_link( $post_id ) {
    /* The text for the link. */
    $boj_link_text = _x(
        'Admin',
        'admin link',
        'boj-plugin'
    );
    /** The text for the "title" attribute of the link. */
    $boj_link_title = esc_attr_x(
	'Admin',
	'admin link',
	'boj-plugin'
    );
    /* Display the link on the screen. */
    echo "<a href=" . admin_url( 'dashboard.php' ) . ""
        title="" . $boj_link_title . "">" . $boj_link_text . "</a>";
}
?>
```

## esc_html__() 函数

esc_html__() 将 esc_html__() 和 __() 函数合并为一个函数，允许进行文本翻译、转义不需要的 HTML，并为翻译人员提供上下文。

假设你创建了一个允许用户填写关于他们最喜欢事物的表单并提交给网站所有者审核的插件。进一步假设你有一个名为 boj-favorite-food 的可选输入字段，当用户不透露他们最喜欢的食物时，需要为其提供翻译后的默认值。在此示例中，你使用术语“None”，这是一个常见词汇，可能在各种情况下使用。你应该提供诸如“favorite food”或“favorite item”这样的上下文，以将此“None”实例与其他实例区分开来。

```php
<?php
function boj_get_favorite_food() {
	/* If the user input a favorite food. */
	if ( ! empty( $_POST['favorite-food'] ) )
		$boj_favorite_food = esc_html__( $_POST['favorite-food'] );
	/* If no favorite food was chosen, set a default. */
	else {
		$boj_favorite_food = esc_html__(
			'None',
			'favorite item',
			'boj-plugin'
		);
	}
	return $boj_favorite_food;
}
?>
```

## _n() 函数

作为开发者，你可能并不总是知道 PHP 代码中会返回多少个项目。你可以使用 _n() 函数来区分文本的单数和复数形式。

此函数不仅会判断应使用哪种形式，还能让你使每种形式都可翻译。单数和复数形式都需要进行国际化，因为各种语言中单数和复数形式的单词出现顺序不同。

此函数的参数与其他一些翻译函数不同。`$single` 表示文本的单数形式，`$plural` 表示文本的复数形式。`$number` 是一个你在编写代码时无法知晓的参数。它是一个可以有各种值的未知整数。

并非所有语言都只使用两种形式（单数和复数）。不过，你只需处理这两种形式。如果一种语言需要超过两种形式，翻译人员将在翻译文件中提供，WordPress 的本地化过程将使用正确的形式。

现在创建一个函数，统计网站上已发布文章的数量，并使用 `printf()` 函数（参见“使用占位符”部分）在句子中打印该值。

```php
<?php
function boj_count_published_posts() {
    /* Count the number of posts. */
    $boj_count_posts = wp_count_posts();

    /* Get the count for the number of posts with a post_status of 'publish'. */
    $count = $boj_count_posts->publish;

    /* Display a sentence, letting the user know how many posts are published. */
    printf( _n(
        'You have published %s post.', 'You have published %s posts.',
        $count,
        'boj-plugin'
    ),
    $count );
}
?>
```

这两个句子在英语中看起来相似，许多开发者可能认为直接使用 “You have published %s post(s).” 更简单。虽然这种方法在某些语言中可行，但在大多数语言中可能行不通。

要了解这种方法为什么行不通，请看法语单词 *journal*。在这种情况下使用 “journal(s)” 不适用，因为 *journal* 的复数形式是 *journaux*。

## _nx() 函数

_nx() 函数是 _n() 和 _x() 翻译函数的组合。它允许区分文本的单数和复数形式，并为文本提供上下文。

在此示例中，你创建一个函数，获取网站的所有文章标签，并列出分配给每个特定标签的文章数量。_nx() 函数为你提供了一种方法，根据每个标签的文章数量显示文本，并为文本的翻译提供上下文。

