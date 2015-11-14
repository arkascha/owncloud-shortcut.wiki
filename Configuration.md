## Preparations
To be able to use this app you need to provide the preconditions mentioned in the introduction. 

Again: this app does not take any action to implement those preconditions for you. It relies on those preconditions, thus the name. You have to take care yourself to setup the request redirection as required by the app. Implement and test that setup, only then you should configure this app. 

To be able to really shorten the share URLs owncloud creates you need to be able to use a short base url that you can use exclusively for this purpose. Typically that is the case if at least one, better two of these aspects are fulfilled: 
* you can use a domain name that is really short, shorter than the one used to operate owncloud
* you can use a really short path for a URL based on that short domain, ideally none or a single character. 

If that is the case then you have to setup a request redirection like this. 
Any requests to the short URL are redirected to the long URL. The "share token", a 16 character wide random alphanumeric string, has to stay part of the rewritten URL. The redirection will typically have to be setup as external redirection, unless you know exactly what you are doing. 

### Principle: 
Let's assume this is your situation: 
- you operate your owncloud under a URL like https://public.really-long-domain.site/cloudservice/
- you can use the short domain name dom.site and the base URL https://dom.site/s/ can be used for here

Then you should setup a request redirection such that all requests to https://dom.site/s/<16-character-share-token> are redirected to https://public.really-long-domain.site/cloudservice/index.php/s/<16-character-share-token>. Note that the <16-character-share-token> here obviously stands for the 6 character wide share token created by owncloud. It is dynamic, but has a fixed length of 16 characters and consists only of digits and lower and uppercase normal letters. It is not part of the redirection rule, but it has to stay part of the request URL during the redirection. 

### Examples: 
#### Using a "rewrite rule" based on the rewriting module for the Apache http server: 
```
RewriteEngine on
//...
RewriteRule /s/(.*)$ https://public.really-long-domain.site/cloudservice/index.php/s/$1 [L,R=301]
```

#### Using a "redirection rule" based on the alias module for the Apache http server: 
```
Redirect /s/ https://public.really-long-domain.site/cloudservice/index.php/s/
```

#### Using a rewrite rule in nginx:: 
```
server {
	listen 80;
	server_name dom.site;
        rewrite ^/s/(.*)$ https://public.really-long-domain.site/cloudservice/index.php/s/ permanent
}
```
## Shortcut section on the admin page
In the "admin" page of the owncloud web frontend is a separate section for the app. It is titled "Shortcut" and also shown in the admins page navigation on the left hand side. 

## What to fill in
That section offers a single text input field. You have to fill in the base url that gets redirected to your actual owncloud installation. That redirection setup should be prepared before you configure this app. It should be tested and working as described and required here. If that is not (yet) the case then you should wait with this configuration. 
