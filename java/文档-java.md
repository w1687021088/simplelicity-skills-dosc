# 基础点

## 数据类型

基本类型：整数型，浮点型，字符串，布尔型；

引用类型：类，数组，接口，枚举，注解，Record类；

## 类型转换

``` java
int num = 12;

double d = (double) num;

Integer num = 12;

Double d = (double) num;
System.out.println(d);
```



## 数组

容器，属于引用类型；

特点，定长，定义长度后，后续不能修改；

存储内容和 js 类似，既可以存储基础类型也还能存储引用类型；



### 存储元素

通过下标索引设置；超出长度的索引会报错；

``` java
package com.zjw.qinque;

public class Dome01HelloWord {
    public static void main(String[] args) {
        // 动态定义
        String[] array = new String[3];
				
      	array[0] = "1";
      
      	array[3] = "3"; // 报错，超出数组的长度
        
    }

}
```



### 获取元素

通过下标索引获取；超出长度的索引会报错；

``` java
package com.zjw.qinque;

public class Dome01HelloWord {
    public static void main(String[] args) {
        // 动态定义
        String[] array = new String[3];

        array[0] = "1";

        System.out.println(array[0]); // 1
        System.out.println(array[1]); // null
        System.out.println(array[2]); // 报错 Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 3 out of bounds for length 3 at com.zjw.qinque.Dome01HelloWord.main(Dome01HelloWord.java:12) 
    }
}
```



### 遍历数组

``` java
package com.zjw.qinque;

public class Dome01HelloWord {
    public static void main(String[] args) {
        // 动态定义
        String[] array = {"1", "2", "3"};
        // 遍历数组
        for (int i = 0; i < array.length; i++) {
            System.out.println(array[i]);
        }
        // 或者这么写，for each 循环 更简洁
        for (String s : array) {
            System.out.println(s);
        }
    }
}
```



### 操作数组容易出现的问题

数组索引越界异常 **ArrayIndexOutOfBoundsException**

``` java
System.out.println(array[2]); 
// 报错 Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 3 out of bounds for length 3 at com.zjw.qinque.Dome01HelloWord.main(Dome01HelloWord.java:12) 
```



空指针异常 **NullPointerException**

``` java
package com.zjw.qinque;

public class Dome01HelloWord {
    public static void main(String[] args) {
        // 动态定义
        String[] array = {"1", "2", "3"};
        array = null;

        System.out.println(array.length);
    }
}
// Exception in thread "main" java.lang.NullPointerException: Cannot read the array length because "array" is null at com.zjw.qinque.Dome01HelloWord.main(Dome01HelloWord.java:9)
```



### 数组扩容

本质通过一个新数组然后将旧数组按索引赋值；

```java
package com.zjw.qinque;


public class Dome01HelloWord {
    public static void main(String[] args) {
        int[] arr = {1, 2, 3};
        int[] nums = new int[5];
        for (int i = 0; i < nums.length; i++) {
            nums[i] = arr[i];
        }

        System.out.println(nums[0]);
    }
}
```



### 数组工具类System

#### arraycopy

复制数组

``` java
package com.zjw.qinque;


public class Dome01HelloWord {
    public static void main(String[] args) {
        int[] arr1 = {1, 2, 3, 4};
        int[] arr2 = new int[10];
        
        System.arraycopy(arr1, 0, arr2, 0, arr1.length);

        for (int i : arr2) {
            System.out.println(i);
        }
        
    }
}
```



#### Arrays.toString

打印数组

``` java
package com.zjw.qinque;


import java.util.Arrays;

public class Dome01HelloWord {
    public static void main(String[] args) {
        int[] arr1 = {1, 2, 3, 4};

        System.out.println(Arrays.toString(arr1));

    }
}
```



### sort

排序

``` java
package com.zjw.qinque;

import java.util.Arrays;

public class Dome01HelloWord {
    public static void main(String[] args) {
        Integer[] arr1 = {1, 5, 2, 3, 4};

        System.out.println(Arrays.toString(arr1));
        Arrays.sort(arr1, (a, b) -> a - b);
      	// Arrays.sort(arr1, Comparator.comparing(i -> i)); // 对数组进行排序, 升序
        // Arrays.sort(arr1, Comparator.comparing(Integer::valueOf)); // 对数组进行排序, 升序
        // Arrays.sort(arr1, Comparator.comparing((Integer i) -> i).reversed()); // 对数组进行排序, 降序
        // Arrays.sort(arr1, Comparator.naturalOrder()); // 对数组进行排序, 升序
        // Arrays.sort(arr1, Comparator.reverseOrder()); // 对数组进行排序, 降序
        System.out.println(Arrays.toString(arr1));
    }
}
```



#### binarySearch

查找

``` java
package com.zjw.qinque;

import java.util.Arrays;

public class Dome01HelloWord {
    public static void main(String[] args) {
        int[] arr1 = {1, 6, 2, 3, 4, 5, 99, 10};

        System.out.println(Arrays.toString(arr1));
        Arrays.sort(arr1); // 要求必须先升序
        int index = Arrays.binarySearch(arr1, 6);
        System.out.println(index);

    }
}
```



#### copyOf

数组扩容

``` java
package com.zjw.qinque;

import java.util.Arrays;

public class Dome01HelloWord {
    public static void main(String[] args) {
        int[] arr1 = {1, 6, 2, 3, 4, 5, 99, 10};

       	int[] newArr = Arrays.copyOf(arr1, arr1.length + 5);
    }
}
```



## 代码块

代码执行区域

### 构造代码块

优先于构造方法执行，而且每次 new 操作，构造代码块都会执行；

``` java
public class Animal {
    private String name;

    {
        System.out.println("实例初始化块");
    }
}
```



### 静态代码块

优先于**构造代码块**和**构造方法**执行，只执行一次；

使用场景：如果有些字段或者数据只需要在初始化执行一次，这么数据或者运行逻辑可以静态代码块中；

``` java
public class Animal {
    private String name;

    static {
        System.out.println("静态代码块执行，优先于构造方法");
    }
}

```





# 修饰符

在 java 中有四种权限修饰符，**默认**、**public**、**private** 和 **protected**；

## 权限

权限使用可以是对象、字段和方法等受限使用；



### 默认

**不写任何访问修饰符**，含义是：**只有同一个包里的类能访问**。

``` java
package com.a;

public class Animal {
    String name;   // 默认，仅 com.a 包内能访问
}

// 同包
package com.a;

public class Dog {
    public void test() {
        Animal a = new Animal();
        a.name = "旺财";   // ✅ 同包，能访问
    }
}

// 不同包
package com.b;
import com.a.Animal;

public class Cat {
    public void test() {
        Animal a = new Animal();
        a.name = "咪咪";   // ❌ 不同包，访问不了
    }
}
```



### public 

`public` 字段**把内部数据完全暴露**，谁都能访问或者修改；

```java
public class Animal {
    public String name; // 定义 成员变量
}
```

设置默认初始化

```java
public class Animal {
    public String name = "Animal"; // 定义 成员变量
}

// 测试类
Animal animal = new Animal();
 
System.out.println(animal.name); // "Animal"

animal.name = "Animal01"
  
System.out.println(animal.name); // "Animal01"
```

谁都能改，容易出问题。所以实际项目里字段通常写 `private`，通过 **getter**/**setter** 控制访问。



### private 

只有本类内部能访问，别的类都不行，子类也不行。

```java
public class Animal {
    private String name; // 定义 成员变量
}

// 或者设置默认值
public class Animal {
    private String name = "Animal"; // 定义 成员变量
}

// 测试类
System.out.println(animal.name); // ❌，报错

animal.name = "Animal01" // ❌，报错


// 子类
public class Cat extends Animal{
    public void getAnimalName() {
        System.out.println(this.name); // ❌，报错
    }
}
```



### protected

同包的其他类能访问，不同包的子类也能访问。

```java
package com.a;

public class Animal {
    protected String name;   // 同包能访问，子类也能
}

// 同个包，别的类
package com.a;

public class Dog {
    public void test() {
        Animal a = new Animal();
        a.name = "旺财";     // ✅ 同包，能访问
    }
}

// 不同包，但是子类
package com.b;
import com.a.Animal;

public class Cat extends Animal {
    public void test() {
        this.name = "咪咪";  // ✅ 不同包，但是子类，能访问
    }
}
```



## 其他关键字



### static 静态

属于类本身，不属于某个对象，所有对象共享同一份。

```java
public static int a = 1;      // 所有类都能访问
protected static int b = 2;   // 同包 + 子类
static int c = 3;             // 默认，仅同包
private static int d = 4;     // 仅本类
```

访问

```java
public class Animal {
    public String name;            // 实例字段：每个对象各有一份
    public static int count = 0;   // static 字段：所有对象共享一份

    public Animal(String name) {
        this.name = name;
        count++;                   // 每 new 一个对象，count 加 1
    }
}

// 测试类
Animal a = new Animal("旺财");
Animal b = new Animal("咪咪");

System.out.println(Animal.count);   // 2，用类名访问
System.out.println(a.count);        // 2，用对象访问也行，但不推荐
```

在实例方法中访问当前类的静态方法/静态字段，需要直接通过类名访问

``` java
public class Animal {
    public static int count = 0;

		public void method() {
      	System.out.println(Animal.count); // 类名访问
		}
}
```



**静态方法：**加了 `static` 的方法，属于类，不需要对象就能调。

```java
public class Animal {
    public static void speak() {
        System.out.println("叫");
    }
}
```

**调用**：直接用 `类名.方法()`，不需要 `new`。

```java
Animal.speak();   // ✅ 类名直接调
```

静态方法就是“**类自己的方法**”，不用 **new** 对象就能调，但也**碰不到实例字段**。



**其他的修饰符**

```java
protected static void b() {} // 同包和子类可以访问
private static void c() {} // 当前类才能访问
```



### final 常量

能用在三个地方：**变量、方法、类**，含义各不同。与 ts 定义 **const** 常量意思差不多；



#### final类

**不能被继承**

```java
public final class String {}

public class MyString extends String {}   // ❌ 编译错误，final 类不能继承
```

JDK 里 `String`、`Integer` 都是 `final` 类。



#### final字段

**值不能改**，初始化必须赋值。

```java
public class Demo {
    final int a = 1; // 可以加权限修饰符
  	public Demo () {
       // this.a = 2;   // ❌ 编译错误，final 字段不能重新赋值
    }
}
```

**引用类型：引用不能换，但对象内容能改。**

```java
final List<String> list = new ArrayList<>();
list.add("a");              // ✅ 对象内容能改
// list = new ArrayList<>(); // ❌ 引用不能换
```



#### final方法

**不能被子类重写**

```java
public class Animal {
    public final void breathe() {}
}

public class Dog extends Animal {
    @Override
    public void breathe() {}   // ❌ 编译错误，final 方法不能重写
}
```

**能正常调用，只是子类不能改它的实现。**



#### final局部变量

与 **final** 字段一致；

**1. Java `final` 能延迟初始化，TS `const` 必须声明时给值**

```typescript
const a;      // ❌ TS 不允许，必须立即赋值
const a = 1;  // ✅
final int a;  // ✅ 合法，构造方法里再赋值
public Demo() {
    a = 1;
}
```



#### **注意事项**

**1. `final` 和 `abstract` 不能一起用**

```java
final abstract class A {}     // ❌ 一个不让继承，一个要继承
final abstract void f();      // ❌ 一个不让重写，一个必须重写
```



**2. `final` 字段必须初始化**

```java
public class Demo {
    final int a;   // 没初始值

    public Demo() {
        a = 1;     // ✅ 构造方法里初始化也可以
    }
}
```

要么声明时给值，要么构造方法里给值，否则编译报错。



**3. `final` 引用 ≠ 对象不可变**

```java
final int[] arr = {1, 2, 3};
arr[0] = 99;      // ✅ 能改数组内容
// arr = new int[5]; // ❌ 不能换引用
```



#### **常见组合**

```java
public static final String VERSION = "1.0";   // 常量，最常用
private final int id;                          // 对象创建后不能改
```



### abstract 抽象



### synchronized 同步



# 面向对象

面向对象是 java 的核心编程思想，现实中的作用就是减少重复性代码，比如有很多功能第三方实现好了，直接找来这个对象，然后直接调用就行；

当一个类中想使用别的类实现好的功能，就需要使用面向对象思想；

面向对象是一个大的编程思想，具体的目的是减少代码量；

通过封装、继承、多态三个具体的方面；



## 类

java 中有三种类，**测试类**、**逻辑类**和**实体类**；



### 实体类

一类事物的抽象表示形式；类包含两种抽象形式，属性和行为，属性指的是事物具体，行为表示能做什么；



#### 属性

1. **定义位置**

   ``` java
   public class Animal {
   		public String name = "动物";
   }
   ```

   

2. **作用范围**

   ``` java
   作用于整个类中
   ```

   

3. **定义格式**

   ``` java
   // 默认值
   修饰符 数据类型 字段名;
   
   // 初始化赋值
   修饰符 数据类型 字段名 = 值;
   ```

   

4. **默认值**

   ``` java
   整数 int 默认值 0；
   小数 double 默认值 0.0;
   布尔值 boolean  默认值 false;
   引用类型 默认值 null；
   ```

   

#### 方法

1. **有参数与无参数**

   ``` java
   public class Dog {
     	// 无参数写法
       public void test() {
       }
   }
   
   public class Dog {
     	// 有参数写法
       public void test(String s) {
       }
       // 多参数写法
       public void test(String s, int num) {
       }
   }

2. **重载**

   ``` java
   public class Dog {
     	// 形参是整数
       public void test(int num) {
       }
     	// 形参是字符串
       public void test(String num) {
       }
       // 或者无参
       public int test() {
           return 1;
       }
   }
   ```

3. **可变参数**

   可变参数，类型就是**数组**；如果有两个重载方法，一个**接收具体类型**，一个接收可变参数，那么**接收具体类型**优先级最高；

   ``` java
   public class Dome01HelloWord {
       public static void main(String[] args) {
           System.out.println(sum(10, 20));
       }
       public static double sum(double... args) {
           double sum = 0;
           for (double i : args) {
               sum += i;
           }
           return sum;
       }
     	public static double sum(Objec... args) { // 可以接受任何类型， null 可能会引发空指针，千万不要直接给可变参数传 null。
   }
   ```

   

#### this

代表当前对象本身，哪个对象调用了，this 就执行哪个对象；

``` java
public class Animal {
    // 隐藏细节
    private String name;

    // 获取名称
    public String getName() {
        System.out.println(this); // this = com.zjw.a.Animal@1540e19d
        return name;
    }
}
```



#### 构造方法

构造方法用于**初始化对象**是需要执行的一些特定逻辑；

构造方法没有**方法值**，连 **void** 都没有，并且每次对象创建的过程（**new** 操作）都会执行；

构造方法分为**有参构造**与**无参构造**；

``` java
public class Animal {
    private String name;
    
    // 有参构造方法
    public Animal(String name) {
        this.name = name;
    }
    // 无参构造方法
    public Animal() {
    }
}
// 测试类
new Animal(); 
// 或者
new Animal("小狗"); 
```



### 对象

一类事物的具体表现；

``` java
// 访问对象字段
对象.字段名称
  
// 访问对象方法
对象.方法名();
```

#### new

new 操作符用于实现类转化对象的过程；

``` java
对象类型 对象变量名 = new 类名();
```

#### 匿名对象

``` java
不直接赋值变量名，直接使用

new 类名().方法名();

new 类名().字段名；
```



### 面向对象-封装

面向对象三个特征之一：封装；

**概述**

隐藏细节，对外提供公共的接口（让外界通过这个公共接口间接使用封装起来的细节）；

通过公共的接口使用隐藏起来的细节，其实对于细节外部无需过多的关注，只关注工具公共的接口就能让隐藏起来的细节运行，至于细节怎么实现，外部可以不用关注；

**体现**

讲一段代码放到一个方法中，有一个代表性的关键字 **private**，被 **private**修饰过的字段或者方法只能在本类中使用，这个代表了细节不想被外部操作或者关注；

**细节**

用 **private**修饰过的隐藏细节，需要提供公共接口，让外界可以通过这个公共的接口使用细节；

``` java
public class Animal {
    // 隐藏细节
    private String name;

    // 获取名称
    public String getName() {
        return name;
    }

    // 设置名称
    public void setName(String name) {
        this.name = name;
    }
}
```



### 面向对象-继承

多个类中有相同的成员，就定义一个父类，将相同的成员抽到父类中，子类直接继承父类；



**注意：**

1. 子类可以继承父类的**成员**，但是不能直接使用**私有**的成员；
2. 子类不能继承父类的**构造方法**；
3. **静态方法**可以继承，但是不能被重写；



**写法**

``` java
public 子类 extends 父类 {}
```



**构造方法不能被继承**

子类不会继承父类的构造方法，但 `new` 子类时**一定会先调父类构造方法**。

```java
class Animal {
    public Animal(String name) {} // 父类有构造方法
}

class Dog extends Animal {
    public Dog(String name) {
        super(name);   // ✅ 必须手动调父类有参构造
    }
}
```



父类**没有无参构造**时，子类必须显式 `super(...)`，否则编译报错。

```java
class Animal {
    public Animal() {}
}


// 子类
class Dog extends Animal {
    public Dog(String name) {
        super();   // ✅ 子类必须显式
    }
}
```

**super**

代表父类引用，用来调用父类的成员变量，以及父类的方法；

```java
class Animal {
  	public String variety
    public void show() {}
}

class Dog extends Animal {
    public void getVariety {
      	super.variety; // 访问父类的字段
       	super.show(); // 访问父类的实例方法
    }
}
```

**private 成员继承不了**

```java
class Animal {
    private String name;   // 子类不能直接访问
}

class Dog extends Animal {
    void test() {
        System.out.println(name);   // ❌ 编译错误
    }
}
```

**默认访问级别跨包继承不了**

```java
// 包 com.a
class Animal {
    void speak() {}   // 默认，仅同包
}

// 包 com.b
class Dog extends Animal {
    void test() {
        speak();   // ❌ 不同包，继承不了默认方法
    }
}
```

同包能继承，跨包不行。`public` 和 `protected` 跨包可以继承。



**重写方法有规则**

- 方法名、参数必须一样；
- 返回值可以更具体（子类类型）；
- 访问级别**只能变大不能变小**（`protected` 可以重写成 `public`，反过来不行）；
- `final` 方法不能重写；
- `static` 方法只能隐藏，不能重写；

```java
class Animal {
    public Animal get() { return this; }
    protected void run() {}
}

class Dog extends Animal {
    @Override
    public Dog get() { return this; }   // ✅ 返回值可以更具体（协变返回）

    @Override
    public void run() {}                // ✅ 访问级别可以变大，不能变小
}
```



**final 类不能继承**

```java
final class String {}     // String 是 final，不能被继承
class MyString extends String {}   // ❌ 编译错误
```



**父类构造方法里别调可重写方法**

```java
class Parent {
    public Parent() {
        init();   // ⚠️ 危险：子类字段还没初始化
    }
    protected void init() {}
}
```

父类构造执行时，子类字段还是默认值，`init()` 被重写后访问子类字段会拿到 `null` 或 `0`。



### 面向对象-多态

一种事物有不同的形态；



**条件**

1. 必须有子类继承父类（或者接口抽象 和实现类）的关系；

2. 子类实现父类（或者接口抽象 和实现类）必须有重写的方法；

3. 父类引用执行子类对象；

   ```java
    Fu fu = new Zi();
   ```



**用法**

本质就是父类引用子类，以及子类重写方法；

```java
// 接口 或者父类，或者抽象类
public interface USB {
    void open();
    void close();
}

// 子类 Mouse
public class Mouse implements USB {
    public void open() {
        System.out.println("鼠标已打开");
    }

    public void close() {
        System.out.println("鼠标已关闭");
    }
}

// 子类 KeyBord
public class KeyBord implements USB {
    public void open() {
        System.out.println("键盘已打开");
    }

    public void close() {
        System.out.println("键盘已关闭");
    }
}



// 测试类
public class Test01 {
    public static void main(String[] args) {
        USB usb = new Mouse();
        usb.open();
        usb.close();

        USB usb2 = new KeyBord();
        usb2.open();
        usb2.close();
    }
}
```



**优势**

拓展性强，比如作为参数入参的时候；

```java
// 测试类
public class Test01 {
    public static void main(String[] args) {
        USB usb = new Mouse();
        method(usb);

        USB usb2 = new KeyBord();
        method(usb2);
    }
  	public static void method(USB usb) {}; // 基于 java 的特性没有联合声明的语法，一个方法需要有不同的参数只能写多个重写，基于此，多态的写法符合方法入参的标准；
}
```

其实换算到 TS 的逻辑上也差不多

```typescript
interface USB {
  open(): void;
  close(): void;  
}

const mouse: USB = {
  open(): void {
    console.log("Mouse open");
  },
  close(): void {
    console.log("Mouse close");
  },
};

const keyBord: USB = {
  open(): void {
    console.log("KeyBord open");
  },
  close(): void {
    console.log("KeyBord close");
  },
};

// 入参调用
const method = (usb: USB) => {
  usb.open();
  usb.close();
};
```



**劣势**

不能使用子类的成员；不过可以通过转型的方式使用；



**转型**

将父类类型转成子类类型；

```java
// 接口 或者父类，或者抽象类
public interface USB {
    public void open();
    public void close();
}

// 子类 Mouse
public class Mouse implements USB {
    @Override
    public void open() {
        System.out.println("鼠标已打开");
    }
    @Override
    public void close() {
        System.out.println("鼠标已关闭");
    }
  	// 子类本身拥有的方法
  	public void childMethod() {
      System.out.println("子类本身拥有的方法");
    }
}

// 测试类
public class Test01 {
    public static void main(String[] args) {
        USB usb = new Mouse();
        method(usb);
    }
    public static void method(USB usb) {
        if (usb instanceof Mouse mouse) {
            mouse.open();
            mouse.close();
          	mouse.childMethod();
        }
    }
}
```

**能通过接口/父类解决，就不要用 `instanceof` + 强转。** `instanceof` 是“类型分支”，每加一个子类都要改代码，违反开闭原则。

转型需要用 **instanceof**做类型收窄的安全处理；



## 抽象类

抽象是一种“代码设计理念”，可以将抽象类看作是一类事物的“标准”，只要是抽象类中，都必须遵守抽象类的规范，拥有抽象类标准的功能，拥有的标准就是子类必须重写；



1. 字段、构造方法、普通方法、静态方法、内部类……普通类能写的，抽象类都能写。

   ```java
   public abstract class Animal { }
   ```

2. **构造方法不能写抽象**

   ```java
   public abstract Animal();    // ❌ 构造方法不能 abstract
   ```

3. **字段不能写抽象**

   ```java
   public abstract String name; // ❌ 字段不能 abstract
   ```

4. **抽象类不能 new 对象；**

   ```java
   new Animal(); // ❌ 报错
   ```

5. **子类要么实现所有抽象方法，要么自己也是抽象类**；

   ```java
   // 抽象类
   public abstract class ChouXiang {
       // 父类自己的属性成员
     	public String name;
     	// 抽象方法
       public abstract void eat();
   
       public abstract void sleep();
     
     	// 父类自己的方法，可以被继承
       public void run() {
         System.out.println("running");
     	}
   }
   
   // 子
   public class Cat extends ChouXiang {
       // 重写抽象方法
       public void eat() {
           System.out.println("猫吃鱼");
       }
       // 重写抽象方法
       public void sleep() {
           System.out.println("猫睡懒觉");
       }
       // 子类自己的方法
       public void catchMouse() {
         System.out.println("猫捉老鼠");
     	}
   }
   ```

6. **单继承**，一个类只能继承一个抽象类;

   ```java
   // 抽象类
   public abstract class Animal { }
   
   // 实现类
   public class Cat extends Animal {}
   ```



**注意**

1. **`abstract` 不能和 `final` 一起用（类层面）**
2. **子类必须实现所有抽象方法**
3. **抽象类可以没有抽象方法，但没意义**
4. **构造方法不能是 `abstract`**
5. **字段不能是 `abstract`**
6. **抽象类不能和 `new` 一起用**
7. **抽象类的构造方法里别调可重写方法**



## 内部类

当一个事物的内部，还有一个部分需要完整的结构进行描述，而这个内部的完整结构又是外部事物提供服务，那么整个内部的完整结构最好使用内部类；

**什么使用使用** 当一个类的内部成员需要用属性和行为描述时，就可以使用内部类；



### 静态成员内部类

直接定义内部类的时候加上 **static**关键字

```java
class AClass {
  static class BClass {}
}

// 调用
AClass.BClass b = new AClass.BClass();

b.方法(); // 调用
```



#### 非静态成员内部类（基本不用）

```java
class AClass {
  class BClass {}
}

// 调用
AClass.BClass b = new AClass().new BClass();

b.方法(); // 调用
```



### 内部类的成员变量

```java
class AClass {
  public String name = "1";
  
  class BClass {
    public String name = "2";
    
    public void test() {
      String name = "3";
      
      System.out.println(name);  // "3"
      
      System.out.println(this.name);  // "2"
      
       System.out.println(AClass.name);  // "1" 
    }
  }
}
```

遵守调用栈逻辑，一层一层往上；

傻逼写法，任何有实质意义的编程思路都不会这么写；



### 局部内部类

```java
public class AClass {
    public void test() {
        // 局部内部类
        class BClass {
            public void jump() {
                System.out.println("BClass jump");
            }
        }
      	new BClass().jump();
    }
}
```



### 有名内部类

```java
public class AClass {
    public static void main(String[] args) {
        
    }
  	public static void method() {
        class Mouse implements USB {
         		@Override
            public void open() {
                System.out.println("open");
            }
        }
        USB usb = new Mouse();
      
      	usb.open();
    }
}
```



### 匿名内部类（常用）

```java
// 接口
public interface USB {
    public void open();
    public void close();
}

// 测试类
public class Test01 {
    public static void main(String[] args) {
        USB usb = getAnonymousClass();
        usb.open();
    }

    public static USB getAnonymousClass() {
        return new USB() { // new 后面必须是接口名USB，jvm 虚拟机会编一个内部类名
            @Override
            public void open() {
                System.out.println("open");
            }
        };
    }
}
```



**匿名内部类作为参数**

```java
// 匿名内部类作为参数
public class Test01 {
    public static void main(String[] args) {
        method(
          new USB() {
              @Override
              public void open() {
                  System.out.println("open");
              }
					}
        );
      	// 或者 lamdba
      	method(() -> System.out.println("open")); 
        
    }
  	public static void method(USB usb) {
      	usb.open();
    }
}
```



**匿名内部类作为返回值**

```java
public static USB getAnonymousClass() {
    return new USB() { // new 后面必须是接口名USB，jvm 虚拟机会编一个内部类名
        @Override
        public void open() {
            System.out.println("open");
        }
    };
}
```



## Lamdba表达式

**使用要求：**必须是函数式接口做方法参数传递或者返回值返回；

**函数式接口：**必须有且只有一个抽象方法的接口；

**快速知道接口是不是函数式接口：** 看注解是否是 **@FunctionalInterface**；

``` java
@FunctionalInterface
public interface Runnable {
    /**
     * When an object implementing interface {@code Runnable} is used
     * to create a thread, starting the thread causes the object's
     * {@code run} method to be called in that separately executing
     * thread.
     * <p>
     * The general contract of the method {@code run} is that it may
     * take any action whatsoever.
     *
     * @see     java.lang.Thread#run()
     */
    public abstract void run();
}
```



**函数式接口示例：**

``` java
// 函数式接口
@FunctionalInterface // 不写也没问题，只不过是业内的默契，写了给别人一眼就能知道是个“函数式接口”
public interface USB  {
    void open(String message);
}

