# The `exists` method

This method returns a boolean determining the existence of the key passed to it. This method is defined as below:
```
exists(key[, options])
```

You can use it as below:
```javascript
storage.exists('userOne')
```

## Options

The `options` argument of this method can alter the way this method behaves.

### `hashedKey`

If you defined your data using the `hashKey` options set to `true`, you should set this options to `true` as well:
```javascript
storage.set('userOne', 'Adnan', { hashKey: true })

console.log(storage.exists('userOne', { hashedKey: true }))
```