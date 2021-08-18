## What is serverless?

Serverless means, that there is no server running 24/7 to serve the endpoints we need. Instead, a server is started when it is needed, and stopped, when it is not needed anymore. This paradigm shift has huge impact on how to develop an application, but also big advantages, so we decided to build a serverless architecture.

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

<p align="center">
<img src="https://raw.githubusercontent.com/NOGRAPHY/NOGRAPHY/master/doc/wiki/Serverless%20Architecture/serverless_architecture.png">
<br>
Figure 1. The AWS Cloud Services Amplify, API Gateway and Lambda are used to build a serverless backend.
</p>

We built our frontend using [Svelte](https://svelte.dev). When compiling svelte it produces a Single-Page-Application with pure HTML, CSS and JavaScript - which we deploy on AWS Amplify. To be more precise, Amplify observes this repository and builds the application and deploys it itself, whenever changes are pushed to the master branch. That frontend application can be accessed at [https://nography.cc](https://nography.cc).

The frontend communicates with an API Gateway, which serves as connector between the HTTP protocol from outside of the AWS world and the  protocols inside it. The requests are transformed to events which can be handled by the Lambda: Those contain our actual functional code. The ["Hide Lambda"](https://github.com/NOGRAPHY/NOGRAPHY/tree/master/hide) takes a secret and a dummy text and produces an image with perturbed dummy glyphs containing the secret. The ["Expose Lambda"](https://github.com/NOGRAPHY/NOGRAPHY/tree/master/expose) takes that image and exposes the secret within the dummy.

The Expose Lambda is an Image Lambda (more on that in the next chapter), and is different from the Hide Lambda in the way, that we did not simply upload the function code. Instead, we also provided a docker container, containing all that is needed, i.e. os, libraries, dependencies like tesseract, python runtime etc, to use the predict function of the CNN. This flexibility is paid for with a slower deployment and longer feedback cycle.