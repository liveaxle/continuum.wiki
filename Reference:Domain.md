# Domains

Domains are a way to represent a "real world" thing. They are usually considered to be "first class" members of your application. For example, if I have a business selling cakes, I probably wouldn't make a domain for "frosting". Frosting would be a decorator on a cake within the domain. Unless of course you had a business selling frosting. In which case I would buy you out so I could have an end-to-end monopoly on the lucrative cake trade.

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
     <td>Service</td>
     <td><a href="https://github.com/liveaxle/continuum/wiki/Reference:Service">Continuum.Service</a></td>
     <td>The service instance attached to the domain</td>
     <td>False</td>
   </tr>
   <tr>
     <td>Resource</td>
     <td><a href="https://github.com/liveaxle/continuum/wiki/Reference:Resource">Continuum.Resource</a></td>
     <td>The resource where the source data for this domain exists.</td>
     <td>False</td>
   </tr>
   <tr>
     <td>Store</td>
     <td><a href="https://github.com/liveaxle/continuum/wiki/Reference:Store">Continuum.Store</a></td>
     <td>The store instance where domain data is locally saved</td>
     <td>False</td>
   </tr>
   <tr>
     <td>Model</td>
     <td><a href="https://github.com/liveaxle/continuum/wiki/Reference:Model">Continuum.Model</a></td>
     <td>The the Joi models for the domain data.</td>
     <td>False</td>
   </tr>
   <tr>
     <td>Components</td>
     <td>Object</td>
     <td>Any UI components attached to the domain</td>
     <td>False</td>
   </tr>
   <tr>
     <td>Constants</td>
     <td>Object</td>
     <td>Any constants you wish to include in your domain.</td>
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
           <td>config</td>
           <td>Object</td>
           <td>
             {none required}
           </td>
           <td> This is the configuration object that the Domain will pass to each step/component of the Get flow.
         </tr>
       </table>
     </td>
     <td>Uses the Domain to get data from the Store and/or the Resource</td>
     <td>Promise</td>
   </tr>
   <tr>
     <td>create</td>
     <td>
       <table>
         <tr>
           <th>Name</th>
           <th>Type</th>
           <th>Options</th>
           <th>Description</th>
         </tr>
         <tr>
           <td>config</td>
           <td>Object</td>
           <td>
             {none required}
           </td>
           <td> This is the configuration object that the Domain will pass to each step/component of the Create flow.
         </tr>
       </table>
     </td>
     <td>Uses the Domain to POST data the Resource and then save to the Store</td>
     <td>Promise</td>
   </tr>
   <tr>
     <td>update</td>
     <td>
       <table>
         <tr>
           <th>Name</th>
           <th>Type</th>
           <th>Options</th>
           <th>Description</th>
         </tr>
         <tr>
           <td>config</td>
           <td>Object</td>
           <td>
             {none required}
           </td>
           <td> This is the configuration object that the Domain will pass to each step/component of the Update flow.
         </tr>
       </table>
     </td>
     <td>Uses the Domain to PUT data the Resource and then update the Store</td>
     <td>Promise</td>
   </tr>
   <tr>
     <td>remove</td>
     <td>
       <table>
         <tr>
           <th>Name</th>
           <th>Type</th>
           <th>Options</th>
           <th>Description</th>
         </tr>
         <tr>
           <td>config</td>
           <td>Object</td>
           <td>
             {none required}
           </td>
           <td> This is the configuration object that the Domain will pass to each step/component of the Remove flow.
         </tr>
       </table>
     </td>
     <td>Uses the Domain to DELETE data from the Resource and then update the Store</td>
     <td>Promise</td>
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
     <td>Subscribes to changes</td>
     <td>
       Returns a function to later cancel the subscription.
     </td>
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
     <td>Forces subscribers to be notified of a store change,</td>
     <td>
       Data from the store
     </td>
   </tr>
  </tbody>
</table>

### Configuration
These are the options you can pass to a domain method.

<table>
 <thead>
   <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Default</th>
   </tr>
 </thead>
 <tbody>
  <tr>
    <td>cache</td>
    <td>Determines if data from the domain gets saved to the store.</td>
    <td>true</td>
  </tr>
  <tr>
    <td>force</td>
    <td>Will force the domain to ignore what's in the store and go straight to the resource. *This will overwrite what is currently in the store*</td>
    <td>false</td>
  </tr>
 </tbody>
</table>
***


### Examples
***

```
// /app/domains/users/index.js

import {Domain} from '@liveaxle/continuum';
import Store from './users.store';
import Service from './users.service';
import Model from './users.model';
import Resource from './users.resource';
import Constants from './users.constants';
import Components from './users.components';

export default new Domain('users', {Store, Service, Model, Resource, Constants, Components});
```

```
// Chaining to the Domain Flow
// /app/views/home.js
import {Users} from '/app/domains';

function Controller() {
 Users.get().then(data => someStateFn(data));
}
```

```
// Reacting to the Domain Flow
// /app/views/home.js
import {Users} from '/app/domains';

function Controller() {
 const subscriptions = {
  users: Users.subscribe(someStateFn)
 }

 // Controller data init
 Users.get()
}

function someStateFn(data) {
  // set controller state
}
```

For a React.js example of the above, see the demo app.