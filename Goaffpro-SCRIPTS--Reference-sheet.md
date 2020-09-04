## Reference sheet of methods

### Loading Scripts
Loading third party libraries in the custom scripts
* `loadScript(src)`
* `loadMomentJs()`
* `loadBigJs()`

***

### HTTP Clients (instance of axios library)
* `getApiClient()`

Returns API client loaded with admin credentials to interact with goaffpro admin API

* `getCorsClient()`

Returns AXIOS Http client which can bypass cors restriction

* `getHttpClient()`

Returns AXIOS http client

***

### Helper functions to query admin api

* `apiGet(endpoint, queryObject)`
* `apiPost(endpoint, dataObject)`
* `apiDel(endpoint)`


