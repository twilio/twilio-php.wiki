# Running the library in debug mode

The easiest way to debug problems with the library is to figure out what HTTP
requests your client is making to Twilio. To do so, create your own HTTP client
and pass it in to the `$client` instance.

```php
<?php


$_http = new Services_Twilio_TinyHttp(
    "https://api.twilio.com",
    array(
        "curlopts" => array(
            CURLOPT_USERAGENT => 'twilio-php/3.8',
            CURLOPT_HTTPHEADER => array('Accept-Charset: utf-8'),
        ),
        "debug" => true,
    )
);

```
This will send debug information about the HTTP request to the [PHP error
log][error_log] (Here are some instructions on [where to find your error
logs][error-log-location].

[error_log]: http://php.net/manual/en/function.error-log.php
[error-log-location]: http://stackoverflow.com/q/5127838/329700
