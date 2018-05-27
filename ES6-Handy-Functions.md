#### Markdown cheatsheet
https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet

### Return a string with initial letter uppercase
`ucfirst(string) {
   return string.charAt(0).toUpperCase() + string.slice(1);
}`

***

### Random number
_Random number between 0 - 99_
```javascript
let random = Math.floor((Math.random() * 99) + 0);
```

***

### Format South African cell number

> 27836589874 to +27 83 658 9874

```javascript
formatMobile(mobile) {
  if (!mobile) return null;

  if(!(mobile.chartAt(0) === 2 && mobile.chartAt(1) === 7))
  mobile = '27' + mobile;

  mobile = '+' + mobile;
  mobile = mobile.split('');
  mobile.splice(3, 0, ' ');
  mobile.splice(6, 0, ' ');
  mobile.splice(10, 0, ' ');
  return mobile.join('');
},
```

***

### Normal function vs Arrow function
**Normal Function**
```javascript
function(cust){
   return cust.name.toLowerCase().indexOf('Jon Snow') >= 0; //returns true or false
}
```
**Arrow Function**
```javascript
cust => cust.name.toLowerCase().indexOf('Jon Snow') >=0 //return true or false
```

***

### Find the index of an item in an array of objects by using the key
`[{item: 'Bread', id: 4 }, { item: 'Milk', id: 9 }, { item: 'Coffee', id: 6}]`

_Find the index of 'Milk'_

```javascript
let index = array.findIndex(val => val.item == 'Milk');
```
index will be 1 
```javascript
console.log(array[index].id) //9
```

***

### Duplicate an object array and change the keys
_Change_

`[{text: 'Koos', value: 1}, {text: 'Joos', value: 4}, {text: 'Boos', value: 3}]`

_to_

`[{name: 'Koos', userid: 1}, {name: 'Joos', userid: 4}, {name: 'Boos', userid: 3}]`

**Function:**
```javascript
let newArray = oldArray.map(val => ({name: val.text, userid: val.value}));
```

***
### Filter an array (remove specific values)
> Handy for creating a search input

```javascript
let foods = [
  {item: 'meat', category: 'protein'},
  {item: 'wheat', category: 'grain'},
  {item: 'eggs', category: 'protein'},
  {item: 'yoghurt', category: 'dairy'},
  {item: 'cheese', category: 'grain'},
  {item: 'rice', category: 'protein'},
  {item: 'milk', category: 'dairy'},
];
```
_Remove protein_

```javascript
foods = foods.filter(value => value.category != 'protein');
```
_Result_
```javascript
console.log(foods); 

/*
[
  {item: 'wheat', category: 'grain'},
  {item: 'yoghurt', category: 'dairy'},
  {item: 'cheese', category: 'grain'},
  {item: 'milk', category: 'dairy'},
]
*/
```

***

### Using filters for search functions

```javascript
data(){
   return {
      searchFor: '',
      customers: [
          { id: '1', name: 'Jon Snow'},
          { id: '2', name: 'Deanerys Targarian'},
          { id: '3', name: 'Jaime Lanister'},
          { id: '4', name: 'Tyron Lanister'}
        ]
    }
},
computed:
{
    filterCustomers()
    {
       return this.customers.filter(
          cust => cust.name.toLowerCase().indexOf(this.searchFor.toLowerCase()) >=0
       )
    }
}
```

***


### Creating a custom promise