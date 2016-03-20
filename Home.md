  本项目在原来代码基础上新增两个功能：新增饮料Decaf Mocha；增加新尺寸Grant。完成后，总体上可以实现根据输入的饮料种类、尺寸、配料输出对应的饮料价格的功能。并且项目增加了所有子类功能的相对完全的单元测试，重构了项目的代码。  
  
   更改后的UML图如下：
![UML](https://raw.githubusercontent.com/14ss505/lab1/YeatsMar/Lab1/pic/Free-Converter.com-11-30937.jpg)  


一.重构代码时发现的问题和感悟：
  
1.对于Beverage、CoffeeBeverage、BeverageWithIngredient、Espresso为代表的类中，数据成员放置不合理：
* 将SizeFactor从Beverage类中放到CoffeeBeverage，因为BeverageWithIngredient不需要；
* 将description，cost放于最顶端的父类Beverage中，因为所有子类均需要该数据成员；
* 在所有子类中删掉从父类中继承的数据的重复声明；
  
2.在Beverage增添默认的空参数的构造函数，以防止日后扩展时编译出错；
  
3.将cost，size等数据封装入setter和getter函数中；
  
4.Espresso为代表的类中：
     public double cost() {
       return super.cost() + 1.0;
     }改为
       return super.cost()+this.cost;增强代码的可读性
  
5.修改public、private、protected等修饰符，使数据得到一定的约束和保护；
  
6.在CoffeeBased类中使用hashtable数据结构使代码可读性增加、易于修改：
                hash.put("small", 0.4);
		hash.put("medium", 0.7);
		hash.put("large", 1.0);

  
7.
  
![UML](https://raw.githubusercontent.com/14ss505/lab1/YeatsMar/Lab1/pic/Free-Converter.com-6-46724855.jpg) 
![UML](https://raw.githubusercontent.com/14ss505/lab1/YeatsMar/Lab1/pic/Free-Converter.com-7-66284854.jpg)  




  
创建了Beverage Factory class和Shop class，采用了工厂模式，因为原先在Main类中创建实例与使用实例的代码混在一起，把创建实例的代码移到了Beverage Factory class中，通过makeOrder的方法来获得实例，由于Factory可能有多个client，将制造beverage封装在一个类中可以在出现问题的时候只修改一处代码。Shop是Beverage Factory的client，我们可以通过Shop的orderBeverage方法获取beverage的实例，从而便于修改代码。
  
8.关于对装饰者模式的理解，装饰类和被其装饰的类要有相同的父类，例如Chocolate extends BeverageWithIngredient, BeverageWithIngredient extends Beverage,Decaf extends Beverage
所以我们可以用类似original(wrapped)格式来获得实例，对象可以在运行的时候动态的被装饰，同时也可以被多层装饰，例如 new Milk(new chocolate(new Decaf()))。装饰者模式为子类扩展自己的功能提供了更为灵活的方法。


  
二.test的心得
    
![UML](https://raw.githubusercontent.com/14ss505/lab1/YeatsMar/Lab1/pic/Free-Converter.com-5-46864854.jpg) 
  
这次是第一次对类进行单元测试，为每个类（除了抽象类），每个方法都建立了测试类，同时将测试类与功能代码进行了分离，将它们放在了一个test package中，通过对一个个类进行测试，可以方便我们在运行大型项目时，准确的知道是那一块功能模块出错，每写完一个类都应该对其进行单元测试因为越到工程后期Bug越难发现并且越难解决，测试类为我们保证了代码功能的正确性，同时为之后的重构提供了保障。

	
  
最初以为每一个类都要使用JMock以隔离其他对象，但是Decaf等类，相关对象均为继承关系，data field中没有其他对象，很难使用JMock，逻辑上也不适用，故而选择从最顶层父类起使用JUnit单元测试，父类测试全部通过的前提下进一步测试子类。而对于BeverageWithIngredient及其子类，虽然也继承自Beverage，但是在data field中又存在Beverage对象，因此选择JMock该对象，设置调用相关函数的返回值。
  
由于实际并不会生成直接的Beverage、BeverageWithIngredient实例（一般生成的都是其子类实例），将这两个类改成抽象类，所以没有这两个类的单元测试。
  
测试过程中发现不同类的description实现不同，这导致getDescription()返回的是null。每一个类需要独立的Test。
  
浮点数计算仍然成为一个问题，原本我们在Test中实现四舍五入，但改操作应放入对象中。

  
最后附彩蛋：

![UML](https://raw.githubusercontent.com/14ss505/lab1/YeatsMar/Lab1/pic/3.jpg)  
 
![UML](https://raw.githubusercontent.com/14ss505/lab1/YeatsMar/Lab1/pic/2.jpg)  
 
![UML](https://raw.githubusercontent.com/14ss505/lab1/YeatsMar/Lab1/pic/1.jpg)  















































