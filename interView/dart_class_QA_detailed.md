# Dart 类面试题 · 1问1答（含追问与易错点代码示例）

> 用于大厂面试速刷与深挖。每题包含：**答案要点 → 详解 → 代码示例 → 追问与解答 → 易错点（含错误/正确对照）**。

---

## 1. Dart 构造函数有哪些形式？
**答案要点**  
默认构造、命名构造、重定向构造、`factory` 构造、`const` 构造。`const` 要求 **所有实例字段为 `final`**；`factory` 可 **复用/缓存** 或 **返回子类实例**。

**详解**  
- **默认/参数化**：`Class(this.x, {this.y});`  
- **命名构造**：`Class.named(...)` 提供不同语义的初始化。  
- **重定向构造**：`Class.a() : this.b();` 归一化逻辑。  
- **factory 构造**：可返回已有实例/子类，适合 **单例、对象池、失败复用、惰性创建**。  
- **const 构造**：对象可作为 **编译期常量**，同 Isolate 内同值对象 **驻留为同一实例**。

**代码示例（正确）**
```dart
class A {
  final int x;
  const A(this.x);                // const 构造：字段必须 final

  A.named(this.x);                // 命名构造

  A.redirect(int v) : this.named(v); // 重定向构造

  static final _cache = <int, A>{};
  factory A.cache(int v) {        // factory：缓存/复用
    return _cache.putIfAbsent(v, () => A(v));
  }
}
```

**追问与解答**  
- 何时用 `factory`？→ 当是否“创建新对象”取决于运行时状态（缓存、平台差异、对象池、失败复用）。  
- `const` 有什么优化？→ **常量驻留**：同 Isolate 内，相同字面量/参数 `const` 对象是同一实例，节省内存、加速比较。

**易错点（含对照）**  
- 易错点1：**忘记 `const` 构造要求字段 `final`**  
  - ❌ 错误
    ```dart
    class B {
      int x;                // 非 final
      const B(this.x);      // 编译错误：非 final 字段不能用于 const 构造
    }
    ```
  - ✅ 正确
    ```dart
    class B {
      final int x;
      const B(this.x);      // OK
    }
    ```
- 易错点2：**在 `factory` 中直接 new 每次创建，丢失缓存意义**  
  - ❌ 错误
    ```dart
    class Logger {
      final String name;
      Logger._(this.name);
      factory Logger(String name) {
        return Logger._(name);   // 每次都新建，完全没缓存
      }
    }
    ```
  - ✅ 正确
    ```dart
    class Logger {
      static final _pool = <String, Logger>{};
      final String name;
      Logger._(this.name);
      factory Logger(String name) =>
          _pool.putIfAbsent(name, () => Logger._(name));
    }
    ```

---

## 2. 初始化列表（Initializer List）的执行顺序是什么？
**答案要点**  
执行顺序：**初始化列表 → 调用父类构造 → 当前构造函数体**。在初始化列表中可以为 `final/late final` 赋值或给 `super` 传参，**不能使用 `this` 访问实例成员**。

**详解**  
初始化列表发生在对象完整构建之前，用于：
- 计算并赋值 **不可变字段**；
- **传参**给父类构造；
- 做 **简单约束/断言**（`: assert(x > 0)`）。

**代码示例（正确）**
```dart
class P { P(int a) { print('P'); } }

class C extends P {
  final int v;
  C(String s) : v = s.length, super(s.length) {
    print('C body');
  }
}
```

**追问与解答**  
- 为何 `final` 要在 init list 赋值？→ 确保进入构造体时已满足不可变性。  
- 能否使用 `this`？→ 不能。实例尚未完成初始化，访问会报错。

**易错点**  
- ❌ 在 init list 中访问实例成员：`C() : x = foo();` 若 `foo()` 访问 `this` 会报错。  
- ✅ 将所需值提前为局部/静态函数计算，不依赖 `this`。

---

## 3. `extends` 和 `implements` 的区别？
**答案要点**  
- `extends`：继承实现，**可复用代码**。  
- `implements`：仅承诺接口，**必须实现全部成员（含 getters/setters）**。

**详解**  
当仅需要 **API 契约**、避免耦合对方实现/状态时使用 `implements`；当需要 **代码复用** 或 **扩展已有行为** 使用 `extends`。

**代码示例**
```dart
abstract class I { void f(); int get v; }
class A { void g() {} }

class B extends A implements I {
  @override void f() {}
  @override int get v => 1;
}
```

**追问与解答**  
- 何时 `implements` 更合适？→ 第三方类型“接口化”、测试替身（fake/mock）、隔离实现细节。