// 测试类
public class Dome {
    public static void main(String[] args) {
        method01(new USB() {
            @Override
            public void open(String message) {
                System.out.println("打开USB设备...message: " + message);
            }
        });
    }

    public static void method01(USB usb) {
        usb.open("打开USB设备");
    }
}

```

改为 lambda 写法：

``` java
public class Dome {
    public static void main(String[] args) {
        method01((message) -> System.out.println("打开USB设备...message: " + message));
        method02().open("打开USB设备");
    }

    public static void method01(USB usb) {
        usb.open("打开USB设备");
    }
    public static USB method02() {
        return (message) -> System.out.println("打开USB设备...message: " + message);
    }
}
```

**Java 的 Lambda 不是“函数”，它是一个“快速创建只有一个方法的接口实例”的偷懒语法。**



**总结：**

Lambda函数式在 java 里面就是一个接口实现类的**对象**，这个接口只有一个抽象方法用来被重写，为了简化这种 new 创建对象的创建过程官方给了一个语法糖的写法；本质还是实现类那一套；



### Supplier-供给者(() -> T)

`Supplier<T>` 是 Java 官方内置的四大核心函数式接口之一。它的名字叫“供给者”，你可以把它理解为**“数据提供者”或“无参工厂”**。

`Supplier` 最大的魔力在于**“延迟执行”（Lazy Evaluation）**。你把代码（或者说逻辑）交给了它，但只有当你真正调用 `.get()` 的那一刻，代码才会执行。

``` java
import java.util.function.Supplier;

public class Dome {
    public static void main(String[] args) {
        Supplier<String> supplier = method01();
        System.out.println(supplier.get());
    
        Supplier<String> supplier1 = method02();
        System.out.println(supplier1.get());
    }

    public static Supplier<String> method01() {
        return () -> "我是Supplier";
    }

    public static Supplier<String> method02() {
        return new Supplier<String>() {
            @Override
            public String get() {
                return "我是Supplier";
            }
        };
    }
}
```



### Consumer-消费者((T) -> void)

`Consumer<T>` 是 Java 官方四大核心函数式接口之一。它的名字叫“消费者”，你可以把它理解为**“数据的处理终端”**。

一句话总结它的特点：**接收一个参数，但没有任何返回值。**（数据被它“消费”掉了，所以有进无出）。

用 TS/JS 的视角来看，它对应的就是 `(x: T) => void`。

``` java
public class Dome {
    public static void main(String[] args) {
        Consumer<String> stringConsumer = method02();
        stringConsumer.accept("hello world");
        method01().accept("hello world");
    }

    public static Consumer<String> method01() {
        return (String s) -> {
            System.out.println(s);
        };
    }

    public static Consumer<String> method02() {
        return new Consumer<String>() {
            @Override
            public void accept(String s) {
                System.out.println(s);
            }
        };
    }
}
```

**用处极大！日常开发中，只要你的逻辑是“拿到一个数据，然后对它做点什么（打印、存入数据库、发短信、修改属性）”，但不关心返回值，就一定会用到 `Consumer`。**

#### andThen 链式

``` java
public static void main(String[] args) {
    Consumer<String> step1 = stepFunc("第一步：保存到数据库 ");
    Consumer<String> step2 = stepFunc("第二步：发送通知短信 ");

    // 把两个动作连起来
    Consumer<String> pipeline = step1.andThen(step2);

    // 执行
    pipeline.accept("123456");

    // 第一步：保存到数据库 123456
    // 第二步：发送通知短信 123456
}

public static Consumer<String> stepFunc(String message) {
    return (orderId) -> System.out.println(message + orderId);
}
```



### Function-转换((T) -> R)

**接收一个参数（T），把它加工处理后，返回一个结果（R）。**（有进有出，且**类型可以不一样**）。

用 TS/JS 的视角来看，它对应的就是 `(x: T) => R`。

``` java
public class Dome {
    public static void main(String[] args) {
        method01(new Function<Integer, String>() {
            @Override
            public String apply(Integer integer) {
                System.out.println(integer);
                return "";
            }
        }, 12);

        method01((num) -> {
            return "";
        }, 12);

        Function<Integer, String> integerStringFunction = method02();
        System.out.println(integerStringFunction.apply(12));
    }

    public static void method01(Function<Integer, String> function, Integer num) {
        function.apply(num);
    }

    public static Function<Integer, String> method02() {
        return (num) -> num + "";
    }
}

```

#### andThen链式转换

``` java
Function<Integer, Integer> f = (num) -> num * 2;
Function<Integer, Integer> g = (num) -> num + 100;
// 从左开始，先执行 f, 然后执行结果作为 g 的参数；
System.out.println(f.andThen(g).apply(10));
```

#### compose

``` java
  Function<Integer, Integer> f =  (num) -> num * 2;
  Function<Integer, Integer> g = (num) -> num + 10;
  // 从右开始，先执行 g，然后将 g 的执行接口作为 f 的参数；
  System.out.println(f.compose(g).apply(10));

// TS 的 compose 也是从右往左执行
const compose = (f, g) => x => f(g(x));
```



### Predicate-判断((T) -> boolean)

**接收一个参数，经过判断后，返回一个布尔值（true / false）。**（有进，但出来的必须是 `boolean`）。

用 TS/JS 的视角来看，它对应的就是 `(x: T) => boolean`。

`Predicate` 最强大的地方，是它像“逻辑门”一样，可以把多个条件像搭积木一样拼起来。

假设我们有两个条件：

```java
Predicate<Integer> isAdult = age -> age >= 18;
Predicate<Integer> isYoung = age -> age <= 30;
```

**① `and`（并且）：相当于逻辑 `&&`**

```java
// 大于等于18，并且小于等于30
Predicate<Integer> isYouth = isAdult.and(isYoung);
System.out.println(isYouth.test(25)); // true
System.out.println(isYouth.test(40)); // false
```

**② `or`（或者）：相当于逻辑 `||`**

```java
Predicate<Integer> isSpecial = age -> age < 0;
// 小于0，或者大于等于18
Predicate<Integer> isAdultOrInvalid = isSpecial.or(isAdult);
System.out.println(isAdultOrInvalid.test(-5)); // true
```

**③ `negate`（取反）：相当于逻辑 `!`**

```java
// 不是成年人
Predicate<Integer> isChild = isAdult.negate();
System.out.println(isChild.test(10)); // true
```

**④ `isEqual`（静态方法）：判断两个对象是否相等**

```java
// 相当于 str.equals("admin")
Predicate<String> isAdmin = Predicate.isEqual("admin");
System.out.println(isAdmin.test("admin")); // true
```

*(注：实际开发中，判断相等直接用 `Objects.equals(a, b)` 就行了，这个静态方法相对少用。)*



**总结**

| 接口名             | 中文名        | 入参       | 返回值           | TS 对照              | 核心方法     | 典型应用                      |
| :----------------- | :------------ | :--------- | :--------------- | :------------------- | :----------- | :---------------------------- |
| `Supplier<T>`      | 供给者        | 无         | 有 (T)           | `() => T`            | `get()`      | 延迟加载、工厂                |
| `Consumer<T>`      | 消费者        | 有 (T)     | 无               | `(T) => void`        | `accept()`   | 遍历、打印、发通知            |
| `Function<T,R>`    | 转换器        | 有 (T)     | 有 (R)           | `(T) => R`           | `apply()`    | 对象类型转换、解析            |
| **`Predicate<T>`** | **断言/判断** | **有 (T)** | **有 (boolean)** | **`(T) => boolean`** | **`test()`** | **过滤 (`filter`)、条件校验** |



### 方法引用

要求苛刻

``` java
@Test
public void test03Consumer() {
    Stream<String> names = Stream.of("张三", "李四", "王五");

    names.forEach(new Consumer<String>() {
        /**
         * accept 方法是重写，而且有一个 String 的参数；
         * println方法在 accept 方法里面，它是一个有 String 类型参数的而且和 Consumer 要求一样没有返回值的方法。
         * 那么就是可以在 accept 方法中引用 println 方法了。
         * */
        @Override
        public void accept(String s) {
            System.out.println(s);
        }
    });

    // 下面是方法引用写法, 很苛刻要求参数和返回值一样（类型一致），而且吧，不直观；
    Stream<String> names1 = Stream.of("张三", "李四", "王五");
    names1.forEach(System.out::println);
}

public void testMethod(Supplier<String> supplier) {
    System.out.println(supplier.get());
}

@Test
public void test04Supplier() {
    Supplier<String> supplier = new Supplier<>() {
        /**
         * get 方法是重写，没有参数，有返回值；
         * trim 方法在 get 方法里面，它是一个没有参数，有返回值的方法。
         * 那么就是可以在 get 方法中引用 trim 方法了。
         *
         */
        @Override
        public String get() {
            return "abc".trim();
        }
    };

    testMethod(supplier);
    //  方法引用写法，lambda 表达式写法，更直观
    testMethod(() -> "abc".trim());
    //  方法引用写法
    testMethod("abc"::trim);

}
public void test05Function() {
    ArrayList<String> names = new ArrayList<>(List.of("张三", "李四", "王五"));

    // Stream<NameObj> nameObjStream = names.stream().map(s -> new NameObj(s));
    // 相当于
    System.out.println(names.stream().map(NameObj::new).toList());
}
```



### 引用构造

``` java
  public void test05() {
      Stream<String> names = Stream.of("张三", "李四", "王五");
      // 构造引用
      // List<Person> list = names.map(Person::new).toList();

      // 解构方法
      List<Person> list = names.map(new Function<String, Person>() {
          @Override
          public Person apply(String s) {
              return new Person(s);
          }
      }).toList();

      list.forEach((person) -> System.out.println(person.getName()));
  }
```





### 核心心法：

**`::` 左边代表“谁”（对象/类），右边代表“干啥”（方法/构造）。**
**把 Lambda 的参数，直接按规矩塞进去就行。**



### 四大形态速记（按恶心程度排序）

**1. 对象::实例方法（最常见，最顺眼）**

- **代表**：`System.out::println`
- **公式**：`(参数) -> 对象.方法(参数)`
- **人话**：参数全喂给这个对象的方法。
- **例**：`names.forEach(System.out::println)` 就是 `names.forEach(name -> System.out.println(name))`

**2. 类名::new（构造引用，极香）**

- **代表**：`Person::new`
- **公式**：`(参数) -> new 类名(参数)`
- **人话**：参数全塞进构造器里造对象。
- **例**：`map(Person::new)` 就是 `map(s -> new Person(s))`

**3. 类名::静态方法（顺手）**

- **代表**：`Integer::parseInt`
- **公式**：`(参数) -> 类名.静态方法(参数)`
- **人话**：参数全喂给这个类的静态方法。
- **例**：`map(Integer::parseInt)` 就是 `map(s -> Integer.parseInt(s))`

**4. 类名::实例方法（最恶心，最难懂）** ⚠️

- **代表**：`String::length`
- **公式**：`(对象, 参数) -> 对象.方法(参数)`
- **人话**：**第一个参数当“祖宗”（调用者），后面的参数当“小兵”（入参）。**
- **例**：`map(String::length)` 就是 `s -> s.length()`（把 String 当祖宗，调用它的 length）
- **再例**：`sorted(String::compareTo)` 就是 `(s1, s2) -> s1.compareTo(s2)`（把 s1 当祖宗，把 s2 当小兵传进去）



## 接口

接口就是一种标准和规范，

```java
public interface 接口名称 {}
```



接口不能通过 new 创建对象；

```java
new Usb(); // ❌不能 new， Usb是一个接口， new 操作会报错
```



**实现类**继承接口

```java
// 接口
public interface Usb {}


// 实现类
public class Mouse implements Usb {}
```



**定义接口**

```java
// 接口
public interface Usb {
    public abstract void open(); // 不写 public abstract  也可以
    public abstract void close();
}
```

实现类实现，必须实现接口的所有方法；

```java
// 接口
public interface Usb {
    public abstract void open(); // 不写 public abstract  也可以
    public abstract void close();
}

// 实现类
public class Mouse implements Usb {
    @Override
    public void open() { // 重写接口的方法，必须重写，否则报错；
      System.out.println("Mouse open");
    }

    @Override
    public void close() { // 重写接口的方法，必须重写，否则报错；
      System.out.println("Mouse close");
    }
}

