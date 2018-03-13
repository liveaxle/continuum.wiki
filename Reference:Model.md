# Model

A Model's purpose is to serve as the source of truth for _how_ a Domain's data should look. It uses [Joi](https://www.npmjs.com/package/joi) to validate model schemas and will return a validated instance of the Model from the function returned by the constructor.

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
     <td>Name for your model instance</td>
     <td>false (but is advised)</td>
   </tr>
   <tr>
     <td>schema</td>
     <td>Object (Joi Schema)</td>
     <td>Joi schema to represent your data's structure</td>
     <td>true</td>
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
           <td colspan="4">No values supported currently.</td>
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
     <td>reset</td>
     <td>
       <table>
         <tr>
           <th>Name</th>
           <th>Type</th>
           <th>Options</th>
           <th>Description</th>
         </tr>
         <tr>
           <td colspan="4">No Arguments</td>
         </tr>
       </table>
     </td>
     <td>Void</td>
     <td>Resets Model state to point of origin.</td>
   </tr>
  </tbody>
</table>

### Examples
***

While you can work with Resource instances directly, it is advised you do so within the control-flow of a Domain.

```
// /app/domains/users/users.model.js
import Joi from 'joi';
import {Model} from '@continuum/continuum';

export default new Model('users', Joi.object({
  first_name: Joi.string().required().default(''),
  last_name: Joi.string().required().default(''),
  age: Joi.number().required().default(0),
  email: Joi.string().email().default('')
}), {});

```

```
// /app/views/home.js
import {Users} from '/app/domains';

function Controller() {
 Users.get(); // The Domain will validate the Resource data against the Domain Model in its control flow.
 
 // If you needed a blank slate instance of a user model (like in a form to create a new user account, etc)
 // you can call the model constructor because it returns a factory function.
const user = Users.Model();
// the above would return 
/*
{
  first_name: '',
  last_name: '',
  age: 0,
  email: ''
}
*/
}
```
