Using https://spring.io/guides/gs/serving-web-content/
Error on hitting localhost:8080/greeting
> Whitelabel Error Page

This application has no explicit mapping for /error, so you are seeing this as a fallback.

Thu Jun 09 09:43:29 IST 2016
There was an unexpected error (type=Internal Server Error, status=500).
Circular view path [greeting]: would dispatch back to the current handler URL [/greeting] again. Check your ViewResolver setup! (Hint: This may be the result of an unspecified view, due to default view name generation.)
> 