#### All Commits
You can see a list of all commits [here](https://github.com/J7mbo/twitter-api-php/commits/master)

#### Individual Changes
09/07/2013 - [Commit](https://github.com/J7mbo/twitter-api-php/commit/a31eca4ae5740061f9140d3c25ca360e108204b4)
Removed `CURLOPT_SSL_VERIFYPEER => false` from cURL options to prevent MitM attacks.

19/06/2013 - [Commit](https://github.com/J7mbo/twitter-api-php/commit/b8cf4c19f720cc87491252b3d029b70b134261a9)
Prepend null value instead of space for @mentions due to cURL limitation (fixed in PHP 5.5, see [CURL_POSTFIELDS](http://www.php.net/manual/en/function.curl-setopt.php)).

17/06/2013 - [Commit](https://github.com/J7mbo/twitter-api-php/commit/ece2d60a49850c34d45075788aa8bc4740ef2b30)
Fixed issue with posting tweets starting with @ symbol.

14/06/2013 - [Commit](https://github.com/J7mbo/twitter-api-php/commit/5c2b97e402d04114ca3be6a793eebcd8521d76a5)
Fixed issue to automatically encode commas (geo queries), hashes (hashtags), pluses (+OR+ queries) and colons (:from queries). You no longer have to encode these characters yourself when coding `$getfield = '?q=#hashtag'`.

04/05/2015 - Fixed media/upload, a few other minor changes, added travis CI tests (Thanks glenscott for this).