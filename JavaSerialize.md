# Java 反序列化

序列化技术是开发中使用非常广泛的一项数据传输技术，用于将一台计算机中的数据传输到另一台计算机中。目前常见的反序列化技术是将数据转换为字节或者字符数据，然后直接通过网络进行传输，Web前后端开发中，前端与后端数据交互使用的JSON就是一种序列化技术

而Java序列化就是指将Java对象进行序列化的过程。JDK原生自带序列化，可以将Java对象转换为字节流或者字符流，Java生态中也有一些JSON序列化组件，如SpringBoot自带的Jackson，以及常见的FastJson、Goson等

以下是一个JDK序列化的示例

```java
import java.io.*;

public class A implements Serializable {

    public int id;
    private int age;
    public transient String name;

    public A(int id, int age, String name) {
        this.id = id;
        this.age = age;
        this.name = name;
    }

    @Override
    public String toString() {
        return "A{" +
                "id=" + id +
                ", age=" + age +
                ", name='" + name + '\'' +
                '}';
    }

    public static void main(String[] args) throws Exception {
        A a = new A(1, 20, "张三");
        serialize(a);
        A deserialize = (A) deserialize("a.ser");
        System.out.println(deserialize);
    }

    public static void serialize(Object obj) throws IOException {
        FileOutputStream fos = new FileOutputStream("a.ser");
        ObjectOutputStream oos = new ObjectOutputStream(fos);
        oos.writeObject(obj);
        oos.flush();
    }

    public static Object deserialize(String filePath) throws Exception {
        FileInputStream fis = new FileInputStream(filePath);
        ObjectInputStream ois = new ObjectInputStream(fis);
        return ois.readObject();
    }
}
```

JDK序列化要求实体类必须实现Serializable接口，Serializable接口其实并没有任何实现，而是作为一个标识符，允许JDK对其进行序列化

```java
package java.io;

public interface Serializable {
}
```

如果实体类不实现Serializable，在序列化时会抛出NotSerializableException异常

> ![](img/15.png)

对上文的a.ser进行反序列化后，可以发现name字段为null

> ![](img/16.png)

这是因为添加了transient关键字，在JDK序列化中，如果希望某个字段不进行序列化，则使用transient关键字。例如一些集合或者数组类型，类中定义了初始容量，但是实例并没有使用全部的容量，这时候就可以使用transient来减少内存占用

