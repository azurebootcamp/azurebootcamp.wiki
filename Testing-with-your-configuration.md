# Testing

## Version 1.2

In version 1.2, support for online testing is added. You can copy your config file at [Test JSON file Online](http://singapore.azurebootcamp.net/Home/Verify) and click 'Verify JSON'. If there are any errors, you will be notified immediately, else you will see the output of your site. 

Isn't that cool?

If you are using v1.2, this verification tool is also available on your website `/Home/Verify` :+1: 

## Version 1.1

If you are using older version 1.1, support for testing the website has been added. By default, the configuration taken is from [Official GitHub Repo](https://github.com/punitganshani/azurebootcamp-data) so that the configuration is also used in the Mobile App.

Once the site is hosted with minimal configuration, you can add a query string parameter `proxyUrl` to the URL and mention full `HTTP` or `FILE` path.

For example, on local machine, you can host the website in `IIS` or use `DNX` and use URLs like

### For Local File

```
http://localhost:5000/?proxyUrl=F:\data.json
```


### For Internet based File

```
http://localhost:5000/?proxyUrl=http://abc.com/data.json
```

This can be used to verify `data.json` file before checking in to GitHub
