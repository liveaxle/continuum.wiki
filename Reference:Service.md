# Service

Services are the official way to handle in/out/bound transforms of data from the Domain's Resource. They are also an acknowledgement that your UI will need to do a bunch of custom stuff to meet business needs; thereby serving as a place for you to put any functional code your UI needs to consume (filtering, sorting, etc).

As a best practice, functions attached to the Service should be *functionally pure* meaning they should take an input, have an output and have no side effects.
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
     <td>Configuration object to drive service behavior. No options at this time.</td>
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
     <td>inbound</td>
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
           <td>Mixed</td>
           <td>
             {none required}
           </td>
           <td> Data provided from the Domain after retrieving it from Resource.
         </tr>
       </table>
     </td>
     <td>Data after any transforms.</td>
     <td>Moment in time after data is fetched and before returned to the caller to perform any transforms.</td>
   </tr>
   <tr>
     <td>outbound</td>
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
           <td>Mixed</td>
           <td></td>
           <td>Data from domain.</td>
         </tr>
       </table>
     </td>
     <td>Data after any transforms</td>
     <td>Moment in time to transform data before it goes out to whatever is behind Resource.</td>
   </tr>
  </tbody>
</table>

### Examples
***

```
// /app/domains/users/users.service.js

import {Service} from '@continuum/continuum';

const Users = new Service();

Users.inbound = function(data) {
  // perform custom, synchronous transforms
  return data;
};

Users.outbound = function(data) {
  // perform custom, synchronous transforms
  return data;
};

export default Users;
```

```
// /app/views/home.js
import {Users} from '/app/domains';

function Controller() {
 Users.get(); // inbound transforms will be called in this flow
}
```
