Các contract mới nên dùng `stateUtil`. Version tới của sunseed compiler cũng sẽ compile sang `stateUtil` nên dùng sớm cho quen.

### 1. Cách khai báo stateUtil

```js
const { stateUtil } = require(';')
const { define, defineList, defineAutoList } = stateUtil(this)
```

Lúc này ta sẽ có 3 hàm để định nghĩa state nhưng để dùng cho các trường hợp khác nhau:
1. `define`: để định nghĩa biến là 1 item (number, boolean, string, hoăc object)
2. `defineList`: để định nghĩa 1 danh sách (tương tự như 1 table trong cơ sở dữ liệu quan hệ)
3. `defineAutoList`: tương tự như `defineList`, nhưng có ID (primary key) tự sinh (là số từ 0 và mỗi dòng tăng thêm 1)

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
const settings = define(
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

Như vậy, hàm `value()` vừa có thể dùng để set và get giá trị. Chú ý là đối với loại `list` sẽ nói sau đây thì không thể dùng `value` vì danh sách có thể rất dài.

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

`users` là list có ID là address, còn `praises` sẽ là list có ID tự sinh.

```js
const users = defineList(
  'users', // tên table
)
const praises = defineAutoList( // praises là lời khen tặng
  'praises', // tên table
)
```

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

**Chú ý**: nếu là list thường thì object cần có 1 field là `id` nếu không sẽ bị báo lỗi. Còn đối với list có ID tự động thì object truyền vào không được có field ID (nếu có thì nó sẽ được dùng và không được tự sinh).

**Chú ý**: add và set khác nhau. Add thì sẽ thêm 1 item vào, nếu có item với ID đó rồi thì sẽ báo lỗi. Set thì chưa có sẽ add, còn có rồi sẽ ghi đè lên (replace).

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

Một số cách query data có thể xem ở đây: https://github.com/TradaTech/icetea/blob/master/test/js/state.test.js#L34