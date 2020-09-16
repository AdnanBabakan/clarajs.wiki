# The `set` and `setIfDoesntExist` methods

To set a value and store it in your database you should use the `set` method. The `set` method is defined as below:
```
set(key, value[, options])
```

The most basic usage of this method is as below:
```javascript
storage.set('userOne', 'Jane Doe')
```

If the key already exists the value will be replaced.

The `setIfDoesntExist` method works exactly like the `set` method except if the key already exists it won't be updated.
```javascript
storage.setIfDoesntExist('userOne', 'John Doe')
```

## Options

There are some options available to set while using the `set` or `setIfDoesntExist` methods to alter some behaviors of this method. The `options` argument of the `set` method receives an object which their keys are explained below.

### `hashKey`

_type:_ `boolean`

If set to `true` the key of your data will be hashed using md5:
```javascript
storage.set('userOne', 'Adnan', { hashKey: true })
```

### `hashValue`

_type:_ `boolean`

If set to `true` the value of your data will be hashed using md5:
```javascript
storage.set('userOne', 'Adnan', { hashValue: true })
```

### `uniqueValue`

_type:_ `boolean`

If set to `true` the value of the data getting set should be unique (it shouldn't already exist in this instance):
```javascript
storage.set('userOne', 'Adnan', { uniqueValue: true })
```

If you try to add two records with the same value while setting the `uniqueValue` to `true` you will receive an error:
```javascript
storage.set('userOne', 'Adnan')
storage.set('userTwo', 'Adnan', { uniqueValue: true })
```

So the code above will throw an error.

### `expiresIn`

_type:_ `string` or `number`

Using this option you can set how long this record would exist. You can set it using a string using human readable format such as `'1ms'`, `'1s'`, `'1m'`, `'1h'`, `'1d'`, or `'1w'`. If you use a number like `200` it will be considered as milliseconds.
```javascript
storage.set('userOne', 'Adnan', { expiresIn: '1h' })
```

### `limit`

_type:_ `number`

This options lets you limit the times this record can be retrieved.
```javascript
storage.set('userOne', 'Adnan', { limit: 5 })
```