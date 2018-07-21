**Alex**: Hi Leon,

**Leon**: Hey Alex,

**Alex**: Could you please help me to filter the selected quarter data from collection?

**Leon**: Okay Alex, Lets do that 👍,

> Lets assume **totalMonths** JSON has financial year data(4 quarter)

```javascript
var totalMonths = [{
        "month": 1,
        "age": 36,
        "active": true
    },
    {
        "month": 2,
        "age": 40,
        "active": false
    },
    {
        "month": 3,
        "age": 37,
        "active": true
    },
    {
        "month": 4,
        "age": 36,
        "active": true
    },
    {
        "month": 5,
        "age": 40,
        "active": false
    },
    {
        "month": 6,
        "age": 37,
        "active": true
    },
    {
        "month": 7,
        "age": 36,
        "active": true
    },
    {
        "month": 8,
        "age": 40,
        "active": false
    },
    {
        "month": 9,
        "age": 37,
        "active": true
    },
    {
        "month": 10,
        "age": 36,
        "active": true
    },
    {
        "month": 11,
        "age": 40,
        "active": false
    },
    {
        "month": 12,
        "age": 37,
        "active": true
    }
]
```

> Selected quarters **selectedQtrs** //[0,1,2,3] lets consider quarters starts from 0.
```javascript
var selectedQtrs = [0, 3]
``` 


> Total months **totalMonths**
```javascript
var totalMonths = _.chunk(_.range(0, 12), 3)
```

> Filter months for selected quarters from total months
```javascript
var filtered_months = _.reduce(_.map(selectedQtrs, (item) => totalMonths[item]), function(flattened, other) {`
    `return flattened.concat(other);`
`}, []);
```
> Finally filter data from collection 
```javascript
_.map(filtered_months, (item) => totalMonths[item])
```

Leon: Thats it, Alex!

Alex: Thanks Leon !!.