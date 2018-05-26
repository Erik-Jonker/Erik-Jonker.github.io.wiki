### Return a string with initial letter uppercase
`ucfirst(string) {
   return string.charAt(0).toUpperCase() + string.slice(1);
}`

### Find an item in an array of objects by using the key

### Duplicate an object array and change the keys

### Todo
this.flags = response.body.flags.map(val => ({value: val.flagid, text: val.flagname}));
this.newFlags.findIndex(flag => flag.text == flagtext);
personFlags = personFlags.filter(value => value !== undefined);