// 测试类
// 测试类调用
public static void main(String[] args) {
    Mouse mouse = new Mouse(); // 通过new 实现类去调用
    mouse.open();
}
```



**默认方法**

```java
// 接口
public interface Usb {
    public default String close01() {
        return "接口的默认方法";
    }
}

// 实现类
public class Mouse implements Usb {}

// 测试类调用
public static void main(String[] args) {
    Mouse mouse = new Mouse(); // 通过new 实现类去调用
    mouse.openDefault();
    // Usb.openDefault(); // ❌ 编译错误，默认方法不是静态方法
}
```

重写接口的默认的方法

```java
// 接口
public interface Usb {
    public default String openDefault() {
        return "接口的默认方法";
    }
}

// 实现类
public class Mouse implements Usb {
    @Override
    public String openDefault() {
        return "重写接口默认方法";
    }
}

// 测试类调用
public static void main(String[] args) {
    Mouse mouse = new Mouse(); // 通过new 实现类去调用
    mouse.openDefault();
    // Usb.openDefault(); // ❌ 编译错误，默认方法不是静态方法
}
```

实现类调用

```java
// 接口
public interface Osp {
    public default void openDefault() {
        System.out.println("1");
    }
}

// 实现类
public class Mouse implements Osp {
    public void open() {
        Osp.super.openDefault(); // 调用接口的默认方法
    }
}
```



**静态方法**

```java
// 接口
public interface Usb {
    public static void method() {
        System.out.println("Usb接口 静态方法");
    }
}

// 测试类
public static void main(String[] args) {
  Osp.method();
}
```

实现类调用

```java
// 接口
public interface Usb {
    public static void method() {
        System.out.println("Usb接口 静态方法");
    }
}

// 实现类
public class Mouse implements Usb {
    public void open() {
        Usb.method(); // 调用接口的静态方法
    }
}

// 测试类
public static void main(String[] args) {
    Mouse mouse = new Mouse();
    mouse.runUsbStaticMethod(); // 调用接口的静态方法
}
```



**接口字段**

接口定义字段只能**常量**。

```java
// 接口
public interface Usb {
    public static final String BRAND = "Dell";
  	String BRAND02 = "Dell"; // 默认带上 public static final
}
```



**条件**

1. 必须大写，虽然可以小写，但是业内的规范就是大写；
2. 必须给初始化，并且只不能改，所以只能定义**常量**；
3. 即使不写 `public static final` 也没问题，默认就是；



**私有方法（基本不用）**

用处不大，还需要别的方法提供执行；

```java
// 接口
public interface Usb {
    private void method() {
        System.out.println("Usb接口 静态方法");
    }
    
    public default void method1() {
        method(); // 通过默认方法调用
    }
}

// 实现类
public class Mouse implements Usb {
}
```



**多个接口**

```java
// 接口 A
public interface InA {
    public default void method() {
        System.out.println("InA接口 默认方法");
    }
}

// 接口 B
public interface InB {
    public default void method() {
        System.out.println("InB接口 默认方法");
    }
}

//实现类
public class InImpl implements InA, InB { // 继承多个接口
    @Override
    public void method() { // InA 和 InB 都有一个相同的默认方法，所以实现类必须提供一个重写的方法
        InA.super.method(); // 默认方法以及静态的方法。必须指明调用的是谁；
    }
}

// 测试类
public class Test01 {
    public static void main(String[] args) {
        InImpl inImpl = new InImpl();
        inImpl.method();
    }
}
```

如果多个接口有相同的方法，默认方法必须重写；



多个相同的抽象方法，参数不同，则必须全部重新重写；

```java
// 接口 A
public interface InA {
    void method();
}

// 接口 B
public interface InB {
    void method(int num);
}

//实现类
public class InImpl implements InA, InB {
    @Override
    public void method() {
      System.out.println("method");
    }
  
  	@Override
    public void method(int num) { 
        System.out.println("num: " + num);
    }
}

// 测试类
public class Test01 {
    public static void main(String[] args) {
        InImpl inImpl = new InImpl();
        inImpl.method();
    }
}
```



子类可以同时继承父类，也可以是实现接口的类

```java
public class ZiClassInImpl extends FuClass implements InA, InB {
```



## 枚举

枚举引用类型；每个成员的类型都是该定义的枚举类型；

```java
public enum 枚举名称 {}
```

### 无参构造

```java
public enum Status {
    SUCCESS,
    FAIL,
    UNKNOWN;
}
```

### 有参构造

默认是 **private**，可以不写修饰符；

```java
public enum Status {
    SUCCESS(200, "成功"),
    FAIL(500, "失败"),
    UNKNOWN(404, "未知"); // 本质就是 new Status(404, "未知")

    final int code; // 一般加上 final， 不允许修改，本质当成常量
    private final String message;
  
    Status(int code, String message) { // 构造方法初始化赋值
        this.code = code;
        this.message = message;
    }

    public int getCode() { // 设置成员方法，用来获取
        return code;
    }

    public String getMessage() {
        return message;
    }
}


public class Test {
    public static void main(String[] args) {
        Status success = Status.SUCCESS;

        System.out.println(success.getCode()); // 200
        System.out.println(success.getMessage()); // success
    }
}
```

### 枚举的方法

没啥用

**toString**：没啥用，后面写业务基本不用。

```java
public class Test {
    public static void main(String[] args) {
        Status success = Status.SUCCESS;

        // idea 会提示  不必要的 'toString()' 调用 
        System.out.println(success.toString()); // SUCCESS
    }
}
```

**values**：获取枚举数组；

```java
public class Test {
    public static void main(String[] args) {
        Status[] values= Status.values();
        
        for (Status value : values) {
            System.out.println(value); // SUCCESS FAIL UNKNOWN
            System.out.println(value.code + " " + value.message); // 200 成功 500 失败 404 未知
            System.out.println(value.getCode() + " " + value.getMessage()); // 200 成功 500 失败 404 未知
        }

    }
}
```

valueOf

```java
public class Test {
    public static void main(String[] args) {
        Status SUCCESS = Status.SUCCESS;

        System.out.println(Status.valueOf("SUCCESS"));
    }
}
```

### 继承

```java
public interface CodeEnum {
    Integer getCode();
    String getMessage();
}
```
后续其他枚举继承它
```java

import lombok.Getter;

/**
 * 公共状态码
 */
@Getter
public enum CommonCodeEnum implements CodeEnum {
    SUCCESS(0, "操作成功"), FAIL(10001, "系统异常");
    private final Integer code;
    private final String message;

    CommonCodeEnum(Integer code, String message) {
        this.code = code;
        this.message = message;
    }

}

```
利用面向对象多态的思想，方便后续方法参数入参；

### 实战

``` java
package com.zjw.ref;

import lombok.Getter;

import java.util.Arrays;
import java.util.Map;
import java.util.stream.Collectors;

@Getter
public enum OrderStatus {
    PENDING(3007, "支付中"),
    CANCELLED(3008, "取消中"),
    CONFIRMED(3009, "确认中");

    private final int code;
    private final String message;

    OrderStatus(int code, String message) {
        this.code = code;
        this.message = message;
    }

    private static final Map<Integer, OrderStatus> CODE_MAP =
            Arrays.stream(OrderStatus.values()).collect(Collectors.toMap(OrderStatus::getCode, o -> o));

    public static OrderStatus fromCode(int code) {
        return CODE_MAP.get(code);
    }
}

```



## Record类

常量类，本质是一个 final 类，同时所有的属性都是 final 修饰的；

优先还是 javabean，除非是需要创建的类是一个不变的数据体，但javabean 同样也能做到；

```java
public record Person(String name, int age) {
}
```

### 默认自带toString的写法

```java
public class Test {
    public static void main(String[] args) {
        Person person = new Person("zjw", 18);
        System.out.println(person); // 输出 Person[name=zjw, age=18]

    }
}
```

### 自带getter方法

```java
public class Test {
    public static void main(String[] args) {
        Person person = new Person("zjw", 18);

        System.out.println(person.name()); // zjw
        System.out.println(person.age()); // 18
    }
}
```



## 密封类

密封类必须限制子类；规定哪些子类可以继承实现；

```java
// 父类
public sealed class Animal permits Dog, Cat {
    
}

// 子类
public non-sealed class Dog extends Animal {
}


// 或者接口
public sealed interface USE permits Dog, Cat {
}

public non-sealed class Dog implements USE {
}
```



## 包装类

1. **泛型只能装对象**： 集合（如 `List`、`Map`）不能直接装基本类型。 ❌ `List<int> list = new ArrayList<>();` ✅ `List<Integer> list = new ArrayList<>();`

   

2. **可以表示 `null`**： 基本类型永远有值（比如 `int` 是 0），但业务中有时需要表示“没有值/未知”，这时候只能用 `null`。

   ```java
   Integer integer = null;
   
   System.out.println(integer); // null
   ```

   

3. **提供丰富的工具方法**： 比如把字符串转成数字：`Integer.parseInt("123")`。

| 基本数据类型 | 包装类            | 默认值 (基本类型) | 默认值 (包装类) | 占用字节    |
| ------------ | ----------------- | ----------------- | --------------- | ----------- |
| `byte`       | **`Byte`**        | `0`               | `null`          | 1 字节      |
| `short`      | **`Short`**       | `0`               | `null`          | 2 字节      |
| **`int`**    | **`Integer`** ⚠️   | `0`               | `null`          | 4 字节      |
| `long`       | **`Long`**        | `0L`              | `null`          | 8 字节      |
| `float`      | **`Float`**       | `0.0f`            | `null`          | 4 字节      |
| `double`     | **`Double`**      | `0.0d`            | `null`          | 8 字节      |
| `char`       | **`Character`** ⚠️ | `\u0000`          | `null`          | 2 字节      |
| `boolean`    | **`Boolean`**     | `false`           | `null`          | 1 或 4 字节 |



**装箱**：基本类型 ➡️ 包装类

```java
Integer a = 10; // 自动调用了 Integer.valueOf(10)
```



**拆箱**：包装类 ➡️ 基本类型

```java
int b = a;      // 自动调用了 a.intValue()
```



**数组类型的包装类的父类是 Number；**



**坑 1：空指针异常（NPE）**

```java
Integer count = null;
int c = count; // 💥 运行直接报错 NullPointerException (拆箱时不能为 null)
```



**坑 2：`==` 比较的陷阱**

```java
Integer a = 127;
Integer b = 127;
System.out.println(a == b); // true （Java 底层缓存了 -128 到 127 的对象）

Integer c = 128;
Integer d = 128;
System.out.println(c == d); // false （超出了缓存范围，创建了两个新对象，对象与对象的比较是内存地址）

System.out.println(c.equals(d)); // true 
```

**记住：只要是包装类比较值，永远用 `.equals()`，绝对不要用 `==`！** `==` 比较的是内存地址，`.equals()` 才是比较真正的数值。

**原因：底层缓存**

为了节省内存，Java 在启动时，**提前把 `-128` 到 `127` 之间的所有整数对象都造好了**，放在内存里当“备胎”。你每次写这范围的数字，Java 就直接把“备胎”拿给你用，不会去新建对象。

**不仅是 Integer，`Long` 和 `Boolean` 也有**

- `Byte`、`Short`、`Integer`、`Long` 都有这个 `-128` 到 `127` 的缓存。
- `Boolean` 更直接，它只有 `TRUE` 和 `FALSE` 两个，所以直接就缓存了这两个对象。
- `Character` 缓存的是 `0` 到 `127` 的字符。

```java
public static Integer valueOf(int i) {
  	// static final int low = -128 high = 127
    if (i >= IntegerCache.low && i <= IntegerCache.high)
        return IntegerCache.cache[i + (-IntegerCache.low)];
    return new Integer(i);
}
```



## 底层-Object

所有的类或者根类都会直接或间接继承 **Object 类**；



### toString

返回该对象的字符串表示；

1. 直接输出对象名，会是对象的地址值；
2. 如果重写了 toString ，就会默认调用重写的逻辑；



### equals

本质判断两个对象是否一致

```java
obj1.equals.(obj2); // 本质就是 == 运算符
```

默认字符串对象重写了equals，所以字符串比对的是值；

```java
String str1 = "123";
String str2 = "123";

str1.equals(str2) // true
  
// 本质就是
str1 == str2； // true
```

重写

```java
@Override
public boolean equals(Object obj) {
    if (obj instanceof Animal animal) {
        return this.name.equals(animal.name) && this.age == animal.age;
    }
    return this.equals(obj);
}
```

### hashCode

用于快速找到对应的字段

``` java
@Override
public int hashCode() {
    return Objects.hashCode(name);
}
```



## 功能-数字类



### BigInteger类

超过 long 的范围的，大数的运算；

``` java
import java.math.BigInteger;

public class bigClass {
    public static void main(String[] args) {
        BigInteger a = new BigInteger("-14567000000000000000000000000000000"); // BigInteger的上限是42亿的21亿次方；
        System.out.println(a.getClass().getName()); // java.math.BigInteger

        System.out.println(a.longValue()); // 超过 long 范围会返回 long 最大值或最小值；
        System.out.println(a.longValueExact()); // 超过 long 范围会抛出异常；
        System.out.println(a.intValue()); // 超过 int 范围会返回 int 最大值或最小值；
        System.out.println(a.intValueExact()); // 超过 int 范围会抛出异常；

    }
}
```

**运算**

```java
public static void main(String[] args) {
    // 加
    System.out.println(num("500").add(num("300")));

    // 减
    System.out.println(num("500").subtract(num("300")));

    // 乘
    System.out.println(num("500").multiply(num("300")));

    // 除
    System.out.println(num("500").divide(num("300")));

    // 模，取余 [1, 200] 就是 500 % 200 = 200 和整除的数；
    System.out.println(Arrays.toString(num("500").divideAndRemainder(num("300"))));
}
```



### BigDecimal类

用于解决 Double 类型下浮点小数问题，解决精度问题；

``` java
import java.math.BigDecimal;

public class bigClass {
    public static void main(String[] args) {
        // 加
        System.out.println(num(0.1).add(num(0.2)));

        // 减
        System.out.println(num(0.3).subtract(num(0.2)));

        // 乘
        System.out.println(num(0.1).multiply(num(0.2)));

        // 除，有一定问题，除不尽，会抛错误
        System.out.println(num(4).divide(num(2)));
    }

