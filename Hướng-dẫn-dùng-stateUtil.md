Các contract mới nên dùng `stateUtil`. Version tới của sunseed compiler cũng sẽ compile sang `stateUtil` nên dùng sớm cho quen.

### 1. Cách khai báo stateUtil

```js
const { stateUtil } = require(';')
const { path } = stateUtil(this)
```

Biến `path` lúc này dùng để khai báo state.

**TIPS** bạn có thể đặt lại tên biến `path` là `defineTable` sẽ thấy dễ hiểu hơn. Ý nghĩa của nó là định nghĩa 1 'table', như table trong database ấy. Tuy nhiên, nó cũng có thể dùng để định nghĩa 1 object (chứ ko phải 1 list như table).

### 2. Trường hợp state là 1 object

Ví dụ, ta có 1 object là settings. Ta muốn save 1 state có dạng như sau:
```js
settings: {
  setting1: true,
  setting2: 1,
  setting3: 'someString'
}
```

Ta khai báo như sau.

```js
const settings = path(
  'settings', // tên object
  {} // giá trị default
)
```

Khai báo này có thể đặt ngoài class `@contract` cũng được, hoặc đặt bên trong dưới dạng 1 field cũng được. Khai báo ngoài thì tiện hơn vì ko cần dùng `this` để truy cập.

Ta get giá trị của `setting1` như sau:

```js
settings.get(
  'setting1', // tên field muốn get
  false, // default value, nếu ko set thì là undefined
)
```

Ta set giá trị của `setting1` như sau:

```js
settings.set('setting', true)
```

Bạn cũng có thể get và set giá trị của toàn bộ settings như sau:

```js
console.log(settings.value()) // get toàn bộ object
settings.value({
  setting1: true,
  setting2: 1,
  setting3: 'someString'
})
```

Vì `settings` ở đây là 1 object nên set như vậy ok. Còn đối với trường hợp 1 list (table) thì rất không nên làm vậy, vì có rất nhiều data nên sẽ bị chậm.

### 3. Trường hợp state là 1 list (tức là 1 table)

Cách khai báo cũng tương tự. Ví dụ:
```js
const users = path(
  'users', // tên table
  {} // giá trị default, chú ý là để {} chứ ko phải []
)
const praises = path( // praises là lời khen tặng
  'praises', // tên table
  {}
```

Điểm cần chú ý là table `users` của ta thì key là address của user, còn table `praises` ta sẽ dùng primary key (tức là: id) tự sinh. Mỗi lần insert 1 dòng nó tăng lên 1.

Cách set 1 user mới:
```js
users.set(address, info)
```

Cách set chỉ 1 giá trị của user, ví dụ `point`.
```js
users.set([address, 'point'], point)
```

Chú ý `[address, 'point']` chính là đường dẫn (path) tới field cần set.

Get cũng tương tự.
```js
users.get(address, {})
users.get([address, 'point'], 0n)
```

Đối với table `praises`, là tự sinh ID nên ta thêm row bằng lệnh `add`.

```js
const id = praises.add({
  from: 'x',
  to: 'y',
  point: 100n,
  message: 'Great job'
})
```

Chú ý rằng lệnh add tự tạo ra 1 id mới và trả về. Bạn có thể dùng id này để get, set, delete, hoặc delete sau đó.

Ví dụ:
```js
praises.get(id, {})
praises.get([id, 'point'], 0)
praises.set(id, newObject)
praises.delele(id)
praises.mergeAt(id, { point: 200n }) // update
praises.set([id, 'point'], oldPoint => (oldPoint || 0n) + 1)
```

Bạn cũng có thể query  rows thoả mãn điều kiện đã cho.

```js
const fromMe = praises.query({
  filter: p => p.from === msg.sender
})
```

Hoặc

```js
const fromMe = praises.query({
  filter: { from: msg.sender }
})
```