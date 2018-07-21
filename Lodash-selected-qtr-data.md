
var users = [
  { user: '0', age: 37, active: true},
  { user: '1', age: 36, active: true },
  { user: '2',  age: 40, active: false },
  { user: '3', age: 37, active: true},
  { user: '4', age: 36, active: true },
  { user: '5',  age: 40, active: false },
  { user: '6', age: 37, active: true},
  { user: '7', age: 36, active: true },
  { user: '8',  age: 40, active: false },
  { user: '9', age: 37, active: true},
 { user: '10', age: 36, active: true },
 { user: '11',  age: 40, active: false }
]
var selected_qtr = [0,3]
var lists = _. chunk(_.range(0,12), 3)
var filtered_months = _.reduce(_.map(selected_qtr, (item) => lists[item]), function(flattened, other) {
  return flattened.concat(other);
}, []);
_.map(filtered_months, (item) => users[item])