    public static BigDecimal num(double s) {
        return BigDecimal.valueOf(s); // 根据 double 转 BigDecimal类；
    }
}
```

#### 解决除不尽

``` java
System.out.println(num(3).divide(num(2), 2, RoundingMode.DOWN));

public BigDecimal divide(BigDecimal divisor, int scale, RoundingMode roundingMode) {
    return divide(divisor, scale, roundingMode.oldMode);
}

// BigDecimal 代表除的倍数
// scale 保留几位小数，不够时用 0 补位
// roundingMode 类似是一个 RoundingMode（枚举类）
		
```

#### RoundingMode

**UP**： 向上加1；1.02544，保留 2 位小数， 1.03；

**DOWN**：舍弃；1.02544，保留 2 位小数， 1.02；

**HALF_UP**： 四舍五入；1.02544，保留 2 位小数， 1.03；



## 功能-日期类

### LocalDate

**日常处理日期，不涉及时间。**



#### now

从默认时区的系统时钟获取当前日期。

``` java
// 获取当前日期
LocalDate localDate = LocalDate.now();
```



#### get

获取操作

``` java
// 获取年
System.out.println(localDate.getYear()); // 2026
// 获取月
System.out.println(localDate.getMonthValue()); // 12
// 获取日
System.out.println(localDate.getDayOfMonth()); // 5
// 获取周
System.out.println(localDate.getDayOfWeek()); // TUESDAY
int dowNum = dow.getValue();          // 7 (周一=1，周日=7)

// 获取天数
System.out.println(localDate.getDayOfYear()); // 339
```



#### with

本质还是重新创建一个对象

``` java
localDate = localDate.withDayOfYear(360); // 设置为当年的第360天 有效范围 1- 365

localDate = localDate.withDayOfMonth(23); // 设置每月的第几天为28 有效范围 1 ~ 28-31

localDate = localDate.withMonth(1); // 设置月份 有效范围 1 ~ 2

localDate = localDate.withYear(2020); // 设置年份
```



#### 日期操作

``` java
// 加减天数、加减月、加减年
System.out.println(localDate.plusDays(10)); // 2026-12-15
// 加减天数
System.out.println(localDate.plusMonths(1)); // 2027-01-05
// 加减年
System.out.println(localDate.plusYears(1)); // 2027-12-05

// 减天数
System.out.println(localDate.minusDays(1)); // 2026-12-04
```



#### of指定日期

指定具体的年月日

``` java
System.out.println(LocalDate.of(2023, 10, 1)); // 2023-10-01
```



#### 日期比较

``` java
LocalDate date1 = LocalDate.of(2023, 10, 1);
LocalDate date2 = LocalDate.of(2023, 10, 2);

boolean isBefore = date1.isBefore(date2); // true (date1 在 date2 之前)
boolean isAfter = date1.isAfter(date2);   // false
boolean isEqual = date1.isEqual(date2);   // false

// 判断是否是闰年
boolean isLeap = date1.isLeapYear();      // false
```



#### 转LocalDateTime

``` java
LocalDate localDate = LocalDate.parse("2023-10-01", DateTimeFormatter.ofPattern("yyyy-MM-dd"));

LocalDateTime localDateTime = localDate.atStartOfDay(); // 时间默认为 00:00:00

// 或者添加时区
ZonedDateTime zonedDateTime = localDate.atStartOfDay(ZoneId.of("Asia/Shanghai"));
// 在转 LocalDateTime
LocalDateTime localDateTime = zonedDateTime.toLocalDateTime();
```



#### 转时间戳

``` java
LocalDate date = LocalDate.of(2023, 10, 1);

// 1. 变成 LocalDateTime，时间默认为 00:00:00
LocalDateTime startOfDay = date.atStartOfDay(); 

// 2. 转成当天零点 (变成 ZonedDateTime)
ZonedDateTime zonedDateTime = today.atStartOfDay(ZoneId.systemDefault());

// 3. 转成 Instant
Instant instant = zonedDateTime.toInstant();

// 4. 转成毫秒时间戳
System.out.println(instant.toEpochMilli());
```



#### format

设置格式，配合**DateTimeFormatter**；

``` java
localDate.format(java.time.format.DateTimeFormatter.ofPattern("yyyy-MM-dd"));
```



#### parse

将字符串日期转 **LocalDate** 格式；

``` java
LocalDate.parse("2023-10-01", DateTimeFormatter.ofPattern("yyyy-MM-dd"))
```



### LocalDateTime

`LocalDateTime` 可以理解为 **`LocalDate`（年月日） + `LocalTime`（时分秒）** 的结合体。它包含具体的日期和时间（精确到纳秒），但**依然没有时区**。

在日常业务开发中（比如记录用户的注册时间、订单创建时间、日志时间），`LocalDateTime` 绝对是**使用频率最高**的类。

它的 API 和 `LocalDate` 几乎一模一样



#### 时间加减plus

**它是不可变的！** 所有的加减操作都会**返回一个新对象**，原来的对象纹丝不动。

可以链式调用；

``` java
package com.dome.d1;

import org.junit.Test;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

public class Calendar01Test {
    @Test
    public void testCalendar01() {
        LocalDateTime now = LocalDateTime.now();

        // DateTimeFormatter
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
        // 格式化当前时间
        System.out.println(now.format(formatter));

        // 加 1 年
        LocalDateTime plus1Year = now.plusYears(1);
        // 减 1 年
        LocalDateTime minus1Year = now.minusYears(1);

        // 加 1 个月
        LocalDateTime plus1Month = now.plusMonths(1);
        // 减 1 个月
        LocalDateTime minus1Month = now.minusMonths(1);

        // 加 1 周
        LocalDateTime plus1Week = now.plusWeeks(1);
        // 减 1 周
        LocalDateTime minus1Week = now.minusWeeks(1);

        // 加 1 天
        LocalDateTime plus1Day = now.plusDays(1);
        // 减 1 天
        LocalDateTime minus1Day = now.minusDays(1); // 也可以是now.plusDays(-1)

        // 加 1 小时
        LocalDateTime plus2Hours = now.plusHours(1);
        // 减 1 小时
        LocalDateTime minus2Hours = now.minusHours(1);

        // 加 1 分钟
        LocalDateTime plus30Mins = now.plusMinutes(1);
        // 减 1 分钟
        LocalDateTime minus30Mins = now.minusMinutes(1);

        // 加 1 秒
        LocalDateTime plus1Sec = now.plusSeconds(1);
        // 减 1 秒
        LocalDateTime minus1Sec = now.minusSeconds(1);

        // 加 1 毫秒
        LocalDateTime plus1Milli = now.plusNanos(1);
        // 减 1 毫秒
        LocalDateTime minus1Milli = now.minusNanos(1);
    }
}

```



#### parse

将字符串时间转为**LocalDateTime**；

``` java
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

public class Calendar01Test {
    @Test
    public void testCalendar01() {
        LocalDateTime now = LocalDateTime.now();

        // DateTimeFormatter
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
      	// 输出年月日
      	DateTimeFormatter formatterDate = DateTimeFormatter.ofPattern("yyyy-MM-dd");
      	// 输入时分秒
      	DateTimeFormatter formatterTime = DateTimeFormatter.ofPattern("HH:mm:ss");
        String str = "2023-10-01 12:30:45";

				// 2. 解析字符串
        LocalDateTime time = LocalDateTime.parse(str, formatter);

        System.out.println(time); // 输出：2023-10-01T12:30:45
        time = time.plusDays(1);
        System.out.println(time); // 输出：2023-10-02T12:30:45
      	System.out.println(time.format(formatterDate)); // 输出：2023-10-02
      	System.out.println(time.format(formatterTime)); // 输出：12:30:45
    }
}

```



#### 时间戳转LocalDateTime对象

``` java
// 默认时区
ZoneId zoneId = ZoneId.systemDefault();

// Instant类
Instant instant = Instant.now();

// LocalDateTime对象
LocalDateTime ldt = LocalDateTime.ofInstant(instant, zoneId);
```



#### 转时间戳

添加时区

``` java
LocalDateTime today = LocalDateTime.now();
// 添加时区
ZonedDateTime zonedTime = today.atZone(ZoneId.systemDefault());
```

转时间戳

``` java
// 转Instant类
Instant instant = zonedTime.toInstant();
// 转时间戳
Long timp = instant.toEpochMilli();

System.out.println(timp);
```



### DateTimeFormatter

``` java
// 常用格式 1：年月日时分秒
DateTimeFormatter formatter1 = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");

// 常用格式 2：只有年月日
DateTimeFormatter formatter2 = DateTimeFormatter.ofPattern("yyyy-MM-dd");

// 常用格式 3：带中文的
DateTimeFormatter formatter3 = DateTimeFormatter.ofPattern("yyyy年MM月dd日 HH时mm分ss秒");
```



### Instant

#### 获取与生成

``` java
// 获取当前瞬间（UTC时间）
Instant now = Instant.now();

// 拿毫秒时间戳（13位，给前端/数据库用）
long millis = now.toEpochMilli(); 
// 等价于老写法：System.currentTimeMillis()

// 拿秒级时间戳（10位）
long seconds = now.getEpochSecond();

// 根据时间戳还原成 Instant 对象
Instant fromMillis = Instant.ofEpochMilli(1696134600000L);
Instant fromSeconds = Instant.ofEpochSecond(1696134600L);
```

#### 创建时间戳

``` java
Instant instant = Instant.ofEpochMilli(1796467157347L);

```

#### atZone

``` java
// 1. 转成 LocalDateTime
System.out.println(instant.atZone(ZoneId.systemDefault()).toLocalDateTime());
```

#### 时间加减

``` java
Instant now = Instant.now();

// 加 1 小时（3600秒），减 5 分钟（300秒）
Instant later = now.plusSeconds(3600);
Instant earlier = now.minusSeconds(300);

// 比较
boolean isBefore = now.isBefore(later); // true
```



### Period类

用来计算两个日期之间**跨越了多少年、多少月、多少天**。

- **适用对象**：仅限 `LocalDate`。
- **包含单位**：年（Years）、月（Months）、日（Days）。

``` java
// 代码场景：计算员工入职了几年、几个月；或者算年龄。
LocalDate birthday = LocalDate.of(2000, 5, 20);
LocalDate today = LocalDate.of(2023, 10, 1);

// 计算两个日期之间的差
Period period = Period.between(birthday, today);

System.out.println(period.getYears());  // 23 （23岁）
System.out.println(period.getMonths()); // 4  （4个月）
System.out.println(period.getDays());   // 11 （11天）
```

*注意：`Period` 不能用 `LocalTime` 或 `Instant`，因为它不管“多少个小时”，它只管日历上的翻页。*



### Duration类

它用来计算两个时间点之间**流逝了多少物理时间**（时分秒）。

- **适用对象**：`LocalDateTime`、`LocalTime`、`Instant`。
- **包含单位**：天、小时、分钟、秒、毫秒、纳秒。

``` java
// 代码场景：计算两笔订单之间相差了多少小时、多少分钟。

LocalDateTime start = LocalDateTime.of(2023, 10, 1, 10, 0);
LocalDateTime end = LocalDateTime.of(2023, 10, 1, 14, 30);

// 计算两个时间点之间的差值
Duration duration = Duration.between(start, end);

System.out.println(duration.toHours());    // 4 （相差 4 小时）
System.out.println(duration.toMinutes());  // 270 （相差 270 分钟）
```

*注意：`Duration` 不能用 `LocalDate`，因为它不管“多少个月”，只管确定的多少小时、多少秒*



# 字符串对象

不要在循环内拼接字符串；

**`String` 是不可变的。** 一旦创建，内容就不能改。每次“修改”字符串，其实都是**创建了一个新对象**。

对象的内存地址唯一，字符串对象也是，多个字符串一样，是因为字符串实现了**共享**；

字符串底层实现也是一个经过 **final** 修饰过的不可变内存地址的；

jdk8 之后底层采用 **byte[]**实现存储；

``` java
byte[] b = {"a", "b", "c"};

String s = new String(b);// s = "abc";
```



## length

和大多数开发语言一样，字符串长度不可变；

```java
字符串长度

System.out.println("字符串长度: " + str.length());
```



## 文本块

**新写法（文本块）**：所见即所得，直接复制粘贴排版。

```java
String sql = """
        SELECT id, name, age
        FROM user
        WHERE age > 18
        ORDER BY id DESC
        """;
```

极其清爽，不需要写 `\n`，也不需要满屏的 `+`。



## 强转字符串

```java
/*
* String.valueOf（常用）
*/
String s1 = String.valueOf(123);       // "123"
String s2 = String.valueOf(true);      // "true"
String s3 = String.valueOf(3.14);      // "3.14"
String s4 = String.valueOf(new User()); // 相当于调用 user.toString()
// 遇到 null 非常安全，它会返回字符串 "null"
String s5 = String.valueOf((Object) null); // "null"


/*
* 包装类专属转法
* 明确是个基本类型，直接调它对应包装类的方法，性能最好
*/ 
int i = 123;
String s1 = Integer.toString(i);
double d = 3.14;
String s2 = Double.toString(d); 


/*
* toString
* 在 Java 里：**遇到任何想转字符串的冲动，直接敲 `String.valueOf(x)`**，直接包治百病。
*/
User user = new User();
String s = user.toString(); // 默认返回 类名@哈希码，除非你重写了 toString
User user2 = null;
String s2 = user2.toString(); // 💥 空指针异常 NullPointerException
```



## 创建

``` java
String str = "csa";

/*
* 字符串替换: replace
*/ 
System.out.println("字符串替换: " + str.replace("hello", "hi"));


/*
* 字符串去左右空格: trim
*/ 
System.out.println(str.trim());


/*
* 截取字符串：substring
* 左闭右开，包含起始位置，不包含结束位置；
* */
// 输出字符串截取，起始位 0，结束位 2 不包含 2；
System.out.println("字符串截取: " + str.substring(0, 2));


/*
* String.format：字符串静态方法
* 格式化输出，占位符第一个参数。
* */
System.out.println(String.format("字符串: %s", "str")); // 字符串: str
System.out.println(String.format("整数: %d", 123)); // 整数: 123
System.out.println(String.format("浮点数: %f", 123.456)); // 浮点数: 123.456000
System.out.println(String.format("布尔值: %b", true)); // 布尔值: true
System.out.println(String.format("空值: %s", null)); // 空值: null
System.out.println(String.format("空值: %s", "")); // 空值:


// 输出字符串大写
System.out.println("字符串大写: " + str.toUpperCase());
// 输出字符串小写
System.out.println("字符串小写: " + str.toLowerCase());
```



## equals和hashCode



### equals（常用）

java 底层有一个**字符串常量池**，字面量 `"hello world"` 会被缓存，`str` 和字面量指向了同一个内存地址。

**但这是极其危险的！** 只要你的字符串是从数据库查出来的、前端传过来的、或者经过拼接（`+`）产生的，它的地址就不一样了。如果你用 `==` 判断，就会莫名其妙变成 `false`，导致严重的 Bug。

``` java
String str = "hello world";
// 输出字符串是否相等
System.out.println("字符串是否相等: " + "hello world".equals(str)); // ✅ 就算 str 是 null，也只会返回 false，绝对不会报错
```

字符串比较永远用 **equals**；

### hashCode

字符串的 hash 值被重写过；

**哈希值不一样，内容肯定不一样，哈希值一样，内容也有可能一样，如果不一样的时候叫哈希冲突，或者叫哈希碰撞；** 

``` java
Person person1 = new Person("abc"); // 重写过 hashCode 方法
Person person2 = new Person("abc"); // 重写过 hashCode 方法

System.out.println(person1.hashCode()); // 96413
System.out.println(person2.hashCode()); // 96413
String s3= "abc";
String s4 = new String("abc"); // 重写过 hashCode 方法
System.out.println(s3.hashCode()); // 96354
System.out.println(s4.hashCode()); // 96354

String s1= "通话";
String s2 = "重地";

System.out.println(s1.hashCode()); // 1179395
System.out.println(s2.hashCode()); // 1179395
```

字符串的哈希值计算

``` java
public static int hashCode(byte[] value) {
    int h = 0;
    for (byte v : value) {
        h = 31 * h + (v & 0xff);
    }
    return h;
}
// String s = "abc"; -> byte[]{97, 98, 99};
// 31 质数
// 31 * 0 + 97 = 97；31 * 97 + 98 = 3105； 31 * 3105 + 99 = 96354；
// 第一，用 31 是为了“极致的性能”和“相对均匀的分布”；第二，哈希冲突确实无法完全解决，这是数学规律决定的（鸽巢原理）。
```



## 判断

``` java
String str = "csa";

/*
* 查找字符串是否以某字符串开始
* return: boolean
* */
System.out.println(str.startsWith("c"));


/*
* 查找字符串是否以某字符串结束;
* return: boolean
* */
System.out.println(str.endsWith("a"));


/*
* 如果有返回对应的下标，没有则返回-1。
* return: int
* */
System.out.println(str.indexOf("a"));


/*
* 查找字符串是否包含某字符串
* return: boolean
* */
System.out.println(str.contains("s"));

/*
* 字符串是否为空字符
* return: boolean
* */
System.out.println(str.isEmpty());


/*
 * 字符串是否为空白
 * return: boolean
 * */
System.out.println("".isBlank());


/*
* 不要用 toLowerCase 或者 toUpperCase 转字符串然后去比较，因为会重新创建一个字符串，即使用 `equals` 比较虽然可以，但是比较繁琐，直接用 equalsIgnoreCase 省事。
*/
System.out.println("abc".equalsIgnoreCase("abc"));
```

## 转换

``` java
String str = "ca";

/*
* 转 String[]：str.split("")
* */
for (String s : str.split("")) {
    System.out.println(s);
}

/*
* 转 char[]：str.toCharArray();
* */
for (char c : str.toCharArray()) {
    System.out.println(c);
    System.out.println(String.valueOf(c)); // 强转 String 类型
}

/*
* 转 byte[]：str.getBytes()
* */
for (byte b : str.getBytes(StandardCharsets.UTF_8)) {
    System.out.println(b);
}
```

## 循环

``` java
String str = "ca";

/*
* 第一种方式：str.split("")
* 优势：代码极简，最像 JS，直接得到 String 数组，完全不需要碰 char。
* 劣势：性能最差！ split 底层用的是正则表达式，不仅慢，而且每次都会在内存里创建一堆全新的 String 对象。如果字符串长达几万字，内存和 CPU 直接爆炸。
* 场景：解析个简单的状态字符串
* */
for (String s : str.split("")) {
    // 直接拿 String，最符合人类直觉
    System.out.println(s);
}

/*
* 第二种方式：charAt() 传统下标循环 （底层框架/算法最常用）
* 优势：性能最高，无敌快。 因为 charAt 直接去底层数组取那个位置的数据，不创建任何新对象，对 CPU 和内存极其友好。
* 劣势：代码啰嗦，拿到的是基本类型 char。如果非要转 String，还得手动加 String.valueOf(c)，写业务代码会让人觉得烦。
* 场景：写底层工具类，或者处理超大文本（比如读取一个 10 万字的小说）
* */
for (int i = 0; i < str.length(); i++) {
    char c = str.charAt(i); // 拿到 char
    String s = String.valueOf(c); // 强转String
    System.out.println(s);
}

/*
* 第三种方式：toCharArray() 配合增强 for （折中方案）
* 优势：代码比 for (int i...) 看着清爽，因为它是一次性把字符串变成了数组，后续遍历极快。
* 劣势：内存不够极致。toCharArray() 会直接复制出一份全新的字符数组，如果字符串很大，内存会瞬间翻倍。
* */
for (char c : str.toCharArray()) {
    // 拿到 char
    String s = String.valueOf(c); // 强转String
    System.out.println(s);
}
```



## StringBuilder

**`tringBuilder` 就是用来解决 `String` 拼接时“疯狂制造内存垃圾”问题的“可变草稿本”。**

在 Java 里，`String` 是不可变的。你每次用 `+` 拼接字符串，底层都会**创建一个全新的 `String` 对象**。这会导致内存里堆满无用的临时对象，疯狂触发垃圾回收（GC），程序变得极慢。

而 `StringBuilder` 内部维护了一个**可变的字符数组**。你在它上面拼接，就是往数组后面塞东西，**从头到尾只操作同一个对象**，效率极高。



### 底层原理（简单版）

1. **初始容量**：你 `new StringBuilder()` 时，它底层默认创建一个**长度为 16 的字符数组**。
2. **自动扩容**：当你一直 `append`，16 个格子塞满了，它就会自动扩容（通常是变成原来的 **2倍 + 2**）。它会新建一个大数组，把老数据复制过去，再把新数据加进去。
3. **性能优化**：如果你知道大概要拼多长的字符串，可以在创建时直接指定容量，避免底层反复扩容复制：



### 用法

它的核心操作就四个：**加、插、删、反转**。

**日常定义字符串用 `String`；一旦遇到 `for` 循环拼接，或者要在长串里反复插入/删除，立刻换成 `StringBuilder`。别忘了最后 `.toString()` 转回来。**

``` java
// 1. 创建（括号里可以传初始字符串）
StringBuilder sb = new StringBuilder("Hello");

// 2. 追加（最常用，可以追加任何类型：字符串、数字、布尔）
sb.append(" World").append("!").append(123); 
// 结果: "Hello World!123"

// 3. 插入（在指定索引位置插入）
sb.insert(5, ","); 
// 结果: "Hello, World!123"

// 4. 删除（从索引 5 删到 6，左闭右开）
sb.delete(5, 6); 
// 结果: "Hello World!123"

// 5. 反转（做回文字符串判断时超好用）
sb.reverse();
// 结果: "321!dlroW olleH"

// 6. 转回 String（最终交差）
String finalStr = sb.toString();
```

**`append` 支持链式调用！** 因为它每次返回的都是 `this`（它自己），所以你可以连续写 `.append().append()`



#### 和 `String` 的最终对决

| 对比项       | `String`                     | `StringBuilder`                            |
| :----------- | :--------------------------- | :----------------------------------------- |
| **可变性**   | 不可变（每次拼接产生新对象） | **可变**（原地修改自己）                   |
| **线程安全** | 安全（因为不可变）           | **不安全**（单线程用没问题，多线程需加锁） |
| **性能**     | 少量拼接没问题，循环拼接地狱 | 大量拼接性能极高                           |
| **使用场景** | 定义变量、传参、常量         | **循环拼接、动态构建长文本（SQL/JSON）**   |

> *顺带一提：还有个老古董叫 `StringBuffer`。它和 `StringBuilder` 几乎一样，唯一区别是它里面的方法都加了 `synchronized` 锁，是线程安全的。但现在基本没人用了，因为它太慢，日常单线程直接用 `StringBuilder`。*



# 异常

### Exception

代表程序异常

#### 编译时期异常Exception

**Exception**以及子类（**RuntimeException**除外），比如调用某个对象没问题，但是执行该对象的某个方法它底层抛出一个错误；

最直观的体现就是进入它的基础体系看底层基础是否是  **Exception**；还有看 idea 是否爆红；

#### 运行时期异常RuntimeException

**RuntimeException** 以及它的子类，语法没问题，但是运行的时候会直接报错；



#### 异常出现过程

出现异常 -> 观察是否已处理 -> 未处理继续网上抛， jvm 虚拟机将异常输出控制台，并终止程序；



#### 创建异常对象（了解）

``` java
throw new RuntimeException();
```



#### 异常处理（重点）

如果不知道是哪个异常，那么直接拿它的父类就行；



##### 处理方式一: throws

往上抛出异常；实际上就是当前不处理，交给上层处理；

如果上层没有兜住，实际上还是给到 jvm 虚拟机处理，jvm 虚拟机则会将异常抛出到终端；

实际开发中不建议这么往上抛出错误，除非知道上一层是如何接住以及有对应的处理方式；

``` java
public class domeException {
    public void domeMethod(String s) throws FileNotFoundException {
        if (!s.endsWith(".txt")) {
            throw new FileNotFoundException("File must end with .txt");
        }
      	System.out.println("File is valid");
    }
}
```



##### 方式二：try/catch

就是兜住的方式，防止往上抛出错误；

``` java
public class domeException {
    public static void main(String[] args) {
        try {
            domeMethod("file.txt1");
        } catch (Exception e) {
            System.out.println(e.getMessage());
        } finally {
            System.out.println("无论是否发生异常，都会执行和 TypeScript 中的 finally 一样");
        }
    }
    public static void domeMethod(String s) throws IOException {
        if (s == null) {
            throw new IOException("Error: 文件名不能为空");
        }
        if (!s.endsWith(".txt")) {
            throw new FileNotFoundException("Error: 文件名必须以.txt结尾");
        }
        System.out.println("File is valid");
    }
}

```



**多个catch 处理不同异常类型**

可以通过处理多个异常类；



#### finally

不管有没有捕获到异常都会执行到；与 ts 一样，用来释放资源使用，或者兜底用的；

``` java
public static void main(String[] args) {
    try {
        String str = null;
        System.out.println(str.length());
        domeMethod("file.txt1");
    } catch (FileNotFoundException e) {
        System.out.println(e.getMessage());
    } finally {
        System.out.println("无论是否发生异常，都会执行和 TypeScript 中的 finally 一样");
    }
}

//    无论是否发生异常，都会执行和 TypeScript 中的 finally 一样
//    Exception in thread "main" java.lang.NullPointerException: Cannot invoke "String.length()" because "str" is null
//    at com.dome.d.domeException.main(domeException.java:10)
```



# IO流

## 核心概念

1. **什么是数据流？** 数据从一个设备传到另一个设备的技术。
2. **核心参照物：内存**
   * **输出（Output/写）**：将数据从**内存**写到**硬盘**（或网络）。
   * **输入（Input/读）**：将数据从**硬盘**（或网络）读入到**内存**。
3. **分类**：
   * **字节流**：万能的，什么都能传（图片、视频、文本）。侧重**复制**。
   * **字符流**：专门处理**文本**文件（解决中文乱码问题）。侧重**读写**。



##  字节流（万能流）



### 1. 输出流：`OutputStream` -> 子类 `FileOutputStream`

* **特点**：把内存数据写到硬盘。
* **构造方法**：`new FileOutputStream(String path, boolean append)`
  * `append = true`：追加模式（不清空原文件）。
  * `append = false`（默认）：覆盖模式。
* **核心方法**：`write(byte[])` （注意：只能写字节数组，字符串要 `.getBytes()`）。

```java
// 标准写法：追加写入
public static void writeMethod() throws Exception {
    // 推荐用 try-with-resources，自动 close 释放资源
    try (FileOutputStream fos = new FileOutputStream("./test.txt", true)) {
        fos.write("hello world\n".getBytes());
    } 
}
```



### 2. 输入流：`InputStream` -> 子类 `FileInputStream`

* **特点**：把硬盘数据读入内存。
* **核心方法**：`read()` 
  * 无参 `read()`：一次读一个字节，返回 `int`（0-255）。读到末尾返回 **`-1`**。
  * 有参 `read(byte[] b)`：一次读一堆字节存入数组，返回实际读取的有效字节数。

```java
// 标准写法：一次性读取文件内容（修正了笔记原代码中用 available() 和死循环的问题）
public static void readMethod() throws Exception {
    try (FileInputStream fis = new FileInputStream("./test.txt")) {
        // 方式一：一次读一个字节（不推荐，效率极低）
        int b;
        while ((b = fis.read()) != -1) {
            System.out.print((char) b);
        }

        // 方式二：一次读一个数组（推荐）
        byte[] buffer = new byte[1024];
        int len;
        while ((len = fis.read(buffer)) != -1) {
            System.out.print(new String(buffer, 0, len));
        }
    }
}
```



## 字符流（文本专用）



### 1. `FileReader`（读）

* 一次读一个字符（`char`），返回 `int`，末尾返回 `-1`。
* 一次读一个字符数组（`char[]`），返回有效长度。



### 2. `FileWriter`（写）

* 写入文本，同样有追加模式 `new FileWriter(path, true)`。
* **重点**：`flush()` 刷新缓冲区（把数据真正写到硬盘），`close()` 底层会自动调用 `flush()`，且关闭后不能再写。

```java
// 标准写法：读字符数组
try (FileReader reader = new FileReader("./test.txt")) {
    char[] buffer = new char[1024];
    int len;
    while ((len = reader.read(buffer)) != -1) {
        System.out.print(new String(buffer, 0, len));
    }
}
```



## 异常处理规范（现代写法）

千万别用 `throws Exception` 往上抛或者写一长串 `finally` 去关流了，用 **`try-with-resources`**（JDK 7+ 支持），大括号执行完自动关流，极其优雅：

```java
try (FileWriter writer = new FileWriter("./test.txt", true)) {
    writer.write("hello world\n");
} catch (Exception e) {
    e.printStackTrace();
}
```



##  序列化流（对象流转）

### 1. 核心概念

* **序列化**：把**内存里的 Java 对象**，变成一堆**二进制字节**（存硬盘/传网络）。
* **反序列化**：把二进制字节，还原回 Java 对象。
* **前提**：类必须实现 `Serializable` 接口（空接口，起标记作用）。
* **应用场景**：存本地、集群 Session 同步、RPC 调用。（*注：前后端接口交互不用它，主流用 JSON*）。



### 2. 核心代码

**序列化对象：`ObjectOutputStream`**
```java
// 将对象写入文件
try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("./data.bin"))) {
    oos.writeObject(new ObjData("张三", 18, "男"));
}
```

**反序列化对象：`ObjectInputStream`**
```java
// 从文件读取对象（JDK 16+ 支持 instanceof 模式匹配）
try (ObjectInputStream ois = new ObjectInputStream(new FileInputStream("./data.bin"))) {
    Object obj = ois.readObject();
    if (obj instanceof ObjData data) {
        System.out.println(data);
    }
}
```



### 3. 致命大坑：序列号冲突 `serialVersionUID`

* **作用**：相当于版本号（身份证）。如果你写了 1，改了类结构后依然写 1，就能兼容读旧数据。如果不写，Java 会自己算一个哈希，你哪怕只是加个空格，算出来的都不一样，直接抛异常 `InvalidClassException`。
* **规范**：必须手写 `private static final long serialVersionUID = 1L;`，最好加个 `@Serial` 注解（JDK 14+）。



## 缓冲流（Buffered）

真实业务里**绝对不可能**直接用 `FileInputStream` 一个字节一个字节读，因为**硬盘 IO 极慢**。
必须套一层**缓冲流**（内存里的桶），攒满了一次性读写，效率提升几十倍。

```java
// 字节缓冲流（复制文件必备）
try (BufferedInputStream bis = new BufferedInputStream(new FileInputStream("src.jpg"));
     BufferedOutputStream bos = new BufferedOutputStream(new FileOutputStream("dest.jpg"))) {
    
    byte[] buffer = new byte[8192]; // 8KB 的桶
    int len;
    while ((len = bis.read(buffer)) != -1) {
        bos.write(buffer, 0, len);
    }
}
// 字符缓冲流同理：BufferedReader / BufferedWriter
// 注意：BufferedReader 有个神技 readLine()，可以一次读一行文本，超好用！
```



# 多线程

这份笔记总结得很全面，涵盖了 Java 多线程入门最核心的知识点。我帮你把这部分内容进行了**系统化梳理**，优化了排版，并修正了部分表述不严谨的地方。

你可以直接拿这份整理后的版本作为多线程的复习大纲：



## 基础概念（定基调）

### 1. 进程 vs 线程
*   **进程**：操作系统分配资源的**基本单位**。可以理解为一个正在内存中运行的程序（比如打开一个 QQ 就是一个进程）。
*   **线程**：操作系统调度的**最小单元**。一个进程至少包含一个线程（主线程），线程是 CPU 和内存之间提取代码做计算的通道。
*   **多线程**：让程序具备“同时干多件事”的能力，提高 CPU 使用率，但不一定提高绝对执行效率。



### 2. 并发 vs 并行（重点）

*   **并发（Concurrency）**：在**同一个时刻**，多个指令在**单个 CPU** 上执行。底层是 CPU 在做高速切换（分时调度/抢占式调度），宏观上看像是同时进行。
*   **并行（Parallelism）**：在**同一个时刻**，多个指令在**多个 CPU** 上真正地同时执行。



### 3. 主线程

*   专门为执行 `main` 方法而开辟的线程。所有 Java 程序启动，都会先跑 `main` 方法，这也就是主线程。



## 二、 创建线程的 3 种标准姿势

### 1. 继承 `Thread` 类
*   **步骤**：创建一个类继承 `Thread`，重写 `run()` 方法（业务逻辑写在里面），然后在 main 中 `new` 对象并调用 `start()`。
*   **注意**：同一个 Thread 对象，**只能调用一次 `start()`**。多次调用会抛出 `IllegalThreadStateException`。

```java
public class MyThread extends Thread {
    @Override
    public void run() {
        System.out.println("我重写了 Thread 的 run 方法");
    }
}

