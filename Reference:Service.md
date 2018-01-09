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

The Service's OTS methods are _stubs_ grouped into two categories: `inbound` and `outbound`.

##### Inbound
<table>
<thead>
<tr>
<th>Name</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>get</td>
<td>Called In the Domain `GET` flow _after_ Model validation.</td>
</tr>
<tr>
<td>create</td>
<td>Called In the Domain `POST` flow _after_ sending data to the Resource.</td>
</tr>
<tr>
<td>update</td>
<td>Called In the Domain `PUT` flow _after_ sending data to the Resource.</td>
</tr>
</tbody>
</table>

##### Outbound
<table>
<thead>
<tr>
<th>Name</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>create</td>
<td>Called In the Domain `POST` flow _before_ sending data to the Resource.</td>
</tr>
<tr>
<td>update</td>
<td>Called In the Domain `PUT` flow _before_ sending data to the Resource.</td>
</tr>
<tr>
<td>delete</td>
<td>Called In the Domain `DELETE` flow _before_ sending data to the Resource.</td>
</tr>
</tbody>
</table>

### Examples
***

```
// /app/domains/users/users.service.js

import {Service} from '@continuum/continuum';

const Users = new Service();

Users.inbound.get = function(data) {
  // perform custom, synchronous transforms
  return data.filter(Boolean);
};

Users.outbound.update = function(data) {
  // perform custom, synchronous transforms
  delete data.propertyNotToBeSentToResource;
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
