## Schema
Integration between the WebView is native iOS twilio client is achieved using schemas that trigger events handled by the native iOS application. Events are generated using the following schema URL:

`speakapp://wikipedia.org?event=<event-name>&param1=value1&param2=value2`

Note that the domain above "wikipedia.org" is irrelevant since no actual Web navigation is occurring. We can change it to anything we want with no negative effect. The `event-name` and query parameter above are taken from the lists below

## Event Names

| Name | Description |
|-------|----|
|learnerAcceptsCallback|Invoked when learner accepts a callback from the coach|
|onLearnerAcceptsCallback|Invoked when coach receives confirmation that the learner has accepted the callback|
|callTimedOut|Invoked when learner's timer has expired|
|hungUp|Invoked when anyone hangs up|
|onLearnerHungUp|Invoked when learner hangs up|
|onCoachHungUp|Invoked when coach hangs up|

## Query Parameters

| Name | Description |
|---|---|
|started|Date and time when call started|
|ended|Date and time when call ended|
|duration|Call duration in seconds|
|coach|Coach ID|
|coachUsername|Coach username|
|learner|Learner ID|
|learnerUsername|Learner username|
|message|State dependent message|
|hungup|Who hungup|