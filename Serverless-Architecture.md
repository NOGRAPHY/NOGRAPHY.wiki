# Serverless Architecture

## What is serverless?

Serverless means, that there is no server running 24/7 to serve the endpoints we need. Instead, a server is started when it is needed, and stopped, when it is not anymore. This paradigm shift has huge impact on how to develop an application, but also big advantages, so we decided to do it.

## Why serverless?

The decision to deploy our app in a serverless environment has several reasons, that are not strictly bound to the functional problem we solve:
- It is very cheap because it is paid per request (and we do not expect to have too many).
- In case this is a huge hit, it scales indefinitely without any further effort.
- It is very low maintenance: Security updates, bugfixes and performance improvements - all that is covered by pros.

On the other hand, there are some disadvantages:
- It is more complicated, slow, and in some terms impossible to test locally
- "cold start" delays that occur, when a server needs to be started before serving a response. If the timing is unlucky, the user has to wait with his requests until that finished.
- It is in some cases complicated to get dependencies running.

## How is application is structured?
![](https://docs.google.com/drawings/d/e/2PACX-1vScaeoOIGkDsv4bXKvi7LzxGycEyJy1mBypjTUo3qot7fjwTBjRjKdQxLEqfodRHnWxi1vxaTN8T9-F/pub?w=757&h=556)

We built our frontend using [Svelte](https://svelte.dev).

(2) Using the "hide" feature sets off a request to an API Gateway, which forwards the parameters "secret" and "placeholder" to an AWS Lambda. That Lambda creates an image which contains the placeholder text and hides the secret within the fonts.

(3) The "expose" feature uploads an image to the corresponding Lambda, which will use a neural network in order to identify the secret that is embedded within the placeholder text.