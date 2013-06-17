The following are example requests to make, assuming you have set up your settings array appropriately and have followed the instructions on [this page](http://stackoverflow.com/questions/12916539/simplest-php-example-retrieving-user-timeline-with-twitter-api-version-1-1/15314662#15314662) correctly.

Basic Examples
=

Getting a user's tweets - [Documentation Link](https://dev.twitter.com/docs/api/1.1/get/search/tweets)
--

    $url = 'https://api.twitter.com/1.1/statuses/user_timeline.json';
    $getfield = '?screen_name=j7mbo';
    $requestMethod = 'GET';

    $twitter = new TwitterAPIExchange($settings);
    $response = $twitter->setGetfield($getfield)
                        ->buildOauth($url, $requestMethod)
                        ->performRequest();
    var_dump(json_decode($response));

Searching global tweets for a hashtag - [Documentation Link](https://dev.twitter.com/docs/api/1.1/get/search/tweets)
-

    $url = 'https://api.twitter.com/1.1/search/tweets.json';
    $getfield = '?q=#nerd';
    $requestMethod = 'GET';

    $twitter = new TwitterAPIExchange($settings);
    $response = $twitter->setGetfield($getfield)
                        ->buildOauth($url, $requestMethod)
                       ->performRequest();
    var_dump(json_decode($response));

Searching using a geocode - [Documentation Link](https://dev.twitter.com/docs/api/1.1/get/search/tweets)
-

    $url = 'https://api.twitter.com/1.1/search/tweets.json';
    $requestMethod = 'GET';

    $getfield = '?q=test&geocode=37.781157,-122.398720,1mi&count=100";';

    $twitter = new TwitterAPIExchange($settings);
    $response =  $twitter->setGetfield($getfield)
                         ->buildOauth($url, $requestMethod)
                         ->performRequest();
    var_dump(json_decode($response));

Advanced Examples
=

Searching for multiple hashtags from multiple users - [Query Documentation Link](https://dev.twitter.com/docs/using-search)
-

    $url = 'https://api.twitter.com/1.1/search/tweets.json';
    $requestMethod = 'GET';

    $getfield = '?q=#hashtag1+OR+#hashtag2+from:username1+OR+from:username2';

    $twitter = new TwitterAPIExchange($settings);
    $response =  $twitter->setGetfield($getfield)
                     ->buildOauth($url, $requestMethod)
                     ->performRequest();
    var_dump(json_decode($response));