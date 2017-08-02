Each micro service will run in a different port and the calling UI may run on port 80.
In AngularJs, the calls will be like this:

return $http.post('/authservice/authenticate', {
userName : username,
password : password
});

The following apache rewrite rules will take the called URL and embed the appropriate port based on the port used by the micro service.

RewriteEngine On
ProxyPreserveHost On
RewriteRule .*accservices/(\w+)/(\w+) http://mydigitalbanking.com:8090/accservices// [R]
RewriteRule .*cardservices/(\w+)/(\w+) http://mydigitalbanking.com:8100/cardservices// [R]
RewriteRule .*loanservices/(\w+)/(\w+) http://mydigitalbanking.com:8110/loanservices// [R]
RewriteRule .*authservices/(\w+)/(\w+) http://mydigitalbanking.com:8120/authservices// [R]
RewriteRule .*pymtservices/(\w+)/(\w+) http://mydigitalbanking.com:8130/pymtservices// [R]
RewriteRule .*txfrservices/(\w+)/(\w+) http://mydigitalbanking.com:8140/txfrservices// [R]
RewriteRule .*invservices/(\w+)/(\w+) http://mydigitalbanking.com:8150/invservices// [R]
RewriteRule .*reportservices/(\w+)/(\w+) http://mydigitalbanking.com:8160/reportservices// [R]