// main 中调用：
MyThread t = new MyThread();
t.start(); // ✅ 启动线程
// t.start(); // ❌ 报错！同一个线程不能启动两次
```



### 2. 实现 `Runnable` 接口（推荐！）

*   **优点**：比继承 Thread 好，因为 Java 是单继承，实现接口不影响类继承其他类。
*   **步骤**：实现 `Runnable` 接口的 `run()`，丢给 `Thread` 对象去执行。

```java
public class MyRunnable implements Runnable {
    @Override
    public void run() {
        System.out.println("我实现了 Runnable 接口");
    }
}

// main 中调用：
Thread t = new Thread(new MyRunnable(), "线程名称");
t.start();
```



### 3. 匿名内部类 / Lambda 表达式

*   如果只执行一次简单的任务，不想单独建个类，直接用 Lambda：

```java
// 终极简化版：直接 new Thread 传 Lambda
new Thread(() -> System.out.println("Lambda 启动线程"), "线程A").start();
```



## 三、 线程常用 API（重点）

| 方法                  | 说明                                                         | 示例                                |
| :-------------------- | :----------------------------------------------------------- | :---------------------------------- |
| **`start()`**         | **开启线程**，底层由 JVM 调用操作系统的本地方法，随后自动回调 `run()`。 | `t.start();`                        |
| **`run()`**           | 只是一个普通方法。如果直接 `t.run()`，相当于在主线程里普通调用，没有多线程效果。 | `t.run();`                          |
| **`getName()`**       | 获取线程名字。默认是 `Thread-0`、`Thread-1` 递增。           | `t.getName();`                      |
| **`setName()`**       | 设置线程名字。                                               | `t.setName("订单线程");`            |
| **`currentThread()`** | 静态方法，获取**当前正在执行代码的线程**。                   | `Thread.currentThread().getName();` |
| **`sleep(long ms)`**  | 静态方法，让**当前线程**休眠指定毫秒数。**注意：会释放 CPU，但不会释放锁！** | `Thread.sleep(1000L);`              |



## 四、 线程不安全问题与悲观锁（synchronized）

### 1. 线程不安全
多个线程同时操作**同一份共享资源**时，由于 CPU 高速切换，如果 A 线程刚修改了数据但还没来得及写回内存，就被切换到了 B 线程，B 也去修改。最后导致数据覆盖或错乱。



### 2. 解决思路：加锁（悲观锁）

**核心思想**：假设最坏情况一定发生。每次只能进一个人，进去就把门反锁，办完事再开门。



### 3. `synchronized` 的 3 种用法

**① 同步代码块（推荐）**
*   锁的粒度小，效率最高。
*   括号里的对象就是个**凭证**，不用管它是什么对象，只要所有线程抢的是同一个就行。

```java
private final Object obj = new Object(); // 私有锁

public void method() {
    synchronized (obj) { // 用私有对象作为锁
        // 操作共享数据的代码
    }
}
```

**② 同步方法**
*   在方法签名上加 `synchronized`。
*   等价于 `synchronized(this)`，锁的是**当前实例对象**。

```java
public synchronized void method() {
    // 操作共享数据的代码
}
```

**③ 静态同步方法**
*   在静态方法签名上加 `synchronized`。
*   等价于 `synchronized(类名.class)`，锁的是**类对象**（全局唯一）。

```java
public static synchronized void method() {
    // 操作静态共享数据
}
```



### 4. 锁对象的选择口诀（⭐ 核心）

*   **锁普通成员变量（业务数据）** ➡️ 用 `private final Object obj = new Object();` （私有锁，防外部干扰）。
*   **锁静态成员变量（全局数据）** ➡️ 用 `类名.class`。
*   **日常简单业务图省事** ➡️ 用 `this` （但企业级开发不推荐，容易被外部代码意外锁住导致死锁）。



## 生命周期与死锁（扩展）

1. **线程的生命周期**：
   `NEW` (新建) -> `RUNNABLE` (就绪/运行) -> `BLOCKED` (阻塞，比如等锁) -> `WAITING` (等待，比如等 `notify`) -> `TIMED_WAITING` (超时等待，比如 `sleep`) -> `TERMINATED` (死亡)。

2. **死锁是什么？**
   线程 A 拿了锁 1，等锁 2；线程 B 拿了锁 2，等锁 1。两个人僵持住了，程序卡死。**解决原则**：多把锁的情况下，所有线程按相同的顺序去获取锁。

3. **现代企业不用 `synchronized` 了？**
   在现代 Java 开发（尤其是单机高并发），更推荐使用 `java.util.concurrent` (JUC) 包里的 `ReentrantLock`、`AtomicInteger` 或者使用 Redis 做分布式锁。`synchronized` 依然好用，但在超高频并发下性能不如 JUC 的类。



# Stream流

没问题！`Stream` 流是你从 TS/JS 转过来最应该秒懂，也是现代 Java 开发**每天必写**的杀手级功能。

它本质上就是一套**针对集合的“超级流水线”**。我把核心知识点和代码给你梳理成一份**“速查手册”**，直接拿去用：



## 理解
*   **集合（List/Set）**：是你的**仓库**，负责把数据存起来。
*   **Stream 流**：是你的**流水线**，负责对仓库里的数据做各种加工（过滤、转换、排序），最后再装回仓库或算出一个结果。



## 严格三步

Stream 的执行极其严格，必须走完这三步：

1.  **获取流**：把仓库打开，放上流水线（`list.stream()`）。
2.  **中间操作（加工）**：各种加工（过滤、映射）。**如果不遇到第 3 步，这些代码根本不会执行！**
3.  **终结操作（终结）**：一声令下开始干活（遍历、收集），产生最终结果。



## 创建

```java
// 1. 从集合创建（最常用）
List<String> list = new ArrayList<>();
Stream<String> stream1 = list.stream();

// 2. 直接传一堆数据（测试时好用）
Stream<String> stream2 = Stream.of("张三", "李四", "王五");
```



##  加工

这些方法返回的都是新的 Stream，支持**链式调用**（点 `.` 连下去）。

``` java
/*
* filter 过滤
* 作用：留下满足条件的。
*/
list.stream().filter(name -> name.startsWith("张"))
  
  
/*
* map 映射/转换
* 作用：把一种类型变成另一种类型，或者提取对象里的某个属性。
*/
// 把 User 对象变成 字符串
list.stream().map(user -> user.getName())
// 等价于构造器引用
list.stream().map(User::getName)
  
  
/*
* distinct 去重
* 作用：去掉重复元素（底层依赖 `equals` 和 `hashCode`）。
* 它底层其实也是用 `LinkedHashSet` 实现的。
*/
list.stream().distinct();


/*
* sorted 排序
* 对流中的元素排序。
*/
// 默认升序（元素必须实现 Comparable）
ArrayList<Integer> list = new ArrayList<>(List.of(1, 2, 5, 3, 8, 7, 6));
List<Integer> list1 = list.stream()
  .sorted(Comparator.comparing(Integer::valueOf))
  .toList();

System.out.println(list1); // 升序
List<Integer> list2 = list.stream()
  .sorted(Comparator.comparing((Integer i) -> i).reversed())
  .toList();
System.out.println(list2); // 降序



/*
* limit(n)和skip(n)分页
* `limit` 取前 n 个；`skip` 跳过前 n 个。
*/
// 跳过前 2 个，再取 3 个（相当于取第 3,4,5 条，做分页完美）
list.stream().skip(2).limit(3)
```



## 终结

如果不写终结操作，所有加工操作全都是白写。

```java
/*
* collect：收集
* 把流水线加工完的数据，重新装回集合里。
*/
// 装回 List（Java 8 老写法）
List<String> result1 = list.stream().filter(...).collect(Collectors.toList());
// 装回 List（Java 16+ 新写法，不可变集合） 不可变集合， 不可变集合， 不可变集合，
List<String> result2 = list.stream().filter(...).toList();
// 后面
result2.add("a"); // 报错
// 装回 Set（去重）
Set<String> result3 = list.stream().collect(Collectors.toSet());
// 拼成字符串（用逗号隔开）
String str = list.stream().collect(Collectors.joining(","));


/*
* forEach：遍历
*/
list.stream().forEach(name -> System.out.println(name));
// 等价于方法引用
list.stream().forEach(System.out::println);


/*
* count：数一数流里剩几个元素。
*/
long count = list.stream().filter(name -> name.startsWith("张")).count();


/*
* `anyMatch` / `allMatch`（匹配判断）
*/
// 是不是有任意一个姓张的 (相当于 JS 的 some)
boolean hasZhang = list.stream().anyMatch(name -> name.startsWith("张"));

// 是不是所有人都成年了 (相当于 JS 的 every)
boolean allAdult = list.stream().allMatch(u -> u.getAge() >= 18);
```

#### toList

Java 16 引入 `.toList()` 后的一个核心坑点：**它返回的是一个“不可变（Immutable）”的 List。**

如果你强行用 `list.add("d")`，程序当场就会抛出 `UnsupportedOperationException`（不支持的操作异常）。

从函数式编程的角度看，`Stream` 流处理数据应该是纯粹的，处理完产生的结果最好是一个“只读”的快照。这样不仅线程绝对安全，而且别人拿到这个 List 也改不了，能防止意外修改。

``` java
Stream<String> stream = Arrays.stream(new String[]{"a", "b", "c"});
// 通过 ArrayList 包装
List<String> list = new ArrayList<>(stream.toList());
list.add("d");
list.forEach(System.out::println);

// 或者
List<String> list = stream.collect(Collectors.toList());
list.add("d");
list.forEach(System.out::println);
```

##### 数组也能转 List

方法 `Arrays.asList`的静态方法；

``` java
String[] arr = new String[]{"a", "b"};

List<String> list = Arrays.asList(arr);// 同样只读，不能修改
```



## 注意

**坑 1：流是一次性的（消耗品）**
一个 Stream 被终结操作（如 `forEach` 或 `collect`）消费后，就关闭了。不能再次使用。
```java
Stream<String> stream = list.stream();
stream.forEach(System.out::println); // ✅ 正常
stream.forEach(System.out::println); // 💥 报错：流已关闭
```



**坑 2：惰性求值（不喊不动）**
如果你只写了 `.filter()` 而不写 `.collect()` 或 `.forEach()`，这段代码**一行都不会执行**。



**坑 3：不改变原集合**
Stream 是操作数据的副本，你 `filter` 完了，原来的 `list` 里面的东西依然原封不动，必须用新变量接住结果（或者用 `collect` 收集）。



## 示例

假设你有一个 `User` 对象集合，你要实现：
*   过滤出年龄大于 18 的用户
*   只提取出他们的名字
*   按名字长度排序
*   去掉重复的名字
*   收集成一个新的 List

**传统 for 循环写 20 行，Stream 只要 1 行：**
```java
List<String> result = userList.stream()
    .filter(u -> u.getAge() > 18)          // 1. 过滤年龄
    .map(User::getName)                    // 2. 提取名字 (User 变 String)
    .sorted((n1, n2) -> n1.length() - n2.length()) // 3. 按长度排序
    .distinct()                            // 4. 去重
    .toList();                             // 5. 收集成 List
```
**提示**：以后写代码，只想对集合里的数据做**筛、转、排**，第一反应就应该是掏出 **Stream** 的这套流水线！



# 集合

集合是一种容器，类似数组，特点长度可变，只能存引用类型；

由于集合都是一个一个类，所以集合有强大的方法操作元素；

集合有两类，一个是**单列集合**，元素只有一部分构成；**双列集合**，元素有两部分构造（俗称**键值对**）；



## 单列集合

**Collection**是单列集合的顶级接口，是所有集合实现类对象的顶层接口；

``` java
Collection<E> 集合名 = new 实现类集合对象<E>();
```

### Collection 接口方法

#### iterator-迭代器

遍历集合，**Iterator** 接口；

**Iterator**指向 ArryList 底层的一个内部类**Itr**，这个内部类实现了**Iterator**；

``` java
Iterator<String> iterator = list.iterator();

while (iterator.hasNext()) { // hasNext() 判断是否还有下一个元素
    String str = iterator.next(); // next() 获取下一个元素，如果不经过 hasNext判断，会出现报错；
    System.out.println(str);
}
```

##### 并发修改异常

不要在迭代器循环过程中，修改集合长度；底层每次迭代过程中 Iterator 都会做判断，做**预期操作次数**与**实际操作次数**是否一致；

``` java
Collection<String> list = new ArrayList<>();
list.add("a");
list.add("b");
list.add("c");
list.add("d");

Iterator<String> iterator = list.iterator();

while (iterator.hasNext()) {
    String next = iterator.next();
    if ("a".equals(next)) {
        list.add("e"); // ConcurrentModificationException
    }
}
```

改为 **ListIterator 接口**

``` java
public static void main(String[] args) {
    ArrayList<String> list = new ArrayList<>();
    list.add("a");
    list.add("b");
    list.add("c");

    ListIterator<String> listIterator = list.listIterator();

    while (listIterator.hasNext()) {
        String next = listIterator.next();
        if ("c".equals(next)) {
            listIterator.add("e");
        }
    }
  	System.out.println(list); // [a, b, c, e]
}
```

##### 增强for

集合在做循环的时候，java底层实现的就是**迭代器**循环；

``` java
for (String s : list) {
    System.out.println(s);
}