**易错点**  
- ❌ 用 `implements` 却漏实现某 getter/setter。  
- ✅ 使用 IDE 快捷 `Implement interface` 一次性生成骨架。

---

## 4. 抽象类与 `@override` 的作用？
**答案要点**  
抽象类 `abstract` **不能实例化**，可包含抽象与非抽象成员；`@override` **非必须但强烈建议**，可开启 **编译期签名校验**。抽象类可以有 **构造函数**（供子类调用）。

**代码示例**
```dart
abstract class Shape {
  double area();
  const Shape();
}

class Circle extends Shape {
  final double r;
  const Circle(this.r);
  @override double area() => 3.14159 * r * r;
}
```

**追问与解答**  
- 抽象类能有构造吗？→ 能，但只能被子类的 `super` 调用。  
- 为什么写 `@override`？→ 防止父类/接口签名漂移导致静默错误。

**易错点**  
- ❌ 省略 `@override`，签名变化后不报错但逻辑失效。  
- ✅ 始终加 `@override`。

---

## 5. Mixin 与冲突优先级？`on` 限制有什么用？
**答案要点**  
- `with` 混入；**后混入覆盖前混入**。  
- `on` 用于 **约束可混入的宿主类型**，以便 Mixin 内安全使用宿主 API。  
- Dart 3 提供 `mixin class`（既可被继承也可被混入）。

**代码示例**
```dart
mixin M1 { String who() => 'M1'; }
mixin M2 { String who() => 'M2'; }

class C with M1, M2 {}   // C().who() == 'M2'（后者覆盖前者）

abstract class HasId { String get id; }
mixin Cache on HasId {
  String key() => 'K:$id';   // 依赖宿主具有 id
}
class E implements HasId { @override String get id => '1'; }
class F with Cache implements HasId { @override String get id => '2'; }
```

**追问与解答**  
- Mixin 与抽象类区别？→ Mixin 关注 **横切复用**，抽象类用于 **层级建模**。

**易错点**  
- ❌ 认为 Mixin 能有构造函数。  
- ✅ 若需要构造/可实例化，考虑 `mixin class` 或普通类 + `with`。

---

## 6. `factory` 构造的典型用途？可返回 null 吗？
**答案要点**  
典型用途：**单例/缓存、返回子类、惰性创建、失败复用**。是否能返回 `null` 取决于 **构造签名是否可空**。

**代码示例**
```dart
abstract class Storage {
  void put(String k, String v);
  factory Storage.local() => _MemStore(); // 返回子类
}

class _MemStore implements Storage {
  final _m = <String, String>{};
  @override void put(String k, String v) => _m[k] = v;
}

// 可空返回（取决于返回类型）
class Foo {
  Foo._();
  static Foo? _cached;
  factory Foo.maybe(bool ok) => ok ? (_cached ??= Foo._()) : null; // 返回类型需 Foo?
}
```

**追问与解答**  
- 何时首选 `factory`？→ 需要“**是否创建**由运行时决定”的场景（缓存、平台差异、权限校验等）。

**易错点**  
- ❌ `factory` 内部递归调用自身导致栈溢出。  
- ✅ 明确调用私有命名构造（如 `_()`) 或外部类的构造。

---

## 7. `late` 与可空类型 `T?` 的差异？
**答案要点**  
- `late`：**稍后一定会赋值**；访问前未赋值会抛 `LateInitializationError`。  
- `T?`：**允许为 null**，使用前需判空。

**代码示例**
```dart
class S {
  late final String token; // 承诺稍后会注入
  void init(String t) => token = t;
}

class S2 {
  String? token;           // 可能永远为 null
  void use() {
    if (token != null) print(token!.length);
  }
}
```

**追问与解答**  
- 何时用 `late final`？→ 必定会在使用前注入（依赖注入、昂贵计算）。  
- 何时用 `T?`？→ 值**可能长期不存在**。

**易错点**  
- ❌ 读取 `late` 字段但从未赋值。  
- ✅ 在构造或 init 流程中显式赋值。

---

## 8. Dart 的“私有”如何实现？跨文件能访问吗？
**答案要点**  
以下划线 `_` 前缀实现 **库级私有**。**同库可见，跨库不可见**（库 = 单文件或由 `library/part of` 组合的集合）。

**代码示例**
```dart
// a.dart
class A { final int _x = 0; }

// b.dart（不同库）
import 'a.dart';
void main() {
  // print(A()._x); // 编译错误：库私有
}
```

**追问与解答**  
- `part of`/`part` 的多个文件视作 **同库**，可互相访问 `_` 成员。

