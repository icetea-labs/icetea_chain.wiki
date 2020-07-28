Các contract mới nên dùng `stateUtil`. Version tới của sunseed compiler cũng sẽ compile sang `stateUtil` nên dùng sớm cho quen.

### 1. Cách khai báo stateUtil

```js
const { stateUtil } = require(';')
const { path } = stateUtil(this)
```

Biến `path` lúc này dùng để khai báo state.

**TIPS** bạn có thể đặt lại tên biến `path` là `defineState` sẽ thấy dễ hiểu hơn. Ý nghĩa của nó là định nghĩa 1 state. State có 2 loại: loại 1 item (number, boolean, string, hoặc object) và loại 1 danh sách (tương tự table trong database).

### 2. Trường hợp state là 1 item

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
  'settings', // tên object, đặt tên gì cũng được, giống đặt file trên ổ đĩa ấy
)
```

Khai báo này có thể đặt ngoài class `@contract` cũng được, hoặc đặt bên trong dưới dạng 1 field cũng được. Khai báo ngoài thì tiện hơn vì ko cần dùng `this` để truy cập.

Ta get giá trị của `setting1` như sau:

```js
settings.get(
  'setting1', // tên field muốn get
  false, // default value, nếu bỏ qua thì là undefined
)
```

Ta set giá trị của `setting1` như sau:

```js
settings.set('setting1', true)
```

Bạn cũng có thể get và set giá trị của toàn bộ settings như sau:

```js
// get toàn bộ object, nếu ko có thì là undefined
console.log(settings.value())

// set giá trị cho toàn bộ object (đè lên object cũ)
settings.value({
  setting1: true,
  setting2: 1,
  setting3: 'someString'
})
```

Chỉ nên dùng value() nếu state là 1 item. Còn đối với state là 1 list, không được dùng vì dữ liệu quá nhiều sẽ làm chậm hệ thống.

### 3. Trường hợp state là 1 list (tương tự 1 table trong DB)

Cách khai báo cũng tương tự. Ví dụ ta muốn lưu 2 list như sau:

```js
users: {
  address1: { point : 100n},
  address2: { point: 0n }
}

praises: {
  0: { from: 'x', to: 'y', at: timestamp, point: 100n, message: 'Thanks'},
  1: { from: 'y', to: 'z', at: timestamp, point: 1000n, message: 'Great job!'},
}
```

```js
const users = path(
  'users', // tên table
)
const praises = path( // praises là lời khen tặng
  'praises', // tên table
)
```

Điểm cần chú ý là table `users` của ta thì key là address của user, còn table `praises` ta sẽ dùng primary key là ID tự sinh. Mỗi lần insert 1 dòng nó tăng lên 1.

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
users.get(address, {}) // {} là default value
users.get([address, 'point'], 0n)
```

Đối với table `praises`, là tự sinh ID nên ta thêm row bằng lệnh `add`.

```js
const id = praises.add({
  from: 'x',
  to: 'y',
  point: 100n,
  message: 'Great job',
  at: block.timestamp,
})
```

Chú ý rằng lệnh add tự tạo ra 1 id mới và trả về. Bạn có thể dùng id này để get, set, delete, hoặc delete sau đó.

Ví dụ:
```js
praises.get(id, {})
praises.get([id, 'point'], 0)
praises.set(id, newObject)
praises.delele(id)
praises.mergeAt(id, { point: 200n }) // update point còn giá trị khác giữ nguyên
// cũng có thể dùng hàm như dưới đây
praises.set([id, 'point'], oldPoint => (oldPoint || 0n) + 1)
```

Có thể query các items thoả mãn điều kiện đã cho.

```js
const myPraises = praises.query({
  filter: p => [p.from, p.to].includes(msg.sender)
})
```

Query còn hỗ trợ rất nhiều tham số khác, ví dụ:

```js
const myPraises = praises.query({
  filter: p => [p.from, p.to].includes(msg.sender),
  begin: 10, // lấy từ item index là 10 (tính từ 0), tiện cho phân trang
  end: 20,
  orderBy: ['at', 'point'],
  orderByOrders: ['desc', 'asc'] // phải dùng chữ thường
})
```

Thêm option `count: true` nếu muốn đếm xem có bao nhiêu item (để phân trang chẳng hạn). Và còn rất nhiều option khác chưa liệt kê ở đay (hỏi @thith).