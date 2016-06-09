### Using https://spring.io/guides/gs/serving-web-content/ Error on hitting localhost:8080/greeting

_Whitelabel Error Page_

_This application has no explicit mapping for /error, so you are seeing this as a fallback._

_Thu Jun 09 09:43:29 IST 2016_
_There was an unexpected error (type=Internal Server Error, status=500)._
_Circular view path [greeting]: would dispatch back to the current handler URL [/greeting] again. Check your ViewResolver setup! (Hint: This may be the result of an unspecified view, due to default view name generation.)_

### Fix: following dependency was missing in pom.xml

`<dependency>  `
     `<groupId>org.springframework.boot</groupId>  `
     `<artifactId>spring-boot-starter-thymeleaf</artifactId>  `
`</dependency> `



***