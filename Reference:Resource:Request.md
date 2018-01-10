# Request

The Request class is a simple wrapper for request configuration that we hand-off to our HTTP provider (Axios). It's essentially a moment in time to build an object.

It has not value called outside of the context of the Resource. We believe the code to be self-documenting so we are simply adding it here:

***

```
'use strict';

/***********************************************************************************************************************************************
 * CONTINUUM - RESOURCE - RESPONSE
 ***********************************************************************************************************************************************
 * @description
 */

/**
 * Request Class
 * @description Essentially creates a consistent configuration object for Axios requests.
 *              The benefit of this is, if we ever decide to change our HTTP library, we can build
 *              any new configuration here.
 * @type {[type]}
 */
module.exports = class Request {
  constructor(method='get', config={}) {
    this.method = method;
    this.params = config.params || {};
    this.url = config.url || '';
    this.data = config.data || {};
    this.headers = config.headers || {};
    this.auth = config.auth || {};
  }
}
```