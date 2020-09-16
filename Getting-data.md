# The `get` method

By using the `get` method you can retrieve the data previously added to the instance. This method is defined as below:
```
get(key[, options])
```

You can retrieve your data using the key you defined it:
```javascript
storage.get('userOne')
```

## Options

The `options` argument of this method receives an object which can alter the behavior of the method.

### `hashedKey`

_type:_ `boolean`

If you defined your data using the `hashKey` option, you should set this option to `true` in order to be able to retrieve your data:
```javascript
storage.set('userOne', 'Adnan', { hashKey: true })

console.log(storage.get('userOne', { hashedKey: true }))
```