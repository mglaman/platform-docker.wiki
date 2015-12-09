There is a [Blackfire.io service](https://blackfire.io/docs/integrations/docker) that can be added to support profiling applications. Simply add the following to ````.platform-project````

````
services:
  - blackfire
blackfire_server_id: "xxxx-xx-xxxx-xx-xxx"
blackfire_server_token: "xxxxxxxxxx"
````

Run the ````docker:rebuild```` command to recreate your ````docker-compose.yml```` and containers.