**易错点**  
- ❌ 不同目录的文件默认不同库，误以为能访问 `_`。  
- ✅ 用 `library mylib;` + `part`/`part of` 明确组织为同库。

---

## 9. `==`、`hashCode` 与 `identical` 的区别？
**答案要点**  
- `==` 可重载实现 **值相等**；  
- `hashCode` 必须与 `==` 一致（相等对象 hash 相等）；  
- `identical(a,b)` 判断 **引用相等**（是否同一对象）。

**代码示例**
```dart
class Point {
  final int x, y;
  const Point(this.x, this.y);
  @override bool operator ==(Object o) => o is Point && o.x == x && o.y == y;
  @override int get hashCode => Object.hash(x, y);
}

void main() {
  const a = Point(1,2), b = Point(1,2);
  print(a == b);           // true（值相等）
  print(identical(a, b));  // 可能为 true（都是 const 且同 Isolate）
}
```

**追问与解答**  
- 如何保证一致性？→ 只使用不可变字段参与相等；`hashCode` 使用 `Object.hash(...)`。

**易错点**  
- ❌ 重载 `==` 却忘记重写 `hashCode`。  
- ✅ 在 `Set`/`Map` 中测试行为。

---

## 10. 单例模式（饿汉/懒汉）怎么写？多 Isolate 有何影响？
**答案要点**  
- 饿汉：`static final` 立即创建；  
- 懒汉：`factory`/惰性字段按需创建；  
- **多 Isolate 不共享静态**，各自一份。

**代码示例**
```dart
// 饿汉
class S1 { static final S1 instance = S1._(); S1._(); }

// 懒汉 + factory
class S2 {
  static S2? _i;
  S2._();
  factory S2() => _i ??= S2._();
}
```

**追问与解答**  
- 多 Isolate 如何共享？→ 通过消息传递、外部存储（文件/DB/服务）。

**易错点**  
- ❌ 误以为静态单例跨 Isolate 共享。  
- ✅ 明确单例作用域：**进程内 Isolate 级隔离**。

---

## 11. `const` 对象是否会合并为同一实例？
**答案要点**  
同 Isolate 内，相同构造参数的 `const` 对象会 **驻留为同一实例**（canonicalization）。

**代码示例**
```dart
class P { final int x; const P(this.x); }
void main() {
  const a = P(1), b = P(1);
  print(identical(a, b)); // true
}
```

**追问与解答**  
- 跨 Isolate 呢？→ 不共享，各自有常量池。

**易错点**  
- ❌ 忘记写 `const`，构建出多份等值实例。

---

## 12. Getter/Setter 的自定义与注意点？
**答案要点**  
`get`/`set` 用于封装 **校验、懒计算、只读视图**。可只写 `getter` 实现只读。

**代码示例**
```dart
class R {
  double _v = 0;
  double get v => _v;
  set v(double x) {
    if (x < 0) throw ArgumentError('neg');
    _v = x;
  }
}
```

**追问与解答**  
- 只写 `getter` 行吗？→ 可以，成为只读属性。

**易错点**  
- ❌ 在 `set` 中对同名属性再次赋值 `v = x` 造成递归。  
- ✅ 直接赋内部字段 `_v = x`。

---

## 13. 如何重载运算符？
**答案要点**  
使用 `operator` 关键字，可重载算术/比较/索引等，保持**直觉语义**。

**代码示例**
```dart
class Vec {
  final int x, y;
  const Vec(this.x, this.y);
  Vec operator +(Vec o) => Vec(x + o.x, y + o.y);
  @override String toString() => '($x,$y)';
}
```

**追问与解答**  
- 哪些可重载？→ 文档规定的有限集合（如 `+ - * / % ~ / ~/ << >> & | ^ [] []= == < > <= >=` 等）。

**易错点**  
- ❌ 重载产生副作用修改外部状态。  
- ✅ 不可变值对象优先。

---

## 14. 如何实现不可变类？
**答案要点**  
所有字段 `final`，构造 `const`；集合需返回 **不可变视图** 或 **拷贝**。

**代码示例**
```dart
class User {
  final String id;
  final List<String> _tags;
  const User(this.id, List<String> tags) : _tags = List.unmodifiable(tags);
  List<String> get tags => _tags; // 只读
}
```

**追问与解答**  
- 如何更新？→ 提供 `copyWith` 返回新实例。

**易错点**  
- ❌ 直接返回内部可变集合引用。  
- ✅ 用 `List.unmodifiable` 或返回拷贝。

---

