* Server side:

** Ruby on Rails: 

We use Ruby on Rails as our backend language and framework because its a simple, clean language with a great testing framework and a thriving developer community in Edmonton. Meaning, that if the client wants to have someone extend our current work it will be easy to find someone to take over.

** Postgresql: 

We chose Postgresql because it is an open source database that has great support across numerous all operating systems and many cloud systems.

* Client Side:

** Bootstrap/Sass: 

We chose Bootstrap for our CSS framework as it is a popular CSS framework that many front end or full stack developers will have experience in. As well, it makes developing good look UI easy.

** Ember.js

We chose Ember for our JavaScript framework as it integrates nicely with a Ruby on Rails server. It is also has it's own testing suite and doesn't require other client side frameworks should we implement a Model-View-Controller or a Model-View-Viewmodel framework. 

* Authentication Framework
** JWTs
We chose to use JSON web tokens over a cookie system to store session data, because it's a simple and platform neutral way to store and transmit session information. This has some drawbacks such as, the JWT aside from the signature is just Base64 encoded. This means anyone can read the session information. It has the benefit, that because it's just a string it is something that can be stored in a header and transferred back and fourth, meaning the platform is not required to have any knowledge of what a cookie is.