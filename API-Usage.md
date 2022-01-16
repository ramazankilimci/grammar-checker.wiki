## API Usage Guide
To be able to use the API, you should use your username and password. You can make a request with Postman which is very helpful for API testing.    

### API URLs for general and specific requests:

1. POST, GET request URL for general purpose: [http://{your_deployment_IP_hostname}/api/spell_check ](http://{your_deployment_IP_hostname}/api/spell_check )
2. POST, GET, DELETE request URL for general purpose: [http://{your_deployment_IP_hostname}/api/spell_check/{id} ](http://{your_deployment_IP_hostname}/api/spell_check/{id} )

![https://github.com/ramazankilimci/grammar-checker/blob/main/images/api-usage-1.png](https://github.com/ramazankilimci/grammar-checker/blob/main/images/api-usage-1.png)

Please provide your credentials as shown below.

![](https://github.com/ramazankilimci/grammar-checker/blob/main/images/api-usage-2.png)

You should use POST method to spell your sentence as provided below after entering your credentials.

![](https://github.com/ramazankilimci/grammar-checker/blob/main/images/api-usage-3.png)

You should use GET method to get your all spellings history below after entering your credentials.

![](https://github.com/ramazankilimci/grammar-checker/blob/main/images/api-usage-4.png)

You can get specific spelling using its id provided in step 10. Please id at the end of the URL. For instance: /api/spell_check/2.

![](https://github.com/ramazankilimci/grammar-checker/blob/main/images/api-usage-5.png)

You can delete specific spelling using its id provided in step 10. Please id at the end of the URL. For instance: /api/spell_check/2.

![](https://github.com/ramazankilimci/grammar-checker/blob/main/images/api-usage-6.png)

After clicking Send button, you should see something like below.

![](https://github.com/ramazankilimci/grammar-checker/blob/main/images/api-usage-7.png)

