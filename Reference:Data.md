# Data

Continuum.Data is a simple interface with a few common data manipulation functions. It is stateless and its methods are functionally pure.

### Methods

<table>
<thead>
<tr>
<th>name</th>
<th>description</th>
<th>returns</th>
<th>example</th>
</tr>
</thead>
<tbody>
<tr>
<td>mapify</td>
<td>Turns an array into a map with some configuration. It uses lodash.path so it can support nested key paths as well.</td>
<td>Object</td>
<td>
<pre>
<code>
const arr = [{name:'Hank', age: 50}, {name: 'Harold', age: 55}, {name: 'Henry', age: 60}];
const map = Data.mapify(arr, {users: 'name'});

// map =>
// {
//  users: {
//    Hank: {name:'Hank', age: 50}
//    Harold: {name: 'Harold', age: 55},
//    Henry: {name: 'Henry', age: 60}
//  }
// }
</code>
</pre>
</td>
</tr>
</tbody>
</table>
