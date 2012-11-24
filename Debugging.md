# Debugging

## Inspecting HTTP requests

The easiest way to debug problems with the library is to figure out what HTTP
requests your client is making to Twilio. To do so, create your own HTTP client
and pass it in to the `$client` instance.

```php
<?php

require('/path/to/twilio-php/Services/Twilio.php');

// Create a TinyHttp instance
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

// Create a client, passing in the http client you constructed above.
$client = new Services_Twilio('AC123', '456bef', '2010-04-01', $_http);

// Make requests, and search your error log for debugging information.
```
This will send debug information about the HTTP request to the [PHP error
log][error_log]. Here are some instructions on [where to find your error
logs][error-log-location].

[error_log]: http://php.net/manual/en/function.error-log.php
[error-log-location]: http://stackoverflow.com/q/5127838/329700

## Inspecting objects

You can convert any resource to its JSON representation by calling `echo` on
it. Note that if a resource has been created, but hasn't yet been fetched over
the wire, it will not have any properties.

```php
<?php

require('/path/to/twilio-php/Services/Twilio.php');

$client = new Services_Twilio('AC123', '456bef');
foreach ($client->account->sms_messages as $message) {
    echo $message;
    break;
}
```

will print out JSON that looks like this:

```
{"subresources":"Array","sid":"SM3efd9ff19b11be1ccbd8af599f60aaaa","date_created":"Sat, 24 Nov 2012 00:00:04 +0000","date_updated":"Sat, 24 Nov 2012 00:00:04 +0000","date_sent":"Sat, 24 Nov 2012 00:00:04 +0000","account_sid":"AC58f1e8f2b1c6b88ca90a012a4aaaaaaa","to":"+14105551234","from":"+14105556789","body":"hello","status":"sent","direction":"outbound-api","price":"-0.01000","api_version":"2010-04-01","uri":"\/2010-04-01\/Accounts\/AC58f1e8f2b1c6b88ca90a012a4aaaaaaa\/SMS\/Messages\/SM3efd9ff19b11be1ccbd8af599aaaaaaa"}
```

You can also cast any resource to a string:

```php
$jsonRepresentation = (string)$message;
```
