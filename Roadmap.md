As we are trying out agile development methods, our goals are not yet set in stone. Basically, here we are brainstorming new ideas and features. This should serve as a list and reminder of ideas that may or may not get implemented.

# Story cards
[Story cards ](https://github.com/blutorange/baryllium/projects) are more specific requirements we intend to implement, viewed from the user's perspective.

See also our [issues page](https://github.com/blutorange/baryllium/issues). Here we keep track technical issues, requirements and todos that result from the story cards.

We give points to each story card indicating how long we estimate these tasks to take. One point is half an hour. There are also the following three priorities: `urgent`, `medium`, `nice-to-have`.

# Change log

* 0.1(planned) User registration, public messages

# Brain-typhooned tentative ideas

* Legal stuff
  * __Resolve possible copyright issues__, uploaded files must not be accessible by the general public
  * Terms and conditions (AGB)
  * Privacy policy
* [Push notifications](https://www.cronj.com/blog/browser-push-notifications-using-javascript/), [Browser push](https://lahiiru.github.io/browser-push/), [push API](https://www.w3.org/TR/push-api/). <s>But perhaps we could just register a [service worker](https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerRegistration/showNotification) that checks for updates every half an hour or so?</s>
* Home page
  * Menu (dining hall) -> see https://openmensa.org/#6/51.128/10.426
  * BA schedule (list of courses)
  * Latest (hottest) posts
  * Topic / tags overview
* User profile
  * My general settings, my logo, my contact info
  * My grades and exam results
  * My Messages, possibly also private messages
  * My Schedule, My TODO list and reminder settings
  * My recordings 
* User groups
  * Each user may belong to none (anonymous), one, or many user groups
  * User groups control permissions (access to boards etc.)
* Forum with threads
  * Grouped by study group -> term -> module (course)
  * Attaching or linking files via tags, see below
* Tags, eg. `applied mathematics` or `network architecture`
  * Threads can be tagged
  * Files can be tagged
  * Now we can show a list of relevant files for each thread
* Facebook message viewer (?)
* Download area, for managing documents, viewing documents, uploading.
  * Possibly with support for dropbox
  * Tags for each file, more meta data such as name, topic, course etc.
* Possibly [Dropbox](https://www.dropbox.com/developers-v1/core/start/php) and [Google Calendar](https://developers.google.com/google-apps/calendar/quickstart/php) integration
* Search
* Newsletter
* Entity encryption
* Tutorial for new registered users (explanation of the functions)