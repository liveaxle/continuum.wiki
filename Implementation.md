This sections aims to cover how everything fits together for a few use cases. For specific module API, please see the reference section.
***
#### Creating a Domain

The entry point to this way of thinking is a `domain`. A domain is expected to be given instances of any modules you give it, expose them, and wire them together. Consider:

```
/app
/--/domains
/--/domains/users/
/--/domains/users/users.store.js
/--/domains/users/users.service.js
/--/domains/users/users.model.js
/--/domains/users/index.js
/--/public
/--/public/home.js
```

The above shows a fairly typical folder structure, with some sort of *home page* and a users domain. Let's take a look at the state of our domain as it would be above.

*`/domains/users/index.js`*
```
import {Domain} from '@continuum/core';
import Service from './users.service';
import Model from './users.model';
import Resource from './users.resource';
import Store from './users.store';

/**
 * User's Domain export.
 */
export default new Domain('Users', {Service, Store, Model, Resource});
```

#### Using a Domain

Now, inside of some view-controller function (really any function that is called in response to a url change):

*`/public/home.js`*

```
import Users from '~/domains/users';


function controller() {
  Users.get()
   .then(users => {
    // Do something with users.
   })
}
```

On the surface it is really that simple, but lets talk about what a `<Domains>.get` is really doing:

* First it checks the provided `Store` to see if any data exists and isn't *expired*
    * If data is found in the store return it.
    * If no data is found, pull from `Resource`
* Once data is returned from the `Resource` it is given to the `Service` to perform any inbound transformations.
* Once the service has completed any transforms it is saved to the `Store`
* Once the data has been saved to the store it dispatches an event.
* Additionally it returns the data to the caller. 

This means that you can be reactive to any store updates, both on page load and thereafter. Consider:

*`/public/home.js`*

```
import Users from '~/domains/users';


class HomeComponent {
  constructor() {
    super();

    this.subscriptions = {
      users: Users.subscribe(this.updateUsers)
    };
  }

  someFunctionThatRunsWhenTheComponentIsLoaded() {
    Users.get();
  }

  someFunctionThatRunsWhenTheComponentIsDestroyed() {
    Object.keys(this.subscriptions).forEach(sub => this.subscriptions[sub].cancel());
  }

  updateUsers(data) {
    // Thing that updates users because the store was updated.
  }
}
```
By doing it this way you avoid having to care about *when* the data call is finished an instead just create a subscription that will run *whenever* it's finished.

