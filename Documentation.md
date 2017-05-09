## Métodos e exemplos de uso

### warble.type(value)

**Tipos de retornos:** `String`.

**Descrição:** Retorna o tipo do valor passado como parâmetro.

```javascript
var value = ['lorem', 'ipsum'];

warble.type(value); // "array"
```

---

### warble.is(value, types)

**Tipos de retornos:** `Boolean`.

**Descrição:** Testa o valor informado no parâmetro `value` com um ou mais tipos informados no parâmetro `types`.

```javascript
var value = -1;

warble.is(value, 'number'); // true

warble.is(value, 'positive'); // false

warble.is(value, ['numeric', 'positive']); // false

warble.is(value, ['numeric', 'negative']); // true
```

---

#### warble.fn.is.email(value)
#### warble.fn.is.numeric(value)
#### warble.fn.is.integer(value)
#### warble.fn.is.positive(value)
#### warble.fn.is.negative(value)
#### warble.fn.is.even(value)
#### warble.fn.is.odd(value)

---

### warble.validate(value, validationObject)

---

#### warble.fn.validate.required(value, isRequired = false)
#### warble.fn.validate.pattern(value, pattern = /(?:)/)
#### warble.fn.validate.min(value, min = -Infinity)
#### warble.fn.validate.max(value, max = Infinity)
#### warble.fn.validate.minlength(value, min = 0)
#### warble.fn.validate.maxlength(value, max = Infinity)
#### warble.fn.validate.type(value, type)
#### warble.fn.validate.is(value, options)
#### warble.fn.validate.range(value, range = [-Infinity, Infinity])
#### warble.fn.validate.equal(value, key)
#### warble.fn.validate.conditional(value, conditionalFunction)
#### warble.fn.validate.options(value, options)
#### warble.fn.validate.instance(value, constructor)

---

### warble.model(validation)
