### Calling a function in a child component
> You can access anything inside a child component (data, functions, etc). To do so, create a reference for the component
```html
<template>
  <div> 
    <child-component ref="customref"></child-component>
  </div>
</template>
```
> and now you can trigger a function in the child component
```javascript
methods: {
  triggerChildFunction()
  {
    this.$refs.customref.childFunction();
  }
}
```

***

### Emit an event to a parent
> If the child component must let the parent know of a change that happened, they can do so by emitting an event

_In the child component:_

```javascript
methods: {
  emitCustomEvent()
  {
    this.$emit('customeventname'); //NB! Do not camelCase or kebab-case here
  }
}
```
> Now listen for the event in the parent component:

```html
<template>
  <div> 
    <child-component v-on:customeventname="doSomething"></child-component>
    <!-- OR: <child-component @customeventname="doSomething"></child-component> -->
  </div>
</template>
```

***

### Creating a file uploader
```html
<v-text-field
 @click="pickFile('ref')"
 v-model='somemodel'
 label="Select image"
 prepend-icon='attach_file'>
</v-text-field>
 <input
 type="file"
 style="display: none"
 :ref="'someref'"
 accept="image/*"
 @change="onFilePicked($event, 'someting')"
>
```