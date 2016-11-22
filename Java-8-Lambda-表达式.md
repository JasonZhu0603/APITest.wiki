1 : 
new Thread( () -> System.out.println("Thread running."));
Lambda常用的一个用法是取代匿名内部类, 但是Lambda的作用不止于此

2: 
Lambda表达式的另一个重要用法，是和Stream一起使用。Stream is a sequence of elements supporting sequential and parallel aggregate operations。Stream就是一组元素的序列，支持对这些元素进行各种操作，而这些操作是通过Lambda表达式指定的。可以把Stream看作Java Collection的一种视图，就像迭代器是容器的一种视图那样（但Stream不会修改容器中的内容）。下面例子展示了Stream的常见用法。

List<String> list = Arrays.asList("1one", "two", "three", "4four");
list.stream().filter( str -> )....;

创建Lambda表达式的5种不同形式
1: Runnable r1=()-> sth;
2: Runnable r2= () -> {sth; sth;};
3: ActionListener oneArgument = event -> sth;
4: BinaryOperator<Long> add = (x,y) -> x+y;
5: BinaryOperator<Long> add= (Long x, Long y) -> x+y;
