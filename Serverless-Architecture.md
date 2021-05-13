Serverless Architecture
![](https://docs.google.com/drawings/d/e/2PACX-1vScaeoOIGkDsv4bXKvi7LzxGycEyJy1mBypjTUo3qot7fjwTBjRjKdQxLEqfodRHnWxi1vxaTN8T9-F/pub?w=757&h=556)

(1) The client gets the web application via the URL.

(2) Using the "hide" feature sets off a request to an API Gateway, which forwards the parameters "secret" and "placeholder" to an AWS Lambda. That Lambda creates an image which contains the placeholder text and hides the secret within the fonts.

(3) The "expose" feature uploads an image to the corresponding Lambda, which will use a neural network in order to identify the secret that is embedded within the placeholder text.