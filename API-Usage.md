## API Usage Guide
To be able to use the API, you should use your username and password. You can make a request with Postman which is very helpful for API testing.    

### API URLs for general and specific requests:

1. POST, GET request URL for general purpose: [http://{your_deployment_IP_hostname}/api/spell_check ](http://{your_deployment_IP_hostname}/api/spell_check )
2. POST, GET, DELETE request URL for general purpose: [http://{your_deployment_IP_hostname}/api/spell_check/{id} ](http://{your_deployment_IP_hostname}/api/spell_check/{id} )

API-1

Please provide your credentials as shown below.

API-2

You should use POST method to spell your sentence as provided below after entering your credentials.

API-3

You should use GET method to get your all spellings history below after entering your credentials.

API-4

You can get specific spelling using its id provided in step 10. Please id at the end of the URL. For instance: /api/spell_check/2.

API-5

You can delete specific spelling using its id provided in step 10. Please id at the end of the URL. For instance: /api/spell_check/2.

API-6

After clicking Send button, you should see something like below.

API-7