## 15. 浅拷贝与深拷贝如何实现？
**答案要点**  
浅拷贝复制引用；深拷贝递归复制。

**代码示例**
```dart
class A {
  final List<int> data;
  A(this.data);
  A shallow() => A(List.from(data));            // 元素是原引用
  A deep()    => A(data.map((e) => e).toList()); // 原子类型等价深拷贝
}
```

**追问与解答**  
- 复杂对象如何深拷贝？→ 手写复制/`copyWith`/序列化（注意性能与类型丢失）。

**易错点**  
- ❌ 盲目用 JSON 序列化导致类型信息丢失、性能差。

---

## 16. 如何使用 `super` 参数转发？（Dart 2.17+）
**答案要点**  
子类构造可写 `super.x` 直接把命名参数传给父类。

**代码示例**
```dart
class P { final int x; P({required this.x}); }
class C extends P {
  final int y;
  C({required super.x, required this.y});
}
```

**追问与解答**  
- 可与 init list 混用吗？→ 可以：`C({required super.x}) : y = x + 1;`（注意作用域，通常先保存到局部再计算）。

**易错点**  
- ❌ 父类没有该参数名会报错。

---

## 17. Dart 3 的 `interface class`、`base`、`sealed` 有何区别？
**答案要点**  
- `interface class`：**只能 `implements`**，不可 `extends` 继承实现；  
- `base`：限制继承者必须标注特定修饰（如 `base/final/sealed`）或同库；  
- `sealed`：**封闭层级**，子类必须在同库，配合 `switch` 穷尽检查。

**代码示例**
```dart
sealed class Shape {}
class Circle extends Shape {}
class Rect extends Shape {}

String draw(Shape s) => switch (s) {
  Circle _ => 'circle',
  Rect _   => 'rect',
};
```

**追问与解答**  
- `sealed` 跨库扩展？→ 不行，必须同库。

**易错点**  
- ❌ 忘记 `sealed` 的同库约束，`switch` 不穷尽。

---

## 18. 如何写链式调用（可变/不可变）？
**答案要点**  
- 可变链式：方法返回 `this`；  
- 不可变链式：每次返回 **新实例**（线程安全、可回溯）。

**代码示例**
```dart
// 可变
class Builder {
  int _a = 0, _b = 0;
  Builder a(int v){ _a = v; return this; }
  Builder b(int v){ _b = v; return this; }
}

// 不可变
class IBuilder {
  final int a, b;
  const IBuilder({this.a = 0, this.b = 0});
  IBuilder setA(int v) => IBuilder(a: v, b: b);
  IBuilder setB(int v) => IBuilder(a: a, b: v);
}
```

**追问与解答**  
- 选择哪个？→ 纯函数式/并发环境用不可变；性能敏感用可变但需约束副作用。

**易错点**  
- ❌ 在链式中修改外部共享对象。

---

## 19. 如何实现“线程安全”的请求合并缓存？
**答案要点**  
在 **同 Isolate** 内使用 `Map<K, Future<V>>` 与 `putIfAbsent` 合并并发请求；多 Isolate 用消息传递。

**代码示例**
```dart
class Repo {
  final _cache = <String, Future<String>>{};
  Future<String> get(String id) =>
    _cache.putIfAbsent(id, () async {
      try {
        // 模拟 IO
        await Future.delayed(Duration(milliseconds: 10));
        return 'data:$id';
      } finally {
        // 可选：成功后换成已完成的 Future，或在需要时移除
      }
    });
}
```

**追问与解答**  
- 需要淘汰？→ 维护一个 `Map<K,V>` + LRU 逻辑或使用包（面试可手写简化版）。

**易错点**  
- ❌ 以为静态 Map 跨 Isolate 共享。

---

## 20. 泛型与约束怎么写？支持多上界吗？
**答案要点**  
用 `T extends X` 限定上界；**不支持多上界**，可通过定义 **抽象上界** 聚合或在实现中做运行时断言。

**代码示例**
```dart
abstract class AddableNum implements num {}
class Box<T extends num> {
  final T v;
  Box(this.v);
  T add(T other) => (v + other) as T; // 注意：泛型数值相加需要类型约束
}
```

**追问与解答**  
- 多上界怎么处理？→ 通过抽象父类型聚合所需能力，或在方法体中 `assert`/`is` 检查并分支。

**易错点**  
- ❌ 误写 `T extends A & B`（Dart 不支持）。

---

### 面试表达模板（60 秒）
- **定义**（是什么）→ **场景**（何时用）→ **关键语法/示例** → **坑点**（错误/正确对照）。