// 或者
list.forEach(System.out::println)
```

#### stream-流水线

``` java
Stream<String> stream = list.stream();
stream.forEach(System.out::println);
```



### List接口

#### ArrayList实现类

**ArrayList**实现类对象本质是对数组类型的一种扩展；

##### **特点：**查询快，增删慢

1. 元素有序（依照元素添加顺序）；
2. 元素可以重复；
3. 有索引；
4. 线程不安全；
5. 数据结构是数组；

构造方法，有参构造和无参构造；

``` java
// 无参构造
ArrayList<String> list = new ArrayList<>();

list.add("a");
```

底层

``` java
public ArrayList() {
    this.elementData = DEFAULTCAPACITY_EMPTY_ELEMENTDATA; // 数组
}
```

**DEFAULTCAPACITY_EMPTY_ELEMENTDATA** 空数组；

**第一次 add 的时候才会创建一个长度为 10 的空数组；**

``` java
// dome 
list.add("a");

 
// 底层
public boolean add(E e) { // e add 的参数
    modCount++;
    add(e, elementData, size); // elementData 数组 size 初始化 0 ，每次 add + 1；
    return true;
}

private void add(E e, Object[] elementData, int s) {
    if (s == elementData.length) // s = 0 , 初始化开始 elementData 的长度为 0 ；
        elementData = grow(); // 
    elementData[s] = e; // 设置当前索引值；
    size = s + 1; // 每次 add + 1；
}

private Object[] grow() {
    return grow(size + 1); // 初始化，复制一个长度新数组
}

private Object[] grow(int minCapacity) { // size + 1 = 1；
    int oldCapacity = elementData.length;
    if (oldCapacity > 0 || elementData != DEFAULTCAPACITY_EMPTY_ELEMENTDATA) { // 初始化阶段为 false
        int newCapacity = ArraysSupport.newLength(oldCapacity,
                minCapacity - oldCapacity, /* minimum growth */
                oldCapacity >> 1           /* preferred growth */);
        return elementData = Arrays.copyOf(elementData, newCapacity); // 数组扩容，超过长度，则复制一个新数组，并数组长度扩充为 1.5 倍；
    } else {
        return elementData = new Object[Math.max(DEFAULT_CAPACITY, minCapacity)]; // 所以 第一次添加操作 复制数组并设置长度 10 ；
    }
}

private static final int DEFAULT_CAPACITY = 10; // 默认 10
```

1. **`new ArrayList<>()` 时，底层并没有立刻创建长度为 10 的数组。**
   - *(严谨一点：此时底层是一个名为 `DEFAULTCAPACITY_EMPTY_ELEMENTDATA` 的**空数组**，长度确实为 0。这叫做**懒加载**策略)*。
2. **只有在第一次执行 `add` 操作时，才会真正分配一个长度为 10 的数组。**
   - *(严谨一点：是在 `add` 方法的**执行过程中**，准备塞入元素之前，发现数组是空的，就直接扩容到 10)*。
3. **只有当添加的数据超过当前数组长度时，才会进行长度扩容，每次是原来的 1.5 倍。**
   - *(严谨一点：源码是 `oldCapacity + (oldCapacity >> 1)`，也就是旧长度 + 旧长度的一半，确实是 1.5 倍。比如 10 变 15，15 变 22)*。



#### LinkedList实现类

##### **特点：**查询慢，增删快

1. 元素有序（依照元素添加顺序）；
2. 元素可以重复；
3. 无索引；
4. 线程不安全；
5. 数据结构是双向链表；

##### 查询首尾

``` java
System.out.println(list.getFirst()); // 输出链表的头元素
System.out.println(list.getLast()); // 输出链表的最后一个元素
```

##### 头部添加

和 js 的 `unshift`，不过没有返回值;如果需要返回值可以用 **push**；

``` java
public void addFirst(E e);
list.addFirst("a");
```

#####  末尾新增

和 js 的 `push`，不过没有返回值;

``` java
list.addLast("a");
```

##### 头部删除

和 js 的 `shift`，不过没有返回值; 如果需要返回值可以用 **pop**；

``` java
list.removeFirst("a");
```

##### 末尾删除

和 js 的 `pop`，不过没有返回值;

``` java
list.removeLast("a");
```

##### push和pop栈的操作

这里是对栈的模拟操作；栈的特性**先进后出**；

**push：**往第一个位置添加， **pop：**往第一位置弹出；

像是 JS 的 `unshift` 和 `shift`（头部操作）；

``` java
LinkedList<Object> list = new LinkedList<>(List.of(new String[]{"a", "b", "c"}));

list.push("e"); // 添加元素到链表的头位置，并返回 "e"

System.out.println(list); // ["e", "a", "b", "c"]
 
list.pop(); // 移除并返回链表的头元素，并返回 "e"

System.out.println(list); // ["a", "b", "c"]
```



#### Vector实现类

##### **特点：**查询快，增删慢

1. 元素有序（依照元素添加顺序）；
2. 元素可以重复；
3. 有索引；
4. 线程安全；
5. 数据结构数组；

**区别：无参构造的时候会创建一个 10 的数组，如果超过容量自动扩容 2 倍，不过也可以指定扩容值；**



#### 创建

``` java
ArrayList<String> list = new ArrayList<>();
```

#### 新增

``` java
/*
* add：新增
* */
list.add("a");


/*
* 重载add：指定索引插入元素
* 指定位置，如果索引超出集合长度会报错
* */
list.add(0, "0");


/*
* addAll：合并
* 修改原结构，A 集合对象扩充 B 集合对象的元素；
* */
list.addAll(new ArrayList<>(List.of("1", "2")));
```

#### 删除

``` java
/*
* clear：清空集合
* */
list.clear();


/*
* remove：删除
* */
list.remove("a");


/*
* removeAll：批量删除
* */
list.removeAll(List.of("1"));

/*
* 重载remove：指定索引删除元素
* 可以删除指定索引，返回被删除的元素；同样超过集合长度会报错；
*/
String removed = list.remove(0);
System.out.println(removed); // a
System.out.println(list); // [b, c]
// 需要注意，如果要删除指定的元素，那么需要通过包装类的方式装箱
list.remove(Integer.valueOf(2)); // 删除元素2，必须使用包装类装箱
```

#### 修改

``` java
/*
* set：返回被替换的元素，同时修改；
*/
String s = list.set(0, "x"); // 返回被替换的元素
```

#### 查询

返回获取的元素；

``` java
/*
* get：返回获取的元素；
*/
System.out.println(list.get(0));
```

#### 判断

``` java
/*
* indexOf：返回查询的索引，找不到返回-1；
*/
System.out.println(list.indexOf(0));

/*
* contains：返回 boolean，表示是否查到；
*/
list.contains("元素");
```

#### 转换

``` java
/*
* toArray() 方法
* 将集合转换为数组
* linkedList ArrayList 一致
*/
String[] array = linkedList.toArray(String[]::new);

/*
* stream() 方法
* 将集合转换为流
* linkedList ArrayList 一致
* */
Stream<String> stream = linkedList.stream();

/*
* 转 Set
* linkedList HashSet
* */
HashSet<String> set = new HashSet<>(linkedList);
LinkedHashSet<String> linkedHashSet = new LinkedHashSet<>(linkedList);
TreeSet<String> treeSet = new TreeSet<>(linkedList);
```



#### 排序

``` java
List<Integer> list = new ArrayList<>(List.of(5, 6, 1, 2, 3));

list.sort((a, b) -> a - b);
// 或者 lambda 表达式
// list.sort(Comparator.comparing(i -> i)); 升序
// list.sort(Comparator.comparing(Integer::valueOf)); 升序
// list.sort(Comparator.comparing(Integer::valueOf)); 升序
// 必须指定类型，不然 jvm 不知道, 因为 Integer.valueOf 底层有好多重载的方法
// list.sort(Comparator.comparing(Integer::valueOf).reversed()); 降序
// list.sort(Comparator.comparing((Integer i) -> i).reversed()); // 降序
System.out.println(list);

// 处理纯数字集合，不要用上面的如何方法，上面的方法用来给对象的
list.sort(Comparator.naturalOrder()); // [1, 2, 3, 5, 6] 升序
list.sort(Comparator.reverseOrder()); // [6, 5, 3, 2, 1] 降序
```

#### 循环

``` java
/*
* for 循环
* 遍历集合
* linkedList ArrayList 一致
* */
for (String s : linkedList1) {
    System.out.println(s);
}

/*
* foreach 方法
* 遍历集合
* linkedList ArrayList 一致
* */
linkedList1.forEach(System.out::println);
```



### Set接口

**Set接口**实现类有 **HashSet** ，**TreeSet**；**LinkHashSet**类继承的是HashSet；

**日常开发用的：** `HashSet`、`LinkedHashSet`、`TreeSet`，**是的，底层 100% 都是对应的 Map。**

Set 的方法大多数和 List 一样， of， add，remove，clear， contains，迭代器等等注意去掉索引的思维；

#### TreeSet实现类

##### 特点：

1. 元素可以排序（需指定排序规则，否则按自然码）；

2. 元素不重复；

3. 无索引；

4. 线程不安全；

5. 数据结构红黑树；

   

#### HashSet实现类

##### 特点：

1. 元素无序；

2. 元素不重复；

3. 无索引；

4. 线程不安全；

5. 数据结构哈希表；

   

#### LinkedHashSet类

##### 特点：

1. 元素有序；

2. 元素不重复；

3. 无索引；

4. 线程不安全；

5. 数据结构哈希表+双向链表；

   

#### 创建

``` java
// Set.of
Set<String> set = new HashSet<>(Set.of("1", "2", "3"));

// 空集合
Set<String> set = new HashSet<>();

// List.of
Set<String> set = new HashSet<>(List.of("1", "2", "3"));
```

#### 新增

``` java
Set<String> set = new HashSet<>();

set.add("a");
// 批量添加
set.addAll(List.of("b", "c"));
// List类型
set.addAll(Arrays.asList("d", "e"));

// 或者集合工具类添加
Collections.addAll(set, "f", "g");

System.out.println(set);
```

#### 删除

``` java
HashSet<String> set = new HashSet<>(List.of("a", "b", "c", "d", "e"));
// 清空集合
set.clear();

// 删除单个元素， 返回boolean值， 表示是否删除成功
set.remove("a");

// 删除多个元素，返回boolean值， 表示是否删除成功
set.removeAll(List.of("a", "b", "c"));

System.out.println(set);
```

#### 查询

``` java
/*
* size：获取集合的大小
* return: int
* */
System.out.println(set.size());
```

#### 判断

``` java
/*
* contains：查询元素是否存在
* return: boolean
* */
System.out.println(set.contains("1"));


/*
* isEmpty：判断是否为空集合
* return: boolean
* */
System.out.println(set.isEmpty());
```

#### 转换

``` java
/*
* toArray：转数组
* */
Object[] array = set.toArray();
System.out.println(Arrays.toString(array));


/*
 * 转List
 * */
ArrayList<String> arrayList = new ArrayList<>(set);
LinkedList<String> linkedList1 = new LinkedList<>(set);
System.out.println(arrayList);


/*
* 转 Stream
*/
Stream<String> stream = set.stream();
```

#### 排序

``` java
// TreeSet 排序
// 可以指定构造方法的参数进行排序
TreeSet<Person> treeSet = new TreeSet<>(Comparator.comparingInt(Person::getAge));
treeSet.add(new Person("张三", 21));
treeSet.add(new Person("李四", 20));
treeSet.add(new Person("王五", 22));
treeSet.add(new Person("赵六", 24));
System.out.println(treeSet);

// HashSet 无序
HashSet<Person> hashSet = new HashSet<>();
hashSet.add(new Person("张三", 32));
hashSet.add(new Person("李四", 41));
hashSet.add(new Person("王五", 22));
hashSet.add(new Person("赵六", 24));
// 通过 stream 排序
hashSet.stream().sorted(Comparator.comparingInt(Person::getAge)).forEach(System.out::println);

// LinkedHashSet 有序
LinkedHashSet<Person> linkedHashSet = new LinkedHashSet<>();
linkedHashSet.add(new Person("张三", 32));
linkedHashSet.add(new Person("李四", 41));
linkedHashSet.add(new Person("王五", 22));
linkedHashSet.add(new Person("赵六", 24));
// 通过 stream 排序
linkedHashSet.stream().sorted(Comparator.comparingInt(Person::getAge)).forEach(System.out::println);
```

#### 循环

``` java
/*
* for
* */
for (String s : set) {
    System.out.println(s);
}


/*
* forEach
* */
set.forEach(System.out::println);
```



#### Set存储的重复过程

**哈希值不一样，内容肯定不一样，哈希值一样，内容也有可能一样，如果不一样的时候叫哈希冲突，或者叫哈希碰撞；** 

``` java
LinkedHashSet<String> set = new LinkedHashSet<>(List.of("abc", "abc", "通话", "重地", "e"));

System.out.println("通话".hashCode() == "重地".hashCode()); // true

System.out.println(set); // [abc, 通话, 重地, e]


// 哈希值
if(!哈希值) {
  	return "存集合"
} else {
		if (!内容) {
      return "存集合"
    } else {
      "去重"
    }
}
```

如果是引用型对象去重，必须的保证该对象的 **hashCode** 和 **equals** 有重写过；





### Collections 集合工具类

`Collections` 是一个**纯静态工具类**。

``` java
List<String> list = new ArrayList<>();

/*
* addAll：批量添加
* 用来把**一堆散装元素**或者**一个数组**，一口气塞进去
*/
// 场景一：一次性塞一堆散装元素
Collections.addAll(list, "A", "B", "C");  // 结果：["A", "B", "C"]
// 场景二：把一个数组直接塞进去
String[] arr = {"D", "E"};
Collections.addAll(list, arr); // 结果：["A", "B", "C", "D", "E"]


/*
* shuffle：乱序
*/
ArrayList<Integer> list = new ArrayList<>();
Collections.addAll(list, 7, 8, 4, 6, 5, 1, 2, 3);
//        Collections.shuffle(list); // 随机排序
Collections.shuffle(list, new Random(System.currentTimeMillis())); // 随机排序


/*
* reverse：反转
*/
Collections.reverse(list);
```



### Comparator比较规则器

#### 基础提取

给对象使用，纯数字用别的

``` java
ArrayList<Order> orders = new ArrayList<>(List.of(order1, order2));

orders.sort((a, b) -> a.getPrice() - b.getPrice());
// 等于
Comparator.comparing(o -> o.getPrice());
// 等于
Comparator.comparing(Order::getPrice); // 优先
```

**stream.max** 

``` java
Order order1 = new Order(100);
Order order2 = new Order(200);
ArrayList<Order> orders = new ArrayList<>(List.of(order1, order2));

Order order = orders.stream()
      .max(Comparator.comparing((o) -> o.getPrice()))
  		.orElse(null);

// 或者
Order order = orders.stream()
      .max(Comparator.comparing(Order::getPrice)
  		.orElse(null);
           
// 或者
orders.stream()
  	.max(Comparator.comparing(Order::getPrice))
    .ifPresent((o) -> {
        System.out.println(o.getPrice());
    });
           
// 或者
Optional<Order> max = orders.stream()
		.max(Comparator.comparing(Order::getPrice))
           
if (max.isEmpty()) {
    System.out.println("No maximum element found");
} else {
    System.out.println("Maximum element found: " + max.get().getPrice());
}
```

#### 倒序排

``` java
// 按年龄从大到小
users.sort(Comparator.comparingInt(User::getAge).reversed());
```

#### 多条件排序

遇到“先按 A 排，如果 A 一样，再按 B 排”的需求：

```java
users.sort(
    Comparator.comparing(User::getAge)          // 第一规则：年龄升序
              .thenComparing(User::getName)     // 第二规则：年龄一样比名字
);
```

#### 数字类型

``` java
// 如果是数字类型
list.sort(Comparator.naturalOrder()); // [1, 2, 3, 5, 6] 升序
list.sort(Comparator.reverseOrder()); // [6, 5, 3, 2, 1] 降序
```



## 双列集合

### hashMap实现类

##### 特点：

1. key 无序；
2. 无索引；
3. key 唯一；
4. value 值可以重复；
5. key 和 value 都可以为 null；
6. 线程不安全；
7. 数据结构哈希表；

#### 创建

``` java
HashMap<String, Integer> map = new HashMap<>(Map.of("a", 1, "b", 2, "c", 3));
```

#### 查询

``` java
/*
* get：获取值
*/ 
System.out.println(map.get("a")); 


/*
* values：返回 Collection 集合
*/
Collection<Integer> values = map.values();
// 转 List
ArrayList<Integer> list = new ArrayList<>(values);


/*
* keySet：keys 返回 Set 集合
*/
Set<String> stringSet = map.keySet();


/*
* entrySet：获取值, 返回 Map.Entry Set集合
*/
Set<Map.Entry<String, Integer>> entries = map.entrySet();// [a=1, b=2, c=3]


/*
* getOrDefault：获取值, 如果 key 不存在则返回默认值
*/
System.out.println(map.getOrDefault("a", 100));
```

#### 新增or更新

``` java
HashMap<String, Integer> map = new HashMap<>(Map.of("a", 1, "b", 2, "c", 3));

/*
* put：首先会判断 key 是否存在，如果存在则覆盖，如果不存在则添加
*/
map.put("a", 100);


/*
* replaceAll：会遍历 map 中的每一个 key-value 对并进行替换
*/
map.replaceAll((key, value) -> {
    if (key.equals("a")) {
        return 100;
    }
    return value;
});


/*
* putAll：批量存
*/
map.putAll(Map.of("b", 2, "c", 3));

// 其他的了解
```

#### 删除

```` java
// 清除
map.clear();


// 删除
map.remove("a");
````

#### 判断

``` java
/*
* containsKey：判断 key 是否存在
*/ 
System.out.println(map.containsKey("a"));


/*
* containsValue：判断 value 是否存在
*/ 
System.out.println(map.containsValue(1));


/*
* isEmpty：判断是否为空
*/ 
System.out.println(map.isEmpty()); // false
```

#### 遍历

``` java
Map<String, Integer> map = new HashMap<>(Map.of("a", 1, "b", 2, "c", 3));

// for 遍历
for (Map.Entry<String, Integer> entry : map.entrySet()) { // Map.Entry() 是 Map 的内部接口，主要有两个方法 getKey 和 getValue
    System.out.println(entry); // a=1
    System.out.println(entry.getKey() + " " + entry.getValue()); // a 1
}


// forEach 遍历
map.forEach((key, value) -> System.out.println(key + " " + value)); // a 1
}
```

### LinkedHashMap子类

#### 特点：

1. key 有序；
2. 无索引；
3. key 唯一；
4. value 值可以重复；
5. key 和 value 都可以为 null；
6. 线程不安全；
7. 数据结构哈希表+双向链表；

**使用方式和 HashMap 的方式；**

既要极致的查询速度（哈希表），又要保证**放进去是什么顺序，拿出来就是什么顺序**。比如做简单的购物车、最近浏览记录。



### TreeMap实现类

##### 特点：

1. key 可以排序（需指定排序规则，默认自然排序）；
2. 无索引；
3. key 唯一；
4. value 值可以重复；
5. key 和 value 都可以为 null；
6. 线程不安全；
7. 数据结构红黑树；

**使用方式和 HashMap 的方式大多数一致；**

#### 构造

``` java
/*
* 将 key 按照自然排序（ASCII 码）
*/
new TreeMap();

