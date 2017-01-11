Many users might see their providers disabling the support for PHP versions < 5.5 these days (Jan 2017).

If you might faced by this be relaxed. As far I can tell also most older releases of phpwcms are working very well up to PHP 5.6. My oldest release [phpwcms 1.1-RC1](http://www.phpwcms.org/index.php) is still up with only a few changes (as far I can remember).

In general there are a maximum of 2 little changes necessary. So keep an eye on your error reporting. If your website might render nothing than just a white page do not search…

### Check the following 2 articles:

* [[Cannot redeclare boolval() with PHP5.5]]
* [[WYSIWYG images empty]]

### Some more hints

* Check if there is a special PHP handler setting in your .htaccess in case your website is still not running
* always switch to PHP version 5.6, if still not working try PHP version 5.5
* run PHP as CGI/FastCGI/FPM not as Apache module

### phpwcms and PHP 7

There is a [dev branch of phpwcms](https://github.com/slackero/phpwcms/tree/v1.9-dev) on GitHub that is compatible to PHP version 7.x. It's not yet recommend for production but it works. So give it a try.