# Store

Simply put the Store is just a state-management tool. It is used by Domains to cache resource output. Additionally, on subsequent retrieval initiatives the store is first consulted.

The store *can* be used outside of the domain flow. If you deem it necessary to have many distinct state stores for a single domain, you can definitely do so (see examples below).

### Members

***

<table>
  <thead>
   <tr>
     <th>Name</th>
     <th>Type</th>
     <th>Description</th>
     <th>Required</th>
   </tr>
  </thead>
  <tbody>
   <tr>
     <td>config</td>
     <td>Object</td>
     <td>Configuration to determine Store behavior. Currently there is nothing specified.</td>
     <td>False</td>
   </tr>
  </tbody>
</table>

### Methods

***

<table>
  <thead>
   <tr>
     <th>Name</th>
     <th>Arguments</th>
     <th>Returns</th>
     <th>Description</th>
   </tr>
  </thead>
  <tbody>
   <tr>
     <td>get</td>
     <td>
       <table>
         <tr>
           <th>Name</th>
           <th>Type</th>
           <th>Options</th>
           <th>Description</th>
         </tr>
         <tr>
           <td colspan="4">N/A</td>
         </tr>
       </table>
     </td>
     <td>Data</td>
     <td>Get's the store's contents</td>
   </tr>
   <tr>
     <td>set</td>
     <td>
       <table>
         <tr>
           <th>Name</th>
           <th>Type</th>
           <th>Options</th>
           <th>Description</th>
         </tr>
         <tr>
           <td>data</td>
           <td>mixed</td>
           <td>
             {none required}
           </td>
           <td>Data of any type you are trying to save to the store.</td>          
         </tr>
       </table>
     </td>
     <td>The instance of the Store.</td>
     <td>Saves data to the store.</td>
   </tr>
   <tr>
     <td>subscribe</td>
     <td>
       <table>
         <tr>
           <th>Name</th>
           <th>Type</th>
           <th>Options</th>
           <th>Description</th>
         </tr>
         <tr>
           <td>callback</td>
           <td>Function</td>
           <td></td>
           <td>This function will be called when a change to the store happens.</td>
         </tr>
       </table>
     </td>
     <td>
       Returns a function to later cancel the subscription.
     </td>
     <td>Subscribes to changes</td>
   </tr>
   <tr>
     <td>dispatch</td>
     <td>
       <table>
         <tr>
           <th>Name</th>
           <th>Type</th>
           <th>Options</th>
           <th>Description</th>
         </tr>
         <tr>
          <td>data</td>
          <td>mixed</td>
          <td></td>
          <td>Data you wish to send to all current store subscriptions.</td>
         </tr>
       </table>
     </td>
     <td>
       Data from the store
     </td>
     <td>Forces subscribers to be notified of a store change</td>
   </tr>
  </tbody>
</table>

### Examples
***

#### Using a single Store through a Domain.
```
// /app/domains/users/users.store.js

import {Store} from '@liveaxle/continuum';

export default new Store({}); // initialize it with an empty object.
```

```
// /app/views/home.js
import {Users} from '/app/domains';

function Controller() {
  this.subscriptions = {
    users: Users.subscribe(updateUsers)
  }
}

function updateUsers(data) {
 // response to change in store
}
```

#### Using multiple Stores in a single Domain

```
// /app/domains/users/users.store.js

import {Store} from '@liveaxle/continuum';

const Users = new Store([]);
Users.stuff = new Store();
Users.things = new Store();

export default Users;
```

```
// /app/domains/users/index.js
import {Domain} from '@liveaxle/continuum'
import Store from './users.store';


export default new Domain('users', {Store});
```

```
// /app/views/home.js
import {Users} from '/app/domains';

function Controller() {
  this.subscriptions = {
    users: Users.subscribe(updateUsers),
    stuff: Users.Store.stuff.subscribe(updateUserStuff),
    things: Users.Store.things.subscribe(updateUserThings)
  }
}

function updateUsers(data) {
 // response to change in store
}

function updateUserStuff(data) {
 // response to change in store
}

function updateUserThings(data) {
 // response to change in store
}

```

Ultimately, this is just javascript, you can structure your Domain as creatively as you want. The only constraint here is that the Domain proxies the `subscribe` and `dispatch` methods of the store it is given at the time of instantiation.