/*
* 将 key 按照指定规则排序 
*/
TreeMap(Comparator<? super K> comparator)
```



### HashTable实现类

用法和 **HashMap** 一致；

区别：

 **HashTable线程安全，key 和 value 都不能存储 null；**

#### 特点：

1. key 无序；
2. 无索引；
3. key 唯一；
4. value 可重复；
5. key 和 value 不可以为 null；
6. 线程安全；
7. 数据结构哈希表；



#### Properties子类

**特点：继承父类的特点，其中它最大的特点：key 和 value 必须是 String；**



**场景：**

用于配置文件，比如 env 数据；



##### 特有的方法

``` java
Properties properties = new Properties();

// put 方法可以用来添加键值对
properties.put("key1", "value1");

/*
* setProperty
* 方法可以用来添加键值对，键和值都是字符串
* */
properties.put("key2", "value2");
/*
* getProperty
* 方法可以用来获取键对应的值，键和值都是字符串；
*
* getProperty
* 方法可以用来获取键对应的值，键和值都是字符串，如果是通过父类的 put 方法添加非 String value 值，那么会返回 null；
* */
// 比如
Person person = new Person("张三", 18);
properties.put("key3", person);
// 输出 null
System.out.println(properties.getProperty("key3"));
// 必须通过 get 方法来获取
System.out.println(properties.get("key3"));

/*
* stringPropertyNames
* 方法可以用来获取所有的键，返回一个 Set 集合，键的类型是 String
* */
Set<String> stringSet = properties.stringPropertyNames();
for (String strKey : stringSet) {
    System.out.println(properties.getProperty(strKey)); // 通过 properties.getProperty 方法获取值
}
```

配置

``` java
try {
    // 类加载器
    InputStream resourceAsStream = DevDome01Test.class.getClassLoader().getResourceAsStream("dev.properties");

    Properties properties = new Properties();

    // 加载属性文件
    properties.load(resourceAsStream);

    // 获取属性值
    String devDbUrl = properties.getProperty("DEV_NAME");
    System.out.println(devDbUrl);

    // 修改属性值， 并没有写入到文件，所以只是临时修改
    properties.setProperty("DEV_NAME", "devDbUrl");
    System.out.println(properties.getProperty("DEV_NAME"));
} catch (Exception e) {
    e.printStackTrace();
}
```



# 泛型

为了统一数据类型，如果是基础数据类型必须使用包装类；



### 自定义

``` java
@Data
@AllArgsConstructor
@NoArgsConstructor
public class Order01<T extends String> {
    private T orderName;
}

// 测试类
Order01<String> order01 = new Order01<>("hello");
System.out.println(order01.getOrderName());
```



### 上限和下限

 ``` java
 public static void get1(ArrayList<?> list) // 可以传递任意类型
 
 public static void get1(ArrayList<? extends Number> list) // 可以Number本类以及Number的子类
   
 public static void get1(ArrayList<? super Number> list) // 可以Number本类以及Number的父类
 ```



# 哈希表

jdk8 之前是数组+链表；

jdk8 之后是数组+链表+红黑树（提高查询效率）；



## 存数据的过程

哈希表存数据的过程（**保证元素的唯一性**），先比较哈希值，再比较内容，

1. 哈希值不一样，存储；
2. 哈希值一样，内容不一样，存储；
3. 哈希值一样，内容一样，重复，不存储；



## 存储细节

1. 哈希表中的**数组默认长度 16**，但是是在第一次 put 的时候，底层才会创建一个长度 16 的数组；
2. 哈希表底层有一个**默认的加载因子 0.75F**，代表的是数组存储达到百分之 75%（概率） 的时候就要扩容；
3. 每次**扩容 2 倍**，**链表长度达到 8** 并且**数组容量大于等 64** 是，链表会转为红黑树，否则看数组长度是否达到 64，不够就扩容；
4. 如果在同一个索引下删除元素，**元素小于等于 6** 了，红黑树会自动转回链表；

``` java
[
  Node {
    text: "内容A",
    next: Node("内容1", Node("内容2", Node("内容3", Node("内容4"))))
  },
  Node("内容B")
]
```

### 速记

**第一次 put 才建数组(16)；元素到 12(16 × 0.75 = 12) 扩容(×2)；链表到 8 看数组，≥64 树化，<64 扩容；树节点 ≤6 退回链表。**



### HashMap/HashSet无序问题

> HashMap/HashSet 无序，是因为元素通过 `hashCode` 散列定位到数组桶下标，遍历时按数组下标从 0 到末尾走，和插入先后无关；桶内冲突才挂链表或转红黑树，桶内顺序也不保证全局插入顺序。
>
> 简单讲：遍历时，按数组下标0遍历；



> LinkedHashMap 在 HashMap 基础上额外维护了一条全局双向链表，专门记录插入/访问顺序，遍历时沿着这条链走，所以有序。
>
> 简单讲：遍历时，按双向链表遍历；



# JDBC

java 的大多数 ORM 的底层都是它

关系型数据库的统一标准

``` java
package com.zjw.a;

import org.junit.Test;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.util.ArrayList;

public class Dome02Test {
    @Test
    public void insertTest01() throws Exception {
        // 1. 获取连接
        Connection connection = JDBCUtils.getConnection();
        // 2. 创建 sql
        String sql = "insert into category (name) values (?)";
        if (connection != null) {
            // 3. 创建预编译对象
            PreparedStatement preparedStatement = connection.prepareStatement(sql);
            // 4. 设置参数
            preparedStatement.setString(1, "测试");
            // 5. 执行
            preparedStatement.executeUpdate();
            // 6. 关闭连接
            JDBCUtils.close(connection, preparedStatement, null);
        }
    }
    @Test
    public void updateTest02() throws Exception {
        // 1. 获取连接
        Connection connection = JDBCUtils.getConnection();
        // 2. 创建 sql
        String sql = "update category set name = ? where id = ?";
        if (connection != null) {
            // 3. 创建预编译对象
            PreparedStatement preparedStatement = connection.prepareStatement(sql);
            // 4. 设置参数
            preparedStatement.setString(1, "测试");
            preparedStatement.setInt(2, 1);
            // 5. 执行
            preparedStatement.executeUpdate();
            // 6. 关闭连接
            JDBCUtils.close(connection, preparedStatement, null);
        }
    }
    @Test
    public void deleteTest03() throws Exception {
        // 1. 获取连接
        Connection connection = JDBCUtils.getConnection();
        // 2. 创建 sql
        String sql = "delete from category where id = ?";
        if (connection != null) {
            // 3. 创建预编译对象
            PreparedStatement preparedStatement = connection.prepareStatement(sql);
            // 4. 设置参数
            preparedStatement.setInt(1, 1);
            // 5. 执行
            preparedStatement.executeUpdate();
            // 6. 关闭连接
            JDBCUtils.close(connection, preparedStatement, null);
        }
    }
    @Test
    public void queryTest04() throws Exception {
        // 1. 获取连接
        Connection connection = JDBCUtils.getConnection();
        // 2. 创建 sql
        String sql = "select * from category where id = ?";
        if (connection != null) {
            // 3. 创建预编译对象
            PreparedStatement preparedStatement = connection.prepareStatement(sql);
            // 4. 设置参数
            preparedStatement.setInt(1, 1);
            // 5. 执行
            ResultSet resultSet = preparedStatement.executeQuery();

            ArrayList<String> strings = new ArrayList<>();

            while (resultSet.next()) {
                strings.add(resultSet.getString("name"));
                System.out.println(resultSet.getInt("id") + "\t" + resultSet.getString("name"));
            }

            System.out.println(strings);
            // 6. 关闭连接
            JDBCUtils.close(connection, preparedStatement, null);
        }
    }
    @Test
    public void batchTest05() throws Exception {
        // 1. 获取连接
        Connection connection = JDBCUtils.getConnection();
        // 2. 创建 sql
        String sql = "insert into category (name) values (?)";
        if (connection != null) {
            // 3. 创建预编译对象
            PreparedStatement preparedStatement = connection.prepareStatement(sql);

            // 4. 设置参数
            for (int i = 0; i < 1000; i++) {
                // 4.1 设置参数
                preparedStatement.setString(1, "测试" + i);
                // 4.2 添加到批处理
                preparedStatement.addBatch();
            }
            // 5. 执行批处理
            preparedStatement.executeBatch();
            // 6. 关闭连接
            JDBCUtils.close(connection, preparedStatement, null);
        }
        
    }
}

```

连接池

``` java
package com.zjw.a;

import com.alibaba.druid.pool.DruidDataSourceFactory;

import javax.sql.DataSource;
import java.io.InputStream;
import java.sql.Connection;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.Properties;

public class JDBCUtils {
    private static DataSource dataSource;

