# Code Example: Creating a Simple Serverless PHP Function

Let's create a basic serverless PHP function that responds to an HTTP request using the Serverless Framework.

1. Create a new directory for your project and navigate to it in your terminal.

2. Initialize a new Serverless service:

```
serverless create --template aws-php
```

3. In the `handler.php` file, write your PHP code to handle the HTTP request. For instance:

```
```php
<?php
function hello($event, $context) {
return [
'statusCode' => 200,
```
```