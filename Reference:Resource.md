# Resource

A Resource is a way to set up HTTP communication with a data provider. The idea is that a Domain should have one Resource. Resources usually represent one entity anyways, if you find yourself wanting a Domain to make calls to many endpoints, you should break those up into separate domains and have the aggregation higher in the call stack (like a view controller initiating the domain requests and using a service method later to put them in a desired structure).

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
     <td>name</td>
     <td>string</td>
     <td>Name of the resource, serves as the base name to craft all request URL's with.</td>
     <td>true if `config.path` is not provided</td>
   </tr>
   <tr>
     <td>config</td>
     <td>Object</td>
     <td>
       <table>
         <tr>
           <th>name</th>
           <th>type</th>
           <th>description</th>
           <th>required</th>
         </tr>
         <tr>
           <td>path</td>
           <td>string</td>
           <td>can be used as the Resource's base url path instead of `name`</td>
           <th>false unless `name` is not provided</th>
         </tr>
       </table>
     </td>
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
           <td>Data provided from the Domain after retrieving it from Resource.</td>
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