    static {
        try {
            Properties properties = new Properties();
            InputStream in = JDBCUtils.class.getClassLoader().getResourceAsStream("druid.properties");
            properties.load(in);
            // 加载druid.properties文件，并解析
            dataSource = DruidDataSourceFactory.createDataSource(properties);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
		// 每次是从池里借一个已经建好的连接，避免每次都要重新创建链接和销毁链接等开销；
    public static Connection getConnection() {
        try {
          	// 从池队列取一个 Connection → 直接返回
            return dataSource.getConnection();
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return null;
    }
		// 用完 close() 不是真关，是还回池里。下次别人直接借走，不重新建。
    public static void close(Connection connection, Statement statement, ResultSet resultSet) {
        if (connection != null) {
            try {
                connection.close();
            } catch (SQLException e) {
                e.printStackTrace();
            }
        }
        if (statement != null) {
            try {
                statement.close();
            } catch (SQLException e) {
                e.printStackTrace();
            }
        }
        if (resultSet != null) {
            try {
                resultSet.close();
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
    }
}

```

配置表

``` properties
# 驱动
driver=com.mysql.cj.jdbc.Driver
# URL
url=jdbc:mysql://localhost:3306/domesql03?rewriteBatchedStatements=true
# 用户名
username=root
# 密码
password=12345678
# 初始连接数
initialSize=5
# 最大连接数
maxActive=20
# 最大等待时间
maxWait=50000
```

### Statement 和 PreparedStatement 的区别

**`Statement` 是把 SQL 拼成完整字符串再执行，适用于一般执行 DDL 等操作；`PreparedStatement` 是先写带 `?` 的 SQL 模板，再把参数单独传进去。**



### 连接池

**连接池 = 连接复用。提前建好、借还循环、代理改写 `close()`（close 并不销毁，只做归还）。JDBC 管“怎么执行 SQL”，连接池管“连接从哪来、怎么复用”。**

**DriverManager 每次都要建立链接，以及用完真关闭，连接池每次借和还。**





# 反射

反射是 java 提供的一种机制；反射偏低层；为了灵活操作对象，

**Java 是静态类型、静态编译到字节码，再由 JVM 运行时 JIT 编译执行；反射就是给“编译期定死”留的运行时活口。**

其他的对象

``` java
class 文档： Class 对象；

构造方法： Constructor 对象；

属性：Field 对象

成员方法：Method 对象；
```

反射概述：解刨 class 对象的技术；

​	a. 解刨属性；

​	b. 解刨构造方法；

​	c. 解刨方法；



反射是解刨 class 对象，能解刨属性、构造、方法；

## 获取class类

### 方式一：Objec.getClass方法

不通用

``` java
Person person = new Person("zjw", 18);

Class<? extends Person> aClass = person.getClass();
System.out.println(aClass);
```

### 方式二：静态属性class

jvm 为基本类型以及引用类型都默认提供一个共同的静态属性

``` java
int.class, String.clsss, 自定义对象 Person.class;
```

``` java
System.out.println(Person.class);
```

### 方式三：Class类中的 ForName方法

最通用的写法

``` java
try {
  	// 这一步相当于 是 Person类
    Class<?> aClass = Class.forName("com.zjw.ref.Person");
    System.out.println(aClass);
} catch (ClassNotFoundException e) {
    e.printStackTrace();
}
```

``` java
public void test() throws Exception {
    Properties properties = new Properties();
    InputStream in = AClassTest.class.getClassLoader().getResourceAsStream("getclass.properties");
    properties.load(in);
    String classname = properties.getProperty("classname");
    System.out.println(classname);
}

// getclass.properties
classname=com.zjw.ref.Person

```

## 构造方法

``` java
public void test() throws Exception {
  	// 这一步相当于 是 Person类
    Class<?> aClass = Class.forName("com.zjw.ref.Person");
  
  	// 获取所有的构造方法
    Constructor<?>[] constructors = aClass.getDeclaredConstructors();
    for (Constructor<?> constructor : constructors) {
        System.out.println(constructor);
    }

    /*
     * getDeclaredConstructor() 获取无参构造方法
     * getDeclaredConstructor(String.class)  获取有参构造方法，至于是哪个构造方法，取决于参数类型
     * */
    Constructor<?> constructor01 = aClass.getDeclaredConstructor(String.class);
    System.out.println(constructor01); // private com.zjw.ref.Person(java.lang.String)

    Constructor<?> constructor02 = aClass.getDeclaredConstructor(String.class, int.class);
    System.out.println(constructor02); // public com.zjw.ref.Person(java.lang.String,int)

    Constructor<?> constructor03 = aClass.getDeclaredConstructor();
    System.out.println(constructor03); // public com.zjw.ref.Person()
}

```

### new

``` java

/*
* newInstance()  相当于 new对象
* */
// Person person = (Person)constructor01.newInstance("zhangsan"); // 相当于 new person("zhangsan");
Person person = (Person)constructor02.newInstance("zhangsan", 18); // 相当于 new person("zhangsan", 18);
// Person person = (Person)constructor03.newInstance(); // 相当于 new person();
System.out.println(person);
```

修改私有权限

``` java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class Person {
    private String name;
    private int age;
		// 私有构造，无法通过 new 创建
    private Person(String name) { 
        this.name = name;
    }

    private void show() {
        System.out.println("show");
    }
}


public void test02() throws Exception {
    Class<Person> personClass = Person.class;

    Constructor<Person> constructor = personClass.getDeclaredConstructor(String.class);
		
  	// 设置构造方法可访问, 解除私有权限
    constructor.setAccessible(true);

    Person person = constructor.newInstance("zhangsan");

    System.out.println(person);
}
```

## 方法

### 获取所有方法

``` java
public void test() throws Exception {
    Class<?> person = Class.forName("com.zjw.ref.Person");

    // 获取所有的方法
    Method[] declaredMethods = person.getDeclaredMethods();
    for (Method declaredMethod : declaredMethods) {
        System.out.println(declaredMethod);
    }
    // public java.lang.String com.zjw.ref.Person.getName()
    // public boolean com.zjw.ref.Person.equals(java.lang.Object)
    // public java.lang.String com.zjw.ref.Person.toString()
    // public int com.zjw.ref.Person.hashCode()
    // public void com.zjw.ref.Person.setName(java.lang.String)
    // private void com.zjw.ref.Person.show()
    // protected boolean com.zjw.ref.Person.canEqual(java.lang.Object)
    // public int com.zjw.ref.Person.getAge()
    // public void com.zjw.ref.Person.setAge(int)
}
```

### 执行方法

``` java
public void test() throws Exception {
    Class<?> person = Class.forName("com.zjw.ref.Person");
    /*
     * getDeclaredMethod: 获取指定名称的方法
     * */
    Method getAgeMethod = person.getDeclaredMethod("getAge");
    Method setAgeMethod = person.getDeclaredMethod("setAge", int.class);
    // 创建对象 相当于 ne Person("张三", 18);
    Person object = (Person) person.getDeclaredConstructor(String.class, int.class).newInstance("张三", 18);
    /*
     * invoke: 调用方法
     * */
    // 调用方法
    System.out.println(getAgeMethod.invoke(object)); // 18

    setAgeMethod.invoke(object, 20);
    System.out.println(getAgeMethod.invoke(object)); // 20
}
```

### 解除权限方法

``` java
public void test() throws Exception {
    Class<?> person = Class.forName("com.zjw.ref.Person");
    /*
    * 反射访问私有方法
    * */
    Method showMethod = person.getDeclaredMethod("show");
    Object object = person.getDeclaredConstructor(String.class, int.class).newInstance("张三", 18);
    // 暴力解除私有方法的访问限制
    showMethod.setAccessible(true);
    showMethod.invoke(object);
}
```

## 属性

### 获取所有属性

``` java
public void test() throws Exception {
    Class<?> person = Class.forName("com.zjw.ref.Person");
    Field[] fields = person.getDeclaredFields();

    for (Field field : fields) {
        System.out.println(field);
    }
    // private java.lang.String com.zjw.ref.Person.name
    // private int com.zjw.ref.Person.age
}
```

### 取值

``` java
public void test() throws Exception {
    Class<?> person = Class.forName("com.zjw.ref.Person");
    Field nameField = person.getDeclaredField("name");

    // new 对象
    Object object = person.getDeclaredConstructor(String.class, int.class).newInstance("张三", 18);

    // 暴力破坏
    nameField.setAccessible(true);

    // 获取 name 字段的值
    System.out.println(nameField.get(object));
}
```

# 注解

``` java
1.引用数据类型:
  类 数组 接口 枚举 注解 Record
      
2.jdk1.5版本出现的->一个引用数据类型
       和类,接口,枚举是同一个层次的
     
       引用数据类型:类 数组  接口 枚举 注解  Record
3.作用:
        说明:对代码进行说明,生成API文档
            
        检查:检查代码是否符合条件   @Override(会用) @FunctionalInterface 
            
        分析:对代码进行分析,起到了代替配置文件的作用(会用)
            
4.JDK中的注解:
        @Override  ->  检测此方法是否为重写方法
           jdk1.5版本,支持父类的方法重写
           jdk1.6版本,支持接口的方法重写
        @Deprecated -> 方法已经过时,不推荐使用
                       调用方法的时候,方法上会有横线,但是能用
        @SuppressWarnings->消除警告  @SuppressWarnings("all")
```

注解注意事项:
      1.空注解可以直接使用->空注解就是注解中没有任何的属性
      2.不同的位置可以使用一样的注解,但是同样的位置不能使用一样的注解
      3.使用注解时,如果此注解中有属性,注解中的属性一定要赋值,如果有多个属性,用,隔开
        如果注解中的属性有数组,使用{}
      4.如果注解中的属性值有默认值,不用重新赋值,反之必须赋值
      5.如果注解中只有一个属性,并且属性名叫value,那么使用注解的时候,属性名不用写,直接写值
        (包括单个类型,还包括数组)

```java
@Deprecated // 标识过时，还是可以使用

@SuppressWarnings("all") // 禁用所有警告
```

## 自定义注解

``` java
package com.zjw.ref;

import org.junit.Test;

@Book(bookName = "Java", bookAuthor = {"zjw"}, bookPrice = 100, count = 10)
@Book1("Java")
public class DomeTest {
    @Test
    public void test() throws Exception {
        Student student = new Student();

        student.study();
    }
    @Book(bookName = "Java", bookAuthor = {"zjw1"}, bookPrice = 1000)
    public void test1() {}
}

```

### 解析

后面的基本上是由框架解析的；

注解的解析涉及到反射；`AnnotatedElement 接口` 它的实现类都是反射相关的对象类；

**手动解析：**

``` java
public void test() throws Exception {
    Class<?> Dome = Class.forName("com.zjw.ref.Dome");
    // 如果此元素上存在指定类型的注释，则返回true，否则返回false。这种方法主要是为了方便地访问标记注释而设计的
    boolean b = domeTest.isAnnotationPresent(Book.class);

    if (b) {
        Book book = Dome.getAnnotation(Book.class); // 获取注解

        // 获取注解的属性值
        System.out.println(book.bookName());
        System.out.println(Arrays.toString(book.bookAuthor()));
        System.out.println(book.bookPrice());
    }
}

@Book(bookName = "Java", bookAuthor = {"zjw", "lyq"}, bookPrice = 100, count = 120)
public class Dome {
    public void test() throws Exception {
    }
}


// 注解的元素类型只能是八种基本数据类型，String 类型， Class 类型， 枚举类型，注解类型，以上类型的一维数组
// 注解的属性都是一个一个的抽象方法，但是使用的时候和属性的方式一样；
@Retention(RetentionPolicy.RUNTIME)
public @interface Book {
    String bookName();
    String[] bookAuthor();
    double bookPrice();
    int count() default 10;
}

```

### 元注解

``` java
1.概述:管理注解的注解
2.从哪些方面管理呢:
  a.管理注解的使用位置
  b.管理注解的生命周期
3.常用的元注解:
  @Target:管理注解的使用位置: ElementType[] value()
      a.ElementType:是一个枚举
        TYPE:控制注解能在类上使用
        FIELD:控制注解能在属性上使用
        METHOD:控制注解能在方法上使用
        PARAMETER:控制注解能在参数上使用
        CONSTRUCTOR:控制注解能在构造上使用  
            
  
  @Retention:管理注解的生命周期:RetentionPolicy value()
      a.RetentionPolicy:是一个枚举  
        SOURCE:控制注解能在源码中出现
        CLASS:控制注解能在class文件中出现
        RUNTIME:控制注解能在内存中出现
```

# 数据结构

## 栈

先进后出，

## 队列

先进先出，

## 数组

查询快有索引，根据索引快速定位，增删慢，原因定长，

## 链表

查询慢，增删快，

1. 单向链表：一个节点由两部分构成，第一部分数据域（放数据），第二部分指针域（存下一个节点地址），集合底层如果使用单向链表，不保证元素有序；

2. 双向链表：指针域（存上一个节点地址），数据域（放数据），指针域（存下一个节点地址），能保证有序；

# SpringBoot

IOC：

控制反转，对Bean 生命周期进行管理；

AOP：

将非业务代码（事务、日志、数据校验）和业务代码分离解耦；



3.5.10POM 配置

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <!-- 继承spring-boot父项目：所有 spring 项目都要继承 -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.10</version>
        <relativePath/> <!-- lookup parent from repository -->
    </parent>

    <!-- maven项目自己项目的坐标 -->
    <groupId>com.zjw</groupId>
    <artifactId>demo10</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <!-- 项目名称 -->
    <name>demo10</name>
    <!-- 项目描述 -->
    <description>demo10</description>

    <!-- 项目属性 -->
    <properties>
        <java.version>17</java.version>
    </properties>

    <!-- 项目依赖：子模块都继承父项目的依赖 -->
    <dependencies>
        <!--
            spring-boot-starter-web： 场景启动器（包含 web 项目所需的所有依赖）。

            包含了很多的启动器，比如有：
                tomcat：tomcat 服务器
                Jackson组件：JSON工具
                spring-web：web 依赖
                spring-webmvc：webmvc 依赖
        -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        <!--
         spring-boot-starter-test: 测试启动器，集成了 JUnit 框架，进行单元测试。
         -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

</project>

```

## 核心注解

### @RequestMapping

声明一个路径映射，用于客户端访问。

#### 精确匹配

``` java
@RequestMapping("/user")

@GetMapping(value = {"/list"})
```

#### 模糊匹配

``` java
@RequestMapping("/user/*") // 只能匹配单层 /user/a

@RequestMapping("/user/**") // 能匹配多层 /user/a/b/c
```



#### 完整路径

如果类+方法都添加 **路径映射** 则，路由规则 是父路径+ 子路径

``` java
@RestController
@RequestMapping("/user")
public class SysUserController {
    @GetMapping(value = {"/list"}) // 访问 /user/list
    public List<SysUser> findSysUserList() {}
```



#### 请求限制

``` java
@RestController
@RequestMapping("/user")
public class SysUserController {
  	// 可以 get 请求也可以 post 请求
    @RequestMapping(value = "/list", method = { RequestMethod.GET, RequestMethod.POST }) 
    public List<SysUser> findSysUserList() {}
```



#### 简化注解

``` java
@GetMapping // 声明一个 Get 路径映射，用于客户端访问。
@PostMapping // 声明一个 Post 路径映射，用于客户端访问。
@PutMapping // 声明一个 Put 路径映射，用于客户端访问。
@DeleteMapping // 声明一个 Delete 路径映射，用于客户端访问。
```



### @Controller

声明一个控制器，并对象纳入 IOC 容器里被管理。

``` java
@Controller
public class HelloController {
}
```

声明路径

```java
@Controller
@RequestMapping("/demo") // 父路径
public class HelloController {
  	@ResponseBody
    @RequestMapping(value = "/hello", method = RequestMethod.GET)
    public String hello() {
        return "hello world";
    }
}
```

访问路径 **http://127.0.0.1:8080/demo/hello** 



#### RestController控制器

包含了 `Controller` + `ResponseBody`，否则每个请求方法，都要加。

``` java
package com.zjw.demo10.controller;

import org.springframework.web.bind.annotation.*;

@RestController // 声明一个控制器，并对象纳入 IOC 容器里被管理。 包含了 Controller + ResponseBody，否则每个请求方法 都要
@RequestMapping("/demo") // 声明一个父路径映射
public class HelloController {
    /*
     * 声明一个路径映射，用于客户端访问。
     *
     * method = RequestMethod.GET 表示只响应 GET 请求
     * */
    @RequestMapping(value = "/hello", method = RequestMethod.GET)
    public String hello() {
        return "hello world";
    }

    /*
     * 相当于 @RequestMapping(value = "/get", method = RequestMethod.GET)
     * */
    @GetMapping(value = "/get")
    public String hi() {
        return "hi world";
    }

    /*
     * 相当于 @RequestMapping(value = "/post", method = RequestMethod.POST)
     * */
    @PostMapping(value = "/post")
    public String post() {
        return "post world";
    }

    /*
     * 相当于 @RequestMapping(value = "/put", method = RequestMethod.PUT)
     * */
    @PutMapping(value = "/put")
    public String put() {
        return "put world";
    }

    /*
     * 相当于 @RequestMapping(value = "/delete", method = RequestMethod.DELETE)
     * */
    @DeleteMapping(value = "/delete")
    public String delete() {
        return "delete world";
    }
}
```



### @RequestParam

请求参数

#### 是否必填

默认是 `true`；

``` java
public List<SysUser> findSysUserList(@RequestParam(required = true) String phone, Integer status) 
```



#### 参数重命名

```java
public List<SysUser> findSysUserList(@RequestParam("aliasPhone") String phone, Integer status) 
```



#### 默认值

``` java
public List<SysUser> findSysUserList(@RequestParam(defaultValue = "13400001111") String phone, Integer status) 
```



#### 多参数

这种，默认会通过 set 去设置参数；

``` java
public List<SysUser> findSysUserList(
        SysUser sysUser
) {
    return data.listUsers(sysUser.getUsername(), sysUser.getPhone(), sysUser.getStatus());
}
```



### @PathVariable

路径参数

``` java
@GetMapping(value = "/detail/{userId}") // userId 和 id 不一样，则必须要注解声明
public SysUser getSysUserDetail(@PathVariable(value = "userId") Long id) {
    return SysUserDataUtil.getUserById(id);
}
@GetMapping(value = "/detail/{id}") // 一样则，可以免写
public SysUser getSysUserDetail(@PathVariable Long id) {
    return SysUserDataUtil.getUserById(id);
}
```



#### 必填

默认 `true`

``` java
public SysUser getSysUserDetail(@PathVariable(value = "userId", required = true) Long id) {
    return SysUserDataUtil.getUserById(id);
}
```





### @RequestBody

**把 HTTP 请求体（body）里的内容，读出来并转换成 Java 对象。一般用于 Post 和 Put， Get 和 Delete 不要用。**

HTTP 请求分两部分：

```text
POST /users HTTP/1.1
Content-Type: application/json

{"username":"张三","password":"123456"}
```

上面空行**之后**的 `{"username":"张三",...}` 就是**请求体**。

`@RequestBody` 告诉 Spring：

> 把这个请求体按 `Content-Type`（比如 JSON）反序列化成 `SysUser` 对象，塞进参数里。

```java
@PostMapping("/user")
public SysUser add(@RequestBody SysUser sysUser) {
    // sysUser 已经从 JSON 转好了
}
```

没有 `@RequestBody`，Spring 不会去读请求体，`sysUser` 会是空对象或绑定失败。



###  @ResponseBody
告诉 Spring：这个方法的返回值，直接作为 HTTP 响应体写出去，不要当成页面名去找视图。
不加 @ResponseBody，默认会当成页面名去找视图。
```java
@GetMapping("/hello")
public String hello() {
    return "222";
}
```
Spring 默认把 "222" 当成**视图名**，去查找 222.html / 222.jsp。找不到就报错，浏览器看不到 "222"。

```java
@GetMapping("/hello")
@ResponseBody
public String hello() {
return "222";
}
```
Spring 不再找视图，直接把 "222" 写进响应体。浏览器显示 222。

返回对象时，Spring 会用 HttpMessageConverter 把它转成 JSON：

```java
@GetMapping("/user")
@ResponseBody
public SysUser getUser() {
return new SysUser(); // 自动转成 JSON
}
```

它和 **@RestController** 的关系
```text
@RestController = @Controller + @ResponseBody

```
`@Controller`：方法返回值默认当视图名。

`@Controller` + 方法加 `@ResponseBody`：只有这个方法直接输出。

``@RestController``：整个类所有方法都直接输出，等于每个方法都加了` @ResponseBody`。

**forward**:、**redirect**: 是特殊前缀，Spring 认识，所以转发/重定向方法不能加 **@ResponseBody**，否则会被当成普通字符串输出，不跳转。

```java
@GetMapping("/to1")
public String to1() {
    return "forward:/user/to2"; // 不要加 @ResponseBody
}
```

### @RequestHeader

用来**读取 HTTP 请求头（header）里的值**，和 `@RequestParam` 类似，只是数据来源不同。

请求头长这样：

```text
GET /users HTTP/1.1
Host: localhost:8080
Authorization: Bearer xxx
Content-Type: application/json
X-Request-Id: abc123
```



Controller 里取：

```java
@GetMapping("/users")
public List<SysUser> list(
        @RequestHeader("Authorization") String auth,
        @RequestHeader("X-Request-Id") String requestId) {
    ...
}
```

Spring 会按 header 名把值塞进参数。





### HttpServletRequest

`HttpServletRequest` 是 **Servlet 规范里的对象，代表“当前这一次 HTTP 请求”**。请求进来时，Tomcat 会创建一个 `HttpServletRequest` 实例，里面装着这次请求的所有信息，然后一路传给你的代码。

```java
@GetMapping("/demo")
public String demo(HttpServletRequest request) {
    // 请求方法
    String method = request.getMethod();          // GET / POST

    // 请求 URL 和路径
    String url = request.getRequestURL().toString();
    String uri = request.getRequestURI();         // /demo
    String query = request.getQueryString();      // a=1&b=2

    // 请求头
    String auth = request.getHeader("Authorization");
    String ua = request.getHeader("User-Agent");

    // 查询参数 ?a=1&b=2
    String a = request.getParameter("a");
    String[] bs = request.getParameterValues("b");

    // 请求体（原始流，一般不用手读）
    // request.getInputStream()

    // Session
    HttpSession session = request.getSession();
    session.setAttribute("user", "张三");

    // Cookie
    Cookie[] cookies = request.getCookies();

    // 客户端 IP
    String ip = request.getRemoteAddr();

    return "ok";
}
```

### @RestControllerAdvice
Spring 提供的异常处理注解，用于全局处理异常。
```java
@RestControllerAdvice
public class GlobalExceptionHandler { ... }

```

默认对所有 Controller生效，不管你是 @Controller 还是 @RestController。

可以缩小范围：

```java
// 只处理某个包下的 Controller
@RestControllerAdvice(basePackages = "com.example.user.controller")

// 只处理指定 Controller 类
@RestControllerAdvice(assignableTypes = {UserController.class, OrderController.class})

// 只处理带某个注解的 Controller
@RestControllerAdvice(annotations = RestController.class) {}
```
基本就是：**方法、URL、参数、头、body、session、cookie、IP** 全在里面。


`@ControllerAdvice`：全局异常处理/增强，但方法返回值`默认当视图名`，适合返回页面的老项目。

`@RestControllerAdvice`：多一个 `@ResponseBody`，方法返回值直接写`响应体`，通常转 `JSON`，适合前后端分离。

### HttpServletResponse

```java
@RestController
@RequestMapping("/user")
public class SysUserController {
    @GetMapping("/a")
    public void a(HttpServletResponse response, HttpServletRequest request) throws Exception {
        response.setContentType("text/plain;charset=UTF-8");
        response.getWriter().write("返回一个文本...");
    }
}

```

### ResponseEntity
Spring 提供的**响应包装器**，让你在返回 body 的同时，控制 HTTP 状态码、响应头。它代表整个 HTTP 响应。

```java
ResponseEntity.status(HttpStatus.CREATED)   // 状态码
.header("X-Trace-Id", "abc")        // 响应头
.body(user);                        // 响应体
```
对应 HTTP 响应的：状态行、头、body。

用 `HttpHeaders` 批量设置：
```java
HttpHeaders headers = new HttpHeaders();
headers.set("X-Trace-Id", "abc123");
headers.setContentType(MediaType.APPLICATION_JSON);
headers.setCacheControl("no-cache");
headers.set("X-Tenant-Id", "t001");

return new ResponseEntity<>(user, headers, HttpStatus.OK);
```

配合自定义 **Result**

```java
@GetMapping("/user/{id}")
public ResponseEntity<Result<SysUser>> get(@PathVariable Long id) {
   SysUser user = userService.getById(id);
   if (user == null) {
   return ResponseEntity.ok()
        .body(Result.fail(40401, "用户不存在")); // HTTP 200，业务码错误
   }
   return ResponseEntity.ok()
      .header("X-Trace-Id", "abc")
      .body(Result.ok(user));
}
```

## 转发与重定向

### 转发
**特点：**
服务器内部，同一个请求，浏览器地址相同；
```java

@Controller // 最转发必须用 Controller ，而不是 RestController， 是 @Controller 和 @ResponseBody 的结合体。它会让所有方法的返回值都直接作为响应体（数据）输出给浏览器，而不会交给视图解析器去处理跳转逻辑。
@RequestMapping("/user")
public class SysUserController {

    @GetMapping("/to1")
    public String getTo1() {
        return "forward:/user/to2";
    }
    @GetMapping("/to2")
    @ResponseBody // Controller有个规矩，成员方法返回的字符串，Spring 会当成“页面名字”去找页面，而不是当成内容直接输出。给目标方法加上 @ResponseBody，返回值是响应体，不是视图名
    public String getTo2() {
        return "222";
    }
}

```

### 重定向
**特点：**
服务器内部也可以外部，不同一个请求，浏览器地址不相同；

```java

@Controller // 最转发必须用 Controller ，而不是 RestController， 是 @Controller 和 @ResponseBody 的结合体。它会让所有方法的返回值都直接作为响应体（数据）输出给浏览器，而不会交给视图解析器去处理跳转逻辑。
@RequestMapping("/user")
public class SysUserController {

    @GetMapping("/to1")
    public String getTo1() {
        return "redirect:/user/to2";
    }
    @GetMapping("/to2")
    @ResponseBody // Controller有个规矩，成员方法返回的字符串，Spring 会当成“页面名字”去找页面，而不是当成内容直接输出。给目标方法加上 @ResponseBody，返回值是响应体，不是视图名
    public String getTo2() {
        return "222";
    }
}

```

## 共享域

### request域
同一次请求有效；`HttpServletRequest接口` 就是 **Request域**
```java
@Controller
@RequestMapping("/user")
public class SysUserController {

    @GetMapping("/a")
    public String a(HttpServletRequest request) {
        request.setAttribute("a1", "123"); // 设置参数
        return "forward:/user/b";
    }

    @GetMapping("/b")
    @ResponseBody
    public String b(HttpServletRequest request) {
        System.out.println(request.getAttribute("a1")); // 获取参数
        return "222";
    }
}
```

### session域
同一个客户端，多次请求中有效；指的是会话级别；`HttpSession`

```java
@Controller
@RequestMapping("/user")
public class SysUserController {
    @GetMapping("/a")
    public String a(HttpSession session) {
        session.setAttribute("a1", "123");
        return "forward:/user/b";
    }

    @GetMapping("/b")
    @ResponseBody
    public String b(HttpSession session) {
        System.out.println(session.getAttribute("a1"));
        return "222";
    }
}

```


### application域
在不同的客户端请求都有效；全局性，整个应用共享；

```java
@Controller
@RequestMapping("/user")
public class SysUserController {
   @GetMapping("/a")
   public String a(HttpServletRequest request) {
      ServletContext context = request.getServletContext();
      context.setAttribute("a1", "123");

      return "forward:/user/b";
   }

   @GetMapping("/b")
   @ResponseBody
   public String b(HttpServletRequest request) {
      ServletContext context = request.getServletContext();
      System.out.println(context.getAttribute("a1"));
      return "222";
   }
}
```

如果是分布式开发，后面这个三个不用，数据共享的方式采用 Redis；

## cookie
```java

@Controller
@RequestMapping("/user")
public class SysUserController {
    @GetMapping("/a")
    public String a(HttpServletRequest request) {
        ServletContext context = request.getServletContext();
        context.setAttribute("a1", "123");

        return "forward:/user/b";
    }

    @GetMapping("/b")
    @ResponseBody
    public String b(HttpServletResponse response, HttpServletRequest request) {
        Cookie[] cookies = request.getCookies();
        for (Cookie cookie : cookies) {
            if ("val1".equalsIgnoreCase(cookie.getName())) {
                System.out.println("cookie 名称：" + cookie.getName());
                System.out.println("cookie 值：" + cookie.getValue());
                System.out.println("能获取cookie对的访问路径：" + cookie.getPath()); // Cookie 对服务器上的所有子路径都是可见的。
                System.out.println("最大使用时间：" + cookie.getMaxAge()); // 默认为 -1，表示 Cookie 将持续存在直到浏览器关闭
                break;
            }
        }

        // 设置cookie
        Cookie cookie = new Cookie("cookieName", "value1234");
        cookie.setPath("/"); // 默认
        cookie.setMaxAge(60 * 60 * 24); // 一天
        response.addCookie(cookie);
        return "222";
    }
}
```

## 异常处理
```java
package com.example.demo01.exception;

import com.example.demo01.status.CommonCodeEnum;
import com.example.demo01.util.Result;
import jakarta.servlet.http.HttpServletRequest;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.lang.NonNull;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.io.IOException;

/**
 * RestControllerAdvice：全局异常处理 ，作用于所有RestController控制器，会自动捕获异常，并将按 ResponseBody要求返回响应体的方式返回给客户端
 *
 */

// 全局异常处理，会拦截项目中所有的异常，进行统一处理
@RestControllerAdvice
public class GlobalExceptionHandler {
   // 未授权异常处理
   @ExceptionHandler(UnauthorizedException.class)
   public ResponseEntity<Result> handleUnauthorized(UnauthorizedException e) {
      System.out.println(e.getMessage());
      return ResponseEntity.status(HttpStatus.UNAUTHORIZED)
              .body(Result.FAIL(CommonCodeEnum.FAIL));
   }

   // 空指针异常处理
   @ExceptionHandler(NullPointerException.class)
   public ResponseEntity<Result> handleNullPointerException(@NonNull NullPointerException e) {
      System.out.println(e.getMessage());
      return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
              .body(Result.FAIL(CommonCodeEnum.FAIL));
   }

   // IO流异常处理
   @ExceptionHandler(IOException.class)
   public ResponseEntity<Result> handleIOException(@NonNull IOException e) {
      System.out.println(e.getMessage());
      return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
              .body(Result.FAIL(CommonCodeEnum.FAIL));
   }

   // 通用异常处理
   @ExceptionHandler
   public ResponseEntity<Result> handleException(@NonNull Exception e, @NonNull HttpServletRequest request) {
      String path = request.getRequestURI();
      if (path != null && path.contains(".well-known/appspecific/com.chrome.devtools")) {
         // 直接返回404，不记录日志
         return ResponseEntity.status(HttpStatus.NOT_FOUND)
                 .body(Result.FAIL(404, "Not Found"));
      }
      System.out.println(e.getMessage());
      return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
              .body(Result.FAIL(CommonCodeEnum.FAIL));
   }
}


```




# 待解决

多线程如何通知主线程；多线程数量的限制；

数据结构；

Tomcat

