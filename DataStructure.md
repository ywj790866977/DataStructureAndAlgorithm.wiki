

# 数据结构和算法

​	数据data 结构structure  是一门研究数据方式得学科，有了编程语言，就有了数据结构，学好数据结构可以编写出更加漂亮，更加效率得代码

​			**程序 = 数据结构 + 算法**

​	数据结构是算法得基础，想要学好算法， 需要把数据结构学到位

 

## 数据结构

数据结构包括： **线性结构** 和 **非线性结构**

### 线性结构

1. 线性结构作为最常用得数据结构，其特点是数据元素之间存在一对一得线性关系
2. 线性数据结构有两种不同得不同得存储结构，即 **顺序存储结构** 和 **链式存储结构**。顺序存储结构得线性表称为 **顺序表**，顺序表中得存储元素是连续得。
3. 链式存储得线性表称为 **链表**，链表中得存储元素不一定是连续得，元素节点中存放数据元素以及相邻元素得地址信息。
4. 线性结构常见得有：数组，队列，链表和栈。

### 非线性结构

非线性机构包括：二维数组，多为数组，广义表，**树结构**，**图结构**



## 稀疏数组

### 实例

**实际需求**：

是一个 五子棋 程序

需要实现存盘和续盘得功能。 

![1569594950179](images\1569594950179.png)

**存在问题**：

​	因为该二维数组得很多值默认是值是0，因此记录了许多没有意义得数据。

**解决**：

​	使用稀疏数组解决这个问题

### 稀疏数组介绍

​	当一个数组中部分元素为0，或者为同一个值得数组时，可以使用稀疏数组来保存该数组。

稀疏数组得处理方法是：

1. 记录数组一共几行几列，有多个少不同得值
2. 把具有不同值得元素得行列及值记录在一个小规模得数组中，从而缩小程序得规模



![1569595688283](images\1569595688283.png)



### 应用实例

1. 使用稀疏数组来保留类似前面得二维是狐族（棋盘，地图等等）

2. 把稀疏数组存盘，并且可以从新恢复原来得二维数组

3. 整体思路分析

   ![1574493509648](images\1574493509648.png)





**实现代码**

```java
package com.yanlaoge;

import javax.sound.midi.Soundbank;
import java.io.*;

/**
 * @ClassName: SparseArray
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/4 18:21
 **/
public class SparseArray {
    public static void main(String[] args) throws IOException {
        //创建一个原始数组,11*11
        //0表示没,1 黑, 2 蓝
        int chessArr1[][] = new int[11][11];
        chessArr1[1][2] = 1;
        chessArr1[2][3] = 2;
        System.out.println("==========原始数组==========");
        for (int[] ints : chessArr1) {
            for (int anInt : ints) {
                System.out.printf("%d\t",anInt);
            }
            System.out.println();
        }
        int sum = 0;
        for (int i = 0; i < 11; i++) {
            for (int j = 0; j < 11; j++) {
                if(chessArr1[i][j] != 0){
                    sum++;
                }
            }
        }
//        System.out.println(sum);
        //创建稀疏数组
        int sparseArray[][] = new int[sum+1][3];
        sparseArray[0][0] = 11;
        sparseArray[0][1] = 11;
        sparseArray[0][2] = sum;

        //添加数据
        int count = 0;
        for (int i = 0; i < 11; i++) {
            for (int j = 0; j < 11; j++) {
                if(chessArr1[i][j] != 0){
                    count++;
                    sparseArray[count][0] = i;
                    sparseArray[count][1] = j;
                    sparseArray[count][2] = chessArr1[i][j];
                }
            }
        }
        System.out.println("==========稀疏数组==========");
        for (int[] ints : sparseArray) {
            for (int anInt : ints) {
                System.out.printf("%d\t",anInt);
            }
            System.out.println();
        }




        // 将稀疏数组 转换为  原始数组
        int chessArr2[][]  = new int[sparseArray[0][0]][sparseArray[0][1]];
//        for (int[] ints : chessArr2) {
//            for (int anInt : ints) {
//                System.out.printf("%d\t",anInt);
//            }
//            System.out.println();
//        }
        for (int i = 1; i < sparseArray.length ; i++) {
            chessArr2[sparseArray[i][0]][sparseArray[i][1]] = sparseArray[i][2];
        }
        System.out.println("==========y原始数组==========");
        for (int[] ints : chessArr2) {
            for (int anInt : ints) {
                System.out.printf("%d\t",anInt);
            }
            System.out.println();
        }
    }
}

```



## 队列

### 使用场景

![1572871920462](images\1572871920462.png)

### 队列介绍



* 队列是一个有序列表，可用　**数组**　或者　**链表**　来实现
* 遵循 **先入先出** 得原则.先存入队列得数据,要先取出,后存入得要后取出
* 示意图



![1572872178867](images\1572872178867.png)



### 队列实现



#### 数组实现

​	队列本身是有序列表，若使用数组得结构来存储队列得数据，则队列数组得声明如下图，其中maxSize是队列得最大容量

​	因为队列得输出、输入时分别从前后端处理,因此需要两个变量,front及rear分别记录队列前后端得下标，　font 回随着数据输出而变化,而rear则随着数据得输入变化

![1572872178867](images\1572872178867.png)



​	当我将数据存入队列时称为"**addQueue"**,**addQueue** 的处理需要两个步骤

​	**思路分析:**

1. 将尾指针往后移: rear+1,当front == rear [空]
2. 若尾指针rear 小于队列的最大下表maxSize -1 ,则将数据存入rear所指的数组元素中, 否则无法存入数据. rear == maxSize -1 [队列满]



**代码实现**:

```java
package com.yanlaoge;

import java.awt.*;
import java.lang.reflect.Array;
import java.rmi.MarshalException;
import java.util.Scanner;

/**
 * @ClassName: ArrayQueueDemo
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/5 9:05
 **/
public class ArrayQueueDemo {
    public static void main(String[] args) {
        //创建
        ArrayQueue arrayQueue = new ArrayQueue(3);
        Scanner scanner = new Scanner(System.in);
        boolean loop = true;
        char key = ' ';
        while (loop){
            System.out.println("s(show):显示队列");
            System.out.println("e(exit):退出程序");
            System.out.println("a(add):添加数据");
            System.out.println("g(get):获取数据");
            System.out.println("h(header):查看头数据");
            key = scanner.next().charAt(0);
            switch (key){
                case 's':

                    arrayQueue.showQueue();
                    break;
                case 'a':
                    System.out.println("请输入一个数:");
                    int n = scanner.nextInt();
                    arrayQueue.addQueue(n);
                    break;
                case 'g':
                    try {
                        int val = arrayQueue.getQueue();
                        System.out.println("获取的值是:"+val);
                    }catch (Exception e){
                        System.out.println(e.getMessage());
                    }
                    break;
                case 'h':
                    try {
                        int val = arrayQueue.headerQueue();
                        System.out.println("队列头数据是:"+val);
                    }catch (Exception e){
                        System.out.println(e.getMessage());
                    }
                    break;
                case 'e':
                    scanner.close();
                    loop =false;
                    break;
            }

        }
        System.out.println("退出程序");
    }
}

class ArrayQueue{
    private int maxSize; // 队列大小
    private int front;   // 获取 数据指针
    private int rear;    // 添加 数据指针
    private int[] arr;   // 队列

    //初始化队列
    public ArrayQueue(int arrMaxSize){
        maxSize = arrMaxSize;
        arr = new int[maxSize];
        front = -1;
        rear = -1;
    }

    //判断队列是否满
    public  boolean isFull(){
        return rear == maxSize -1;
    }

    // 判断队列是否为空
    public  boolean isEmpty(){
        return rear == front;
    }

    //添加
    public void addQueue(int num){
        //判断队列是否已满
        if(isFull()){
            System.out.println("队列已满");
            return;
        }
        rear++;
        arr[rear] = num;
    }

    //获取
    public int getQueue(){
        //判断是否为空
        if(isEmpty()){
            throw  new RuntimeException("队列为空");
        }
        front++;
        return arr[front];
    }

    //查看队列
    public void  showQueue(){
        if(isEmpty()){
            System.out.println("队列为空");
            return;
        }
        for (int i = 0; i < arr.length; i++) {
            System.out.printf("arr[%d] = %d\n",i,arr[i]);
        }
    }

    //查看头数据
    public int headerQueue(){
        if(isEmpty()){
            throw new RuntimeException("队列为空");
        }
        return arr[front +1];
    }
}
```



#### 问题分析



1. 数组使用一次就不能用了, 没有达到复用的效果
2. 将这个数组使用算法,改进成一个环形队列(取模)



#### 数组环形队列

​	对前面的数组模拟的队列优化,充分利用数组,因此将数组看做是一个环形的(通过取模实现)



**分析:**

1. 在合并之前应该判断两个参数是否有效,如果有一个链表为空,则返回另一个链表
2. 初始化一个temp节点,并且为空,再初始化一个result节点,保存temp的初始化状态,因为temp需要不断变化,result节点最为返回节点
3. 循环遍历两个链表,如果`temp1.no < temp2.no `那么久将temp1的值赋值给新链表的下一个节点`temp.next = temp1` 并且将temp1往后移动`temp1 = temp1.next` ;同样如果想反就将temp2赋值给temp.next `temp.next = temp2`,并且将temp2往后移动`temp2 = temp2.next` ;
4. 判断完成之后,将temp往后移动`temp = temp.next`,这样就会循环比较两个链表的值,将最小的插入到新链表中
5. 当循环完成之后, 两个链表之间应该还有最后 一个值无法判断,就还在链表中,所以判断两个链表是否为空, 如果temp1为空, 就将temp2赋值给temp1.next, 另一个相反
6. 最后将result 返回,这里因为temp一直在变动,当循环完成, temp已经走到了最后,所以返回头结点,就是result



**代码:**

```java
public static HeroNode concat(HeroNode hero1,HeroNode hero2){
        // 创建一个辅助变量
        // 先找到添加的temp前一个位置
        if(hero1.next == null ){
            return hero2;  
        }
        if(hero2.next ==null){
            return hero1;
        }
        HeroNode temp = new HeroNode(0,"","");
        HeroNode temp1 = hero1.next;
        HeroNode temp2 = hero2.next;
        HeroNode result = temp;
        while (temp1 != null && temp2 != null){
            if(temp1.no<=temp2.no){
                temp.next = temp1;
                temp1 = temp1.next;
            }else{
                temp.next = temp2;
                temp2 = temp2.next; 
            }
            temp = temp.next;
        }
        if(temp1 ==null){
            temp.next = temp2;
        }
        if(temp2 ==null){
            temp.next = temp1;
        }
        return result; 
    }
```





**分析说明**:

1. 尾索引的下一个头索引时标识队列满,即将队列容量空出一个座位约定,这个在判断队列满的时候需要注意`(rear + 1) % maxSize == front` [满]
2. `rear == front`[空]
3. 示意图

![1572953311173](images\1572953311173.png)







**代码实现**:

```java
package com.yanlaoge;

import java.util.Scanner;

/**
 * @ClassName: CircleArrayQueueDemo
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/5 18:58
 **/
public class CircleArrayQueueDemo {
    public static void main(String[] args) {
        CircleArrayQueue arrayQueue = new CircleArrayQueue(3);
        Scanner scanner = new Scanner(System.in);
        boolean loop = true;
        char key = ' ';
        while (loop){
            System.out.println("s(show):显示队列");
            System.out.println("e(exit):退出程序");
            System.out.println("a(add):添加数据");
            System.out.println("g(get):获取数据");
            System.out.println("h(header):查看头数据");
            key = scanner.next().charAt(0);
            switch (key){
                case 's':

                    arrayQueue.showQueue();
                    break;
                case 'a':
                    System.out.println("请输入一个数:");
                    int n = scanner.nextInt();
                    arrayQueue.addQueue(n);
                    break;
                case 'g':
                    try {
                        int val = arrayQueue.getQueue();
                        System.out.println("获取的值是:"+val);
                    }catch (Exception e){
                        System.out.println(e.getMessage());
                    }
                    break;
                case 'h':
                    try {
                        int val = arrayQueue.headerQueue();
                        System.out.println("队列头数据是:"+val);
                    }catch (Exception e){
                        System.out.println(e.getMessage());
                    }
                    break;
                case 'e':
                    scanner.close();
                    loop =false;
                    break;
            }

        }
        System.out.println("退出程序");
    }
}

class CircleArrayQueue{
    private int maxSize; // 队列大小
    private int front;   // 获取 数据指针
    private int rear;    // 添加 数据指针
    private int[] arr;   // 队列

    //初始化队列
    public CircleArrayQueue(int arrMaxSize){
        maxSize = arrMaxSize;
        arr = new int[maxSize];
    }

    //判断队列是否满
    public  boolean isFull(){
        return (rear + 1) % maxSize  == front;
    }

    // 判断队列是否为空
    public  boolean isEmpty(){
        return rear == front;
    }

    //添加
    public void addQueue(int num){
        //判断队列是否已满
        if(isFull()){
            System.out.println("队列已满");
            return;
        }

        arr[rear] = num;
        rear = (rear +1 )% maxSize;
    }

    //获取
    public int getQueue(){
        //判断是否为空
        if(isEmpty()){
            throw  new RuntimeException("队列为空");
        }
        int value = arr[front];
        front = (front +1) % maxSize;
        return value;
    }

    //查看队列
    public void  showQueue(){
        if(isEmpty()){
            System.out.println("队列为空");
            return;
        }
        for (int i = front; i < front + size(); i++) {
            System.out.printf("arr[%d] = %d\n",i % maxSize,arr[i % maxSize]);
        }
    }

    public int size(){
        return (rear + maxSize - front) % maxSize;
    }

    //查看头数据
    public int headerQueue(){
        if(isEmpty()){
            throw new RuntimeException("队列为空");
        }
        return arr[front];
    }
}

```



## 链表



### 链表介绍

![1572956419364](images\1572956419364.png)



**总结**:

1. 链表是以节点的方式来存储
2. 每个节点包含: data域,next域 : 指向下一个节点
3. 链表的各个节点不一定是连续存储的
4. 链表分带头节点的链表和不带头节点的链表.根据实际需求来确定





![1572956800219](images\1572956800219.png)



实际需求**:

​	将一堆id以顺序返回

 1 23 2 4 14 33  -> 1 2 4 14 23 33

就可以使用链表来解决

### 单链表

#### 新增节点

使用带head头的单项链表实现  -  水浒英雄排行榜管理完成对英雄人物的增删改查操作,

1. 第一种方法在添加英雄时, 直接添加到链表尾部

![1573007747644](images\1573007747644.png)

2. 第二种方法在添加英雄时,根据排名将英雄插入到指定位置(如果已存在就提示失败)

![1573007804610](images\1573007804610.png)



##### 1.第一种不考虑顺序

```java
package com.yanlaoge;

import javax.sound.midi.Soundbank;
import java.beans.beancontext.BeanContext;

/**
 * @ClassName: SingleLinkedList
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/5 19:47
 **/
public class SingleLinkedListDemo {
    public static void main(String[] args) {
        HeroNode hero1 = new HeroNode(1, "宋江", "及时雨");
        HeroNode hero2 = new HeroNode(2, "卢俊义", "玉麒麟");
        HeroNode hero3 = new HeroNode(3, "吴用", "智多星");
        HeroNode hero4 = new HeroNode(4, "林冲", "豹子头");

        SingleLinkedLis singleLinkedLis = new SingleLinkedLis();
        singleLinkedLis.add(hero1);
        singleLinkedLis.add(hero2);
        singleLinkedLis.add(hero3);
        singleLinkedLis.add(hero4);

        singleLinkedLis.show();

    }
}

class SingleLinkedLis{
    //先初始化一个头节点
    private HeroNode head = new HeroNode(0,"","");

    //添加
    //1.找到最后一个节点
    //2. 将最后节点的next指向新的节点
    public void add(HeroNode hero){
        //创建一个辅助节点
        HeroNode temp = head;
        while (true){
            if(temp.next == null){
                break;
            }
            temp = temp.next;
        }
        temp.next = hero;
    }

    //显示链表
    public void show(){
        //判断链表是否为空
        if(head.next == null){
            System.out.println("链表为空");
            return;
        }
        //辅助节点
        HeroNode temp = head.next;
        while (true){
            if(temp == null){
                break;
            }
            System.out.println(temp);
            temp = temp.next;
        }
    }

}

class HeroNode{
    public int no;
    public String name;
    public String nickname;
    public HeroNode next;

    public HeroNode(int no,String name,String nickname){
        this.no = no;
        this.name = name;
        this.nickname = nickname;
    }

    @Override
    public String toString() {
        return "HeroNode{" +
                "no=" + no +
                ", name='" + name + '\'' +
                ", nickname='" + nickname + '\'' +
                '}';
    }
}

```



##### 2.第二种顺序新增

思路:

1.查找插入节点   

​	需要一个辅助节点, 来查找

​	辅助节点的下一个节点如果为空, 那么久就退出循环

​	辅助节点的下一个节点应比新增节点的no大,那么就是应该插入的位置,退出循环

​	辅助节点的下一个节点 == 新增节点, 说明插入的节点已经存在, 

​	上面的条件都不满足,那么就更新辅助节点,继续查找

2.插入节点

​	将辅助节点的下一个节点赋值给新增节点的下一个节点

​		`heroNode.next = temp.next`

​	再新增节点赋值给赋值节点的一下一个节点

​		`temp.next = heroNode`



代码实现

在上面的代码基础上添加一个新的方法

```java
 public void addByOrder(HeroNode hero){
        // 创建一个辅助变量
        // 先找到添加的temp前一个位置
        HeroNode temp = head;
        boolean flag = false;  //是否已存在
        while (true){
            //如果下个节点为空,说明在链表的最后
            if(temp.next == null){
                break;
            }
            if(temp.next.no > hero.no) {
                // 找到位置,在temp的后面插入,hero应该在temp和temp.next之间.
                break;
            }else if(temp.next.no == hero.no){
                // 已存在
                flag = true;
                break;
            }
            temp = temp.next;
        }
        if(flag){
            System.out.println("已存在");
        }else{
            //插入链表
            hero.next = temp.next;
            temp.next  = hero;
        }


    }
```

 

#### 修改节点

思路:

​	通过辅助节点找到需要修改的节点, 然后把新的值赋值给他就可以了



```java
//修改节点信息
    public void update(HeroNode heroNode){
        if(head.next == null){
            System.out.println("链表为空");
            return;
        }
        //辅助节点
        HeroNode temp = head.next;
        boolean flag = false;
        while (true){
            if(temp == null){
                break;
            }
            if(temp.no == heroNode.no){
                flag = true;
                break;
            }
            temp = temp.next;
        }
        if(flag){
            //修改
            temp.name = heroNode.name;
            temp.nickname = heroNode.nickname;
        }else{
            System.out.println("没有找到 "+heroNode.no+" 节点");
        }
    }
```



#### 4.删除节点

**思路**:

![1573137475189](images\1573137475189.png)



找到要删除节点的上一个节点temp

将temp.next 指定为下一个节点的下一个节点

`temp.next = temp.next.next`



**代码**:

```java
public void del(int no ){
        HeroNode temp = head;
        boolean flag = false;
        while (true){
            if(temp.next == null){
                break;
            }
            if(temp.next.no == no){
                flag = true;
                break;
            }
            temp = temp.next;
        }
        if(flag){
            temp.next = temp.next.next;
        }else{
            System.out.println("要删除的节点不存在");
        }
    }
```



#### 5.单链表表面试题



##### 1.求单链表有效节点个数

**思路**:

直接循环遍历

**代码**:

```java
  //获取有效个数
    public static int getLength(HeroNode head){
        if(head.next == null){
            return 0;
        }
        HeroNode temp = head.next;
        int count =0;
        while (temp.next !=null){
            count++;
        }
        return count;
    }

```



##### 2.查找链表倒数第k个节点

**思路**:

​	有效节点减去查找节点, 就是结果

`size - index`

**代码**:

```java
    public static HeroNode findByLastNode(HeroNode head ,int index ){
        if(head.next == null){
            return null;
        }
        int size = getLength(head);
        if(index> size || index<=0){
            return null;
        }
        HeroNode cur = head.next;
        for (int i = 0; i < size-index ; i++) {
            cur = cur.next;
        }
        return cur;
    }

```



##### 3.单链表翻转

**思路**:

 ![1573108981715](images\1573108981715.png)



![1573108997124](images\1573108997124.png)



1.首先是创建一个reverse节点,

2.然后遍历原链表,取出一个节点就放置于reverse节点的最前端

​	怎么赋值给reverse:

​	2.1首先将当前节点的下一个节点保存一下,因为下一步需要将cur放在reverse的最前端

​	`next = cur.next`

​	怎么放置在最前端呢, 将reverse的第一个节点赋值给当前节点的next

​	也就是reverse.next赋值给 当前节点.next

​	`cur.next = reverse.next`

第一次的时候 cur.next 就会赋值为空, 因为reverse.next 没有内容,那么cur就是第一个值

![1573110600359](images\1573110600359.png)

当第二次时,reverse.next就是第一次添加的数,将第一次的节点赋值第二个的节点的.next,就串联起来了

​	2.2但是,现在只是将后面关联起来了,cur前一个节点并没有关联,需要将reverse.next 指向cur节点

`reverse.next = cur`

![1573110722510](images\1573110722510.png)

​	2.3 将cur转换完成之后,需要将cur后移, 依旧是将最早保存的next值赋值给cur

​	`cur = next`

3.遍历完之后, 需要将新的链表挂到原链表上

​	`head.next = reverse.next`

**代码**:



```java
//将单链表进行翻转
    public static void reversetList(HeroNode head){
        //如果head的下一个节点为空, 或者只有一个节点,则直接返回
        if(head.next == null || head.next.next ==null){
            return;
        }
        HeroNode cur = head.next;
        HeroNode next = null;  //指向当前节点的下一个节点
        HeroNode reverseHead = new HeroNode(0,"","");

        //遍历原来的链表, 取出每个节点,放入新链表的最前端
        // reverseHead.next 就代表的是最前端,
        while (cur != null){
            next = cur.next;  // 先暂时保存当前节点的下一个节点,因为后面需要使用
            cur.next = reverseHead.next; // 将cur的下一个节点指向新的链表的最前端
            reverseHead.next = cur; // 将cur 链接到新的链表上
            cur = next; // 让cur后移
        }
        head.next = reverseHead.next;
    }

```



##### 4.从尾到头打印链表

**思路**:

​	使用栈的来实现,  

​	栈的结构是先进后出

​	遍历每个节点,然后将节点放入栈,

​	最后再遍历取出,

**代码**:

```java
 //逆序打印, 使用栈结构
    public static void reversePrint(HeroNode head){
        if(head.next ==null){
            System.out.println("链表为空");
        }
        HeroNode cur = head.next;
        Stack<HeroNode> stack = new Stack<>();
        while (cur != null){
            stack.push(cur);
            cur = cur.next;
        }
        while (stack.size()>0){
            System.out.println(stack.pop());
        }
    }

```



##### 5.合并两个有序的单链表,合并之后依然有序(未完成)

**思路**:





### 双向链表

单向链表存在的问题

1. 单向链表,查找的方向只能是一个方向,而双向链表可以适向前或者向后
2. 单向链表不能自我删除,需要辅助节点,而双向链表,则可以自我删除,前面单向链表删除节点时,总是找到temp,temp是待删除节点的前一个节点.



####  双向链表分析

![1573138947363](images\1573138947363.png) 

#### 

1.遍历

​	和单链表一样, 只不过向前向后查找都可以

2.添加

1. 先找到最后一个节点

  2. 将最后一个节点的下一个节点指向新节点 `temp.next = newHeroNode`
  3. 将新节点的上一个节点指向temp `newHeroNode.pre = temp` 

3.修改

​	和单向链表一样

4.删除

​	1.找到要删除的节点

​	2.将上一个节点的next指向需要删除节点的下一个 `temp.pre.next = temp.next`

​	3.将下一个节点的pre指向删除节点的上一个 `temp.next.pre = temo.pre`

5.插入排序

​	大部分和单向列表相同,但是在最后插入时,

​	1.判断temp.next是否为空,如果为空的话,就不用修改下一个节点的内容

​	2.如果temp.next不为空,也就是有下一个节点,那么久都要修改



**实现**:

```java
package com.yanlaoge;

/**
 * @ClassName: DouvleLinkedListDemo
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/7 18:56
 **/
public class DoubleLinkedListDemo {
    public static void main(String[] args) {
        System.out.println("双向链表测试");
        HeroNode2 hero1 = new HeroNode2(1, "宋江", "及时雨");
        HeroNode2 hero2 = new HeroNode2(2, "卢俊义", "玉麒麟");
        HeroNode2 hero3 = new HeroNode2(3, "吴用", "智多星");
        HeroNode2 hero4 = new HeroNode2(4, "林冲", "豹子头");

        DoubleLinkedList linkedList = new DoubleLinkedList();
//        linkedList.add(hero1);
//        linkedList.add(hero2);
//        linkedList.add(hero3);
//        linkedList.add(hero4);
        System.out.println("=========顺序插入=========");
        linkedList.addByOrder(hero1);
        linkedList.addByOrder(hero4);
        linkedList.addByOrder(hero3);
        linkedList.addByOrder(hero2);
        linkedList.show();

        HeroNode2 node = new HeroNode2(4, "彩笔", "欺凌逼");
        linkedList.update(node);
        System.out.println("=========修改后=========");
        linkedList.show();

        linkedList.del(3);
        System.out.println("=========删除后=========");
        linkedList.show();

    }
}

class HeroNode2{
    public int no;
    public String name;
    public String nickname;
    public HeroNode2 next;
    public HeroNode2 pre;

    public HeroNode2(int no,String name,String nickname){
        this.no = no;
        this.name = name;
        this.nickname = nickname;
    }

    @Override
    public String toString() {
        return "HeroNode{" +
                "no=" + no +
                ", name='" + name + '\'' +
                ", nickname='" + nickname + '\'' +
                '}';
    }
}


class DoubleLinkedList{
    //先初始化一个头节点
    private HeroNode2 head = new HeroNode2(0,"","");

    public HeroNode2 getHead(){
        return head;
    }


    //显示链表
    public void show(){
        //判断链表是否为空
        if(head.next == null){
            System.out.println("链表为空");
            return;
        }
        //辅助节点
        HeroNode2 temp = head.next;
        while (true){
            if(temp == null){
                break;
            }
            System.out.println(temp);
            temp = temp.next;
        }
    }

    public void add(HeroNode2 hero){
        //创建一个辅助节点
        HeroNode2 temp = head;
        while (true){
            if(temp.next == null){
                break;
            }
            temp = temp.next;
        }
        //双向链表
        temp.next = hero;
        hero.pre = temp;
    }

    //修改节点信息
    // 就改变了node为hero2
    public void update(HeroNode2 heroNode){
        if(head.next == null){
            System.out.println("链表为空");
            return;
        }
        //辅助节点
        HeroNode2 temp = head.next;
        boolean flag = false;
        while (true){
            if(temp == null){
                break;
            }
            if(temp.no == heroNode.no){
                flag = true;
                break;
            }
            temp = temp.next;
        }
        if(flag){
            //修改
            temp.name = heroNode.name;
            temp.nickname = heroNode.nickname;
        }else{
            System.out.println("没有找到 "+heroNode.no+" 节点");
        }
    }

    //删除
    //直接找到需要删除的节点
    //找到后自我删除
    public void del(int no ){

        HeroNode2 temp = head.next;
        boolean flag = false;
        while (true){
            if(temp == null){
                break;
            }
            if(temp.no == no){
                flag = true;
                break;
            }
            temp = temp.next;
        }
        if(flag){
//            temp.next = temp.next.next;
            temp.pre.next = temp.next;
            //这里有问题
            //如果是最后一个节点,就不需要执行下面的步骤
            if(temp.next !=null){
                temp.next.pre = temp.pre;
            }
        }else{
            System.out.println("要删除的节点不存在");
        }
    }

    //顺序插入
    public void addByOrder(HeroNode2 hero){
        // 创建一个辅助变量
        // 先找到添加的temp前一个位置
        HeroNode2 temp = head;
        boolean flag = false;  //是否已存在
        while (true){
            //如果下个节点为空,说明在链表的最后
            if(temp.next == null){
                break;
            }
            if(temp.next.no > hero.no) {
                // 找到位置,在temp的后面插入,hero应该在temp和temp.next之间.
                break;
            }else if(temp.next.no == hero.no){
                // 已存在
                flag = true;
                break;
            }
            temp = temp.next;
        }
        if(flag){
            System.out.println("已存在");
        }else{
            //插入链表
            if(temp.next == null){
                temp.next =hero;
                hero.pre = temp;
            }else{
                hero.next =temp.next;
                temp.next.pre = hero;
                hero.pre=temp;
                temp.next = hero;
            }

//            temp.next= hero;
//            hero.pre = temp;
//            hero.next =next;
//            temp.next.pre = hero;
        }
    }
}

```



### 单向环形链表

**Josephu(约瑟夫)问题**

设编号为1,2,....n 的n个人围坐一拳,约定编号为k(1<=k<=n)的人从1开始报数,数到m的那个人出列,他的下一位又开始从1报数,数到m的那个人出列,以此类推,知道所有人出列为止,由此产生一个出队列编号的序列



**思路:**

用一个不带头节点的循环链表来解决Josephu问题:

​	先构成一个有n个节点的单循环链表,然后由k节点开始计数,计到m时,对应节点从链表删除,然后再从被删除的节点的下一个节点开始从1开始计数,直到最后一个节点从链表删除算法结束



#### 单向环形链表介绍



![1573180873579](images\1573180873579.png)



#### Josephu(约瑟夫)问题分析



**问题**:

​	设编号为1,2,....n 的n个人围坐一拳,约定编号为k(1<=k<=n)的人从1开始报数,数到m的那个人出列,他的下一位又开始从1报数,数到m的那个人出列,以此类推,知道所有人出列为止,由此产生一个出队列编号的序列



**思路:**

![1573181371398](images\1573181371398.png)





**环形链表分析:**



![1573224126322](images\1573224126322.png)



**出圈分析:**

![1573227212761](images\1573227212761.png)





**代码:**

```java
package com.yanlaoge;

import javax.print.attribute.standard.OrientationRequested;
import java.util.FormatFlagsConversionMismatchException;

/**
 * @ClassName: Josepfu
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/8 9:55
 **/
public class Josepfu {
    public static void main(String[] args) {

        CircleSingleLinkedList singleLinkedList = new CircleSingleLinkedList();
        singleLinkedList.addBoy(5);
        singleLinkedList.show();

        singleLinkedList.countBoy(1,2,5);
    }
}

class CircleSingleLinkedList{
    //first节点
    private Boy first = null;

    //添加
    //思路:
    //1.传入一个数值, 需要添加多少个boy;
    //2.1.第一个boy需要特殊处理, 初始化时,已经创建了一个first节点, 需要将第一个赋值给first
    //将first节点的下一个节点指向自己,将辅助节点也指向自己
    //因为first节点不用动, 需要使用辅助节点来移动.
    //2.2如果不是第一个节点,就正常赋值, 将新的节点赋值给cur.next
    //新节点的next为first;
    //移动cur节点为 新节点
    public void addBoy(int nums){
        //如果新增
        if(nums < 1){
            System.out.println("nums值不正确");
            return;
        }
        Boy curBoy = null;
        //从1开始遍历
        for (int i = 1; i <=nums ; i++) {
            Boy boy = new Boy(i);
            if(i == 1){
                first = boy;  //将1号boy赋值给first
                first.setNext(first); // 将first的下一个指向自己,因为只有一个,自循环
                curBoy = first; // 将指针指向first
            }else{
                curBoy.setNext(boy); // 将指针当前节点的下一个指向新节点
                boy.setNext(first); // 将节点的下一个指向第一个节点
                curBoy = boy; // 移动指针
            }
        }
    }

    //查看链表内容
    public void show(){
        //判断链表是否为空
        if(first ==null){
            System.out.println("链表为空");
            return;
        }
        Boy cur = first;
        while (true){
            System.out.println("编号:"+cur.getNo());
            //如果当前的boy的下一个节点时first那么久到最后了
            if(cur.getNext() ==first){
                break;
            }
            cur = cur.getNext();
        }
    }

    public void countBoy(int startNo,int countNum,int nums){
        //1.先判断参数是否可用
        if(first ==null || startNo < 1|| startNo > nums){
            System.out.println("参数不正确");
        }
        //2.创建辅助指针helper, ,
        Boy helper = first;
        //3.将helper指针指向最后一个节点
        while (true){
            if(helper.getNext() == first){
                //如果相等,就是最后一个节点
                break;
            }
            helper = helper.getNext();
        }
        //4.first指针移动到报数前一个位置 (k-1)
        for (int i = 0; i <startNo -1 ; i++) {
            first = first.getNext();
            helper = helper.getNext();
        }
        //5.开始报数,将指针移动到结束位置
        while (true){
            if(helper == first){
                break;
            }
            for (int i = 0; i <countNum -1 ; i++) {
                first = first.getNext();
                helper = helper.getNext();
            }
            System.out.println("出圈的编号:"+first.getNo());
            //6.移除结束节点,修改helper和first指向
            first = first.getNext();
            helper.setNext(first);
        }
        //打印最后一个
        System.out.println("最后一个编号:"+first.getNo());
    }
}

class Boy{
    private int no;
    private Boy next;

    public Boy(int no){
        this.no = no;
    }

    public int getNo() {
        return no;
    }

    public void setNo(int no) {
        this.no = no;
    }

    public Boy getNext() {
        return next;
    }

    public void setNext(Boy next) {
        this.next = next;
    }

    @Override
    public String toString() {
        return "Boy{" +
                "no=" + no +
                ", next=" + next +
                '}';
    }
}


```







## 栈



**实际需求:**

输入一个表达式:

​	7x2x2+5+1/2-3 

计算结果



### 栈的介绍

​	栈(stack)

1. 先入后出的有序列表
2. 栈是 限制线性表中的元素的插入和删除只能在线性表的同一端进行 的一种特殊线性表.允许插入和删除的一端,为变化的一端,称为 **栈顶**. 另外一端为固定的一端,称为 **栈底** .
3. 根据栈的定义可知, 最先放入 栈 中的元素在栈底,最后放入栈中的元素在栈顶,而删除元素刚好相反,最后入的元素最先删除,最先放入的元素最后删除.



**出栈和入栈**

![1573271038612](images\1573271038612.png)



### 栈的应用场景

1. 子程序调用: 在跳往子程序之前,会将下个指令的地址存到堆栈中,直到子程序执行完成再将地址取出,以回到原来的程序中;
2. 处理递归调用: 和子程序调用类似,只是除了存储下一个指定的地址外, 也将参数 、区域变量等数据存入堆栈中
3. 表达式的转换[中缀表达式转后缀表达式]与求值
4. 二叉树的遍历
5. 图形的深度优先(depth - first)搜索法



### 数组实现栈

**分析**:

1. 视同数组模拟栈的使用,由于栈是一种有序列表,可以使用数组的结构来存储栈的数据内容
2. 分析图

![1573291370698](images\1573291370698.png)



**代码**

```java
package com.yanlaoge;

import javax.xml.catalog.Catalog;
import java.util.Scanner;

/**
 * @ClassName: ArrayStackDemo
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/9 13:27
 **/
public class ArrayStackDemo {
    public static void main(String[] args) {
        ArrayStack stack = new ArrayStack(5);
        String key = "";
        boolean loop = true;
        Scanner scanner = new Scanner(System.in);

        while (loop){
            System.out.println("show: 查看栈");
            System.out.println("exit: 退出菜单");
            System.out.println("push: 入栈");
            System.out.println("pop: 出栈");
            key = scanner.next();
            switch (key){
                case "show":
                    stack.show();
                    break;
                case "push":
                    System.out.println("输入入栈的数据:");
                    int val = scanner.nextInt();
                    stack.push(val);
                    break;
                case "pop":
                    try {
                        int res = stack.pop();
                        System.out.println("出栈的数据: "+res);
                    } catch (Exception e) {
                        e.printStackTrace();
                    }
                    break;
                case "exit":
                    scanner.close();
                    loop=false;
                    break;
                default:
                    break;

            }

        }
        System.out.println("退出成功");
    }
}

class ArrayStack{

    private int maxSize;
    private int[] stack;
    private int top = -1;

    public ArrayStack(int maxSize){
        this.maxSize = maxSize;
        stack = new int[maxSize];
    }

    //判断是否为空
    public boolean isEmpty(){
        return top == -1;
    }

    //判断是否为满
    public boolean isFull(){
        return top == maxSize -1;
    }

    //入栈
    public void push(int val){
        //判断是否满
        if(isFull()){
            System.out.println("栈满");
            return;
        }
        top++;
        stack[top]=val;
    }

    //出栈
    public int pop(){
        //判断空
        if(isEmpty()){
            throw  new RuntimeException("栈空");
        }
        int val = stack[top];
        top--;
        return val;
    }

    //查看栈
    public void show(){
        //判断空
        if(isEmpty()){
            System.out.println("栈空");
            return;
        }
        for (int i = top; i >=0 ; i--) {
            System.out.printf("stack[%d] = %d\n",i,stack[i]);
        }
    }
}




```



### 单向链表实现栈

```java
package com.yanlaoge;

import javax.print.attribute.standard.NumberOfInterveningJobs;
import javax.swing.text.html.HTMLWriter;
import java.beans.beancontext.BeanContext;
import java.security.PublicKey;

/**
 * @ClassName: LinkedStackDemo
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/9 14:00
 **/
public class LinkedStackDemo {
    public static void main(String[] args) {
        LinkedStack stack = new LinkedStack();
        LinkeNode linkeNode1 = new LinkeNode(1);
        LinkeNode linkeNode2 = new LinkeNode(2);
        LinkeNode linkeNode3 = new LinkeNode(3);
        stack.push(linkeNode1);
        stack.push(linkeNode2);
        stack.push(linkeNode3);
        stack.show();

//        stack.pop();
//        stack.pop();
//        stack.pop();

    }
}

class LinkedStack{
    private LinkeNode head = new LinkeNode(0);
    private LinkeNode last = head;

    public LinkeNode getHead(){
        return head;
    }

    //添加
    public void push(LinkeNode node){
        //创建辅助节点
        LinkeNode temp = head;
        //查找最后一个节点
        while (true){
            if(temp.getNext() == null){
                break;
            }
            temp = temp.getNext();
        }
        temp.setNext(node);
        last = node;
    }

    //删除
    public void pop(){
        //创建辅助节点
        LinkeNode temp = head;
        //找到要删除节点的前一个节点
        boolean flag = false;
        while (true){
            if(temp.getNext() == null){
                break;
            }
            if(temp.getNext().getNo() == last.getNo()){
                //找到
                flag = true;
                break;
            }
            temp = temp.getNext();
        }
        if(flag){
            //修改
            System.out.println(last);
            last = temp;
        }else{
            //没找到
            System.out.println("栈为空");
        }
    }

    //显示
    //
    public void show(){
        if(head.getNext() == null){
            System.out.println("栈为空");
            return;
        }
        LinkeNode temp = head;
        LinkeNode cur = last;
        while (true){
            if(temp == cur){
                System.out.println(cur);
                break;
            }
            if(temp.getNext().getNo() == cur.getNo()){
                System.out.println(cur);
                cur = temp;
                temp = head;
            }
            temp = temp.getNext();
        }
    }
}

class LinkeNode{
    private int no;
    private LinkeNode next;

    public LinkeNode(int no){
        this.no = no;
    }

    @Override
    public String toString() {
        return "LinkeNode{" +
                "no=" + no +
                '}';
    }

    public int getNo() {
        return no;
    }

    public void setNo(int no) {
        this.no = no;
    }

    public LinkeNode getNext() {
        return next;
    }

    public void setNext(LinkeNode next) {
        this.next = next;
    }
}


```



### 计算器需求实现(中缀表达式)



**需求:**

![1573311630491](images\1573311630491.png)

给一个表达式,能够直接计算

**分析**:

![1573311663414](images\1573311663414.png)



**代码:**



```java
package com.yanlaoge;

/**
 * @ClassName: Calculator
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/9 16:46
 **/
public class Calculator {
    public static void main(String[] args) {
        //表达式
        String expression = "70+2*6-2";
        //准备需要的变量
        int index = 0;  // 索引
        int num1 = 0;
        int num2 = 0;
        int oper = 0;  // 运算符
        int res = 0;   // 结果
        char ch = ' ';
        String keepNum = "";
        //准备需要的栈
        ArrayStack2 numStack = new ArrayStack2(10);
        ArrayStack2 operStack = new ArrayStack2(10);
        //开始扫描express
        while (true){
            //取出第一个字符
            ch = expression.substring(index, index+1).charAt(0);
            //判断是什么类型
            if(operStack.isOper(ch)){
                //是运算符
                //入栈前判断栈是否为空
                if(!operStack.isEmpty()){
                    //不为空, 需要判断当前运算符和上一个运算符等级,
                    if(operStack.priority(ch) <= operStack.priority(operStack.getTopOper())){
                        //当前运算符等级小于上一个,把前面两个数进行运算
                        //取出
                        num1 = numStack.pop();
                        num2 = numStack.pop();
                        oper = operStack.pop();
                        res = numStack.cal(num1, num2, oper);
                        //将计算结果放入num栈
                        numStack.push(res);
                        //将当前运算符放入oper栈
                        operStack.push(ch);
                    }else{
                        operStack.push(ch);
                    }
                }else{
                    //为空
                    operStack.push(ch);
                }
            }else{
                //numStack.push(ch - 48); //对应asc码
                //数字
                //发现数字不能立即入栈,因为数字可能是多位
                keepNum += ch;
                //判断是否为最后一个, 最后一个直接添加,
                if(index == expression.length()-1){
                    numStack.push(Integer.parseInt(keepNum));
                }else{
                    //判断下一个数是否为字符
                    if(operStack.isOper(expression.substring(index+1,index+2).charAt(0))){
                        //是运算符,就添加
                        numStack.push(Integer.parseInt(keepNum)); //对应asc码
                        // 一定要清零
                        keepNum = "";
                    }
                }


            }
            //索引增加
            index ++;
            //判断是否为结尾
            if(index >= expression.length()){
                break;
            }
        }
        //将栈中数进行运算
        while (true) {
            //判断运算符栈是否为空, 为空就代表没有运算了
            if (operStack.isEmpty()) {
                break;
            }
            num1 = numStack.pop();
            num2 = numStack.pop();
            oper = operStack.pop();
            res = numStack.cal(num1, num2, oper);
            numStack.push(res);
        }
        System.out.println("表达式 "+expression+" = "+numStack.pop());
    }
}

class ArrayStack2{
    private int maxSize;
    private int[] stack;
    private int top = -1;

    public ArrayStack2(int maxSize){
        this.maxSize = maxSize;
        stack = new int[maxSize];
    }

    //判断是否为空
    public boolean isEmpty(){
        return top == -1;
    }

    //判断是否为满
    public boolean isFull(){
        return top == maxSize -1;
    }

    //查看栈顶的运算符
    public int getTopOper(){
        return stack[top];
    }

    //判断运算符优先级,用数字表示,数字越大,优先级越高
    public int priority(int oper){
        if(oper == '+' || oper == '-'){
            return 0;
        }else if(oper == '*' || oper == '/'){
            return 1;
        }else{
            return -1;
        }
    }

    //判断是否是运算符
    public boolean isOper(char val){
        return val == '+' || val == '-' || val == '*' || val == '/';
    }

    //计算
    public int cal(int num1,int num2,int oper){
        int res = 0;
        switch (oper){
            case '+':
                res = num1 + num2;
                break;
            case '-':
                res = num2 - num1;// 前数减后数
                break;
            case '*':
                res = num1 * num2;
                break;
            case '/':
                res = num2 * num1; //分清楚除数与被除数
                break;
            default:
                break;
        }
        return res;
    }

    //入栈
    public void push(int val){
        //判断是否满
        if(isFull()){
            System.out.println("栈满");
            return;
        }
        top++;
        stack[top]=val;
    }

    //出栈
    public int pop(){
        //判断空
        if(isEmpty()){
            throw  new RuntimeException("栈空");
        }
        int val = stack[top];
        top--;
        return val;
    }

    //查看栈
    public void show(){
        //判断空
        if(isEmpty()){
            System.out.println("栈空");
            return;
        }
        for (int i = top; i >=0 ; i--) {
            System.out.printf("stack[%d] = %d\n",i,stack[i]);
        }
    }
}




```



### 各种表达式

#### 前缀表达式



1. 前缀表达式又称为波兰表达式,前缀表达式的运算符位于操作数之前
2. (3+4)X5-6   ==  - x + 3 4 5 



**求值过程:**

**从右至左**扫描表达式,遇到数字时,将数字压入栈顶,遇到运算符时,弹出栈顶2个数,进行运算,并将结果入栈,

重复上述过程直到表达式最左端,最后得出的值为运算结果



例如:  (3+4) X 5 -6 对应的前缀表达式为   - x + 3 4 5 的运算步骤

1. 从右至左扫描,将6 5 4 3 压入堆栈
2. 遇到 + 运算符,将栈顶的 3 和4 弹出, 3+4 进行运算. 结果为7,将7压入栈
3. 遇到 x 运算符 将7 和 5 弹出,7X5 进行运算,结果为35 ,再压入栈
4. 遇到 - 运算符,将35 和 6 弹出, 35 - 6 为29  ,结果为29 



#### 中缀表达式 

​	1.中缀表达式是最常见的运算表达式,入(3+4)X5 -6

	2. 中缀表达式求值是我们最熟悉的,但是对计算机来却不好操作(需要各种判断),因此我们会将中缀表达式转换为其他表达式来操作(后缀)
	



#### 后缀表达式

1. 后缀表达式又称 **逆波兰表达式**,与前缀表达式相似,只是运算符位于操作数之后
2. 例如: (3+4)X5-6对应的后缀表达式就是 3 4 + 5 X 6 - 



| 正常表达式     | 逆波兰表达式     |
| -------------- | ---------------- |
| a+b            | ab +             |
| a+(b-c)        | a b c - +        |
| a +(b-c) *d    | a b c - d *      |
| a + d  * (b-c) | a d  b c  -  * + |
| a = 1 +3       | a 1 3 + =        |



**求值过程**

**从左至右** 扫描表达式,遇到数字时,将数字压入堆栈,遇到运算符时,弹出栈顶的两个数, 进行运算,并将结果入栈, 重复上面的操作至表达式最右端, 最后运算的结果就是表达式的结果



例如: (3+4) x 5 -6  == 3 4 + 5 x 6 - 

1. 从左至右扫描,将3 ,4 压入栈
2. 遇到 + 运算符,将 3, 4 弹出栈, 3 + 4 结果为7,将7压入栈
3. 将5 入栈
4. 遇到 x 运算符, 将 5 和 7 弹出栈, 5 X 7 = 35 ;将35 入栈
5. 将6 入栈
6. 遇到运算符 - , 将6 和 35 弹出, 计算35- 6 = 29 结果,为29  



### 计算器(后缀表达式)



1. 输入一个后缀表达式,使用栈计算结果
2. 支持小括号和多位数



**思路**:



**从左至右** 扫描表达式,遇到数字时,将数字压入堆栈,遇到运算符时,弹出栈顶的两个数, 进行运算,并将结果入栈, 重复上面的操作至表达式最右端, 最后运算的结果就是表达式的结果



例如: (3+4) x 5 -6  == 3 4 + 5 x 6 - 

1. 从左至右扫描,将3 ,4 压入栈
2. 遇到 + 运算符,将 3, 4 弹出栈, 3 + 4 结果为7,将7压入栈
3. 将5 入栈
4. 遇到 x 运算符, 将 5 和 7 弹出栈, 5 X 7 = 35 ;将35 入栈
5. 将6 入栈
6. 遇到运算符 - , 将6 和 35 弹出, 计算35- 6 = 29 结果,为29  



**代码:**

```java
package com.yanlaoge;

import java.util.ArrayList;
import java.util.List;
import java.util.Stack;

/**
 * @ClassName: PolandNotation
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/10 9:53
 **/
public class PolandNotation {
    public static void main(String[] args) {
        //表达式
        // (3 + 4) * 5 - 6
        //逆波兰表达式
        String  suffixExpression = "3 4 + 5 * 6 - ";
        List<String> listString = getListString(suffixExpression);
        System.out.println(listString);
        int rs = calculate(listString);
        System.out.println(rs);
    }

    //将suffix转换为列表
    public static List<String > getListString(String suffixExpression){
        String[] split = suffixExpression.split(" ");
        List<String> list = new ArrayList<>();
        for(String el:split){
            list.add(el);
        }
        return list;
    }
    /*
    * 1. 从左至右扫描,将3 ,4 压入栈
    * 2. 遇到 + 运算符,将 3, 4 弹出栈, 3 + 4 结果为7,将7压入栈
    * 3. 将5 入栈
    * 4. 遇到 x 运算符, 将 5 和 7 弹出栈, 5 X 7 = 35 ;将35 入栈
    * 5. 将6 入栈
    * 6. 遇到运算符 - , 将6 和 35 弹出, 计算35- 6 = 29 结果,为29
    * */
    public static int calculate(List<String> ls){
        //创建一个栈
        Stack<String> stack = new Stack<>();
        //遍历列表
        for (String item : ls) {
            //判断item为什么类型
            if(item.matches("\\d+")){
                //是数字
                stack.push(item);
            }else{
                //运算符
                //弹出两个数,进行运算,再将结果入栈
                int num2 = Integer.parseInt(stack.pop());
                int num1 = Integer.parseInt(stack.pop());
                int res = 0;
                //运算
                if(item.equals("+")){
                    res = num1 + num2;
                }else if (item.equals("-")){
                    res = num1 - num2;
                }else if (item.equals("*")){
                    res = num1 * num2;
                }else if (item.equals("/")){
                    res = num1 / num2;
                }else{
                    throw  new RuntimeException("运算符不正确");
                }
                stack.push(""+res);
            }
        }
        return Integer.parseInt(stack.pop());
    }
}


```



### 中缀表达式转后缀表达式

后缀表达式更适合计算机进行运算,但是人却不容易写出来, 尤其是表达式很长的情况下

因此在开发中,我们西药将 中缀表达式转成后缀表达式



**分析**:

1. 初始化两个栈: 运算符栈s1和存储中间结果的栈 s2
2. 从左至右扫描中缀表达式
3. 遇到操作数时,将其压入s2
4. 遇到运算符时,与其s1栈顶运算符进行优先级比较
   1. 如果s1为空 或者 栈顶运算符为 " ( ",则直接压入s1
   2. 否则,若优先级比栈顶运算符的高,同样压入s1.
   3. 否则,将s1栈顶的运算符弹出,压入s2,然后再次重复 (4.1)步骤,和新的继续比较
5. 遇到括号:
   1. 如果是左括号 "(" ,直接压入 s1
   2. 如果是有括号 ")", 一次弹出s1栈顶的运算符,并压入s2,直到遇到左括号"("为止,将这对括号 **丢弃**
6. 重复2-5步骤,直至表达式最右边
7. 将s1中剩余的运算符弹出压入s2
8. 依次弹出s2中的元素, 结果的逆序即为中缀表达式的对应后缀表达式



**实例:**

​	将中缀表达式 "1+((2+3) *4) -5" 转换为后缀表达式

​	结果: "1 2 3 + 4 * + 5 - "



![1573540265854](images\1573540265854.png)



**代码分析:**



![1573540351375](images\1573540351375.png)





**代码实现:**



```java
package com.yanlaoge;

import javax.sound.midi.Soundbank;
import java.lang.reflect.Proxy;
import java.util.ArrayList;
import java.util.Dictionary;
import java.util.List;
import java.util.Stack;

/**
 * @ClassName: PolandNotation
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/10 9:53
 **/
public class PolandNotation {
    public static void main(String[] args) {
        //表达式
        // (3 + 4) * 5 - 6
        //逆波兰表达式
//        String  suffixExpression = "3 4 + 5 * 6 - ";
//        List<String> listString = getListString(suffixExpression);
//        System.out.println(listString);
//        int rs = calculate(listString);
//        System.out.println(rs);

        String expression = "1+((2+3)*4)-5";
        List<String> strings = toInfixExpressionList(expression);
        System.out.println(strings);
        List<String> strings1 = parseSuffixExpressionList(strings);
        System.out.println(strings1);

        System.out.println("exoression="+calculate(strings1));

    }

    //中缀转后缀
    public static List<String> parseSuffixExpressionList(List<String> ls){
        //创建一个数栈
        Stack<String> s1 = new Stack<>();
        List<String> s2 = new ArrayList<>();
        //开始遍历判断
        for(String item : ls){
            //如果是数字直接放入数组
            if(item.matches("\\d+")){
                //数字
                s2.add(item);
            }else if(item.equals("(")){
                //如果是( 放入栈中
                s1.push(item);
            }else if(item.equals(")")){
                //如果是 )
                //依次弹出s1栈顶的运算符,并压入s2, 直到遇到 ( 位置位置结束, 并丢弃
                while (!s1.peek().equals("(")){
                    s2.add(s1.pop());
                }
                //丢弃 (
                s1.pop();
            }else{
                //当item的优先级小于等于栈顶运算符,将s1栈顶的运算符弹出压入s2,再次执行与新的比较
                while (s1.size() != 0 &&   Operation.getValue(s1.peek()) >= Operation.getValue(item)){
                    s2.add(s1.pop());
                }
                s1.push(item);
            }
        }
        //将剩余的数据添加到s2
        while (s1.size() != 0){
            s2.add(s1.pop());
        }
        return s2;
    }

    //将中缀转换为对应的list
    public static List<String> toInfixExpressionList(String s){
        //创建一个列表
        List<String> ls = new ArrayList<>();
        int i = 0;
        String str; // 多位拼接
        char c ;   // 当前字符
        do {
            if((c = s.charAt(i)) <48 || (c = s.charAt(i)) >57  ){
                //非数字
                ls.add(""+c);
                i++;
            }else{
                //数字
                str = "";
                //先判断是否为多位数
                if(i<s.length() && (c = s.charAt(i)) >=48 && (c = s.charAt(i))<=57  ){
                    str+=c;
                    i++;
                }
                ls.add(str);
            }
        }while (i < s.length());
        return ls;
    }

    //将suffix转换为列表
    public static List<String > getListString(String suffixExpression){
        String[] split = suffixExpression.split(" ");
        List<String> list = new ArrayList<>();
        for(String el:split){
            list.add(el);
        }
        return list;
    }
    /*
    * 1. 从左至右扫描,将3 ,4 压入栈
    * 2. 遇到 + 运算符,将 3, 4 弹出栈, 3 + 4 结果为7,将7压入栈
    * 3. 将5 入栈
    * 4. 遇到 x 运算符, 将 5 和 7 弹出栈, 5 X 7 = 35 ;将35 入栈
    * 5. 将6 入栈
    * 6. 遇到运算符 - , 将6 和 35 弹出, 计算35- 6 = 29 结果,为29
    * */
    public static int calculate(List<String> ls){
        //创建一个栈
        Stack<String> stack = new Stack<>();
        //遍历列表
        for (String item : ls) {
            //判断item为什么类型
            if(item.matches("\\d+")){
                //是数字
                stack.push(item);
            }else{
                //运算符
                //弹出两个数,进行运算,再将结果入栈
                int num2 = Integer.parseInt(stack.pop());
                int num1 = Integer.parseInt(stack.pop());
                int res = 0;
                //运算
                if(item.equals("+")){
                    res = num1 + num2;
                }else if (item.equals("-")){
                    res = num1 - num2;
                }else if (item.equals("*")){
                    res = num1 * num2;
                }else if (item.equals("/")){
                    res = num1 / num2;
                }else{
                    throw  new RuntimeException("运算符不正确");
                }
                stack.push(""+res);
            }
        }
        return Integer.parseInt(stack.pop());
    }
}
class Operation{
    private static int ADD = 1;
    private static int SUB = 1;
    private static int MUL = 2;
    private static int DIV = 2;

    public static int getValue(String oper){
        int res = 0;
        switch (oper){
            case "+":
                res = ADD;
                break;
            case "-":
                res = SUB;
                break;
            case "*":
                res = MUL;
                break;
            case "/":
                res = DIV;
                break;
            default:
                System.out.println("没有对应的运算符");
                break;
        }
        return res;
    }
}

```





**完整逆波兰计算器**

1. 小数,多位数
2. 支持 + - * / ()
3. 过滤空白字符,空格,制表符,换页符





```java
package com.yanlaoge;

import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.Stack;
import java.util.regex.Pattern;

public class ReversePolishMultiCalc {
    /**
     * 匹配 + - * / ( ) 运算符
     */
    static final String SYMBOL = "\\+|-|\\*|/|\\(|\\)";
    static final String LEFT = "(";
    static final String RIGHT = ")";
    static final String ADD = "+";
    static final String MINUS = "-";
    static final String TIMES = "*";
    static final String DIVISION = "/";
    /**
     * 加減 + -
     */
    static final int LEVEL_01 = 1;
    /**
     * 乘除 * /
     */
    static final int LEVEL_02 = 2;
    /**
     * 括号
     */
    static final int LEVEL_HIGH = Integer.MAX_VALUE;
    static Stack<String> stack = new Stack<>();
    static List<String> data = Collections.synchronizedList(new ArrayList<String>());

    /**
     * 去除所有空白符
     *
     * @param s
     * @return
     */
    public static String replaceAllBlank(String s) {
// \\s+ 匹配任何空白字符，包括空格、制表符、换页符等等, 等价于[ \f\n\r\t\v]
        return s.replaceAll("\\s+", "");
    }

    /**
     * 判断是不是数字 int double long float
     *
     * @param s
     * @return
     */
    public static boolean isNumber(String s) {
        Pattern pattern = Pattern.compile("^[-\\+]?[.\\d]*$");
        return pattern.matcher(s).matches();
    }

    /**
     * 判断是不是运算符
     *
     * @param s
     * @return
     */
    public static boolean isSymbol(String s) {
        return s.matches(SYMBOL);
    }

    /**
     * 匹配运算等级
     *
     * @param s
     * @return
     */
    public static int calcLevel(String s) {
        if ("+".equals(s) || "-".equals(s)) {
            return LEVEL_01;
        } else if ("*".equals(s) || "/".equals(s)) {
            return LEVEL_02;
        }
        return LEVEL_HIGH;
    }

    /**
     * 匹配
     *
     * @param s
     * @throws Exception
     */
    public static List<String> doMatch(String s) throws Exception {
        if (s == null || "".equals(s.trim())) throw new RuntimeException("data is empty");
        if (!isNumber(s.charAt(0) + "")) throw new RuntimeException("data illeagle,start not with a number");
        s = replaceAllBlank(s);
        String each;
        int start = 0;
        for (int i = 0; i < s.length(); i++) {
            if (isSymbol(s.charAt(i) + "")) {
                each = s.charAt(i) + "";
//栈为空，(操作符，或者 操作符优先级大于栈顶优先级 && 操作符优先级不是( )的优先级 及是 ) 不能直接入栈
                if (stack.isEmpty() || LEFT.equals(each)
                        || ((calcLevel(each) > calcLevel(stack.peek())) && calcLevel(each) < LEVEL_HIGH)) {
                    stack.push(each);
                } else if (!stack.isEmpty() && calcLevel(each) <= calcLevel(stack.peek())) {
//栈非空，操作符优先级小于等于栈顶优先级时出栈入列，直到栈为空，或者遇到了(，最后操作符入栈
                    while (!stack.isEmpty() && calcLevel(each) <= calcLevel(stack.peek())) {
                        if (calcLevel(stack.peek()) == LEVEL_HIGH) {
                            break;
                        }
                        data.add(stack.pop());
                    }
                    stack.push(each);
                } else if (RIGHT.equals(each)) {
// ) 操作符，依次出栈入列直到空栈或者遇到了第一个)操作符，此时)出栈
                    while (!stack.isEmpty() && LEVEL_HIGH >= calcLevel(stack.peek())) {
                        if (LEVEL_HIGH == calcLevel(stack.peek())) {
                            stack.pop();
                            break;
                        }
                        data.add(stack.pop());
                    }
                }
                start = i; //前一个运算符的位置
            } else if (i == s.length() - 1 || isSymbol(s.charAt(i + 1) + "")) {
                each = start == 0 ? s.substring(start, i + 1) : s.substring(start + 1, i + 1);
                if (isNumber(each)) {
                    data.add(each);
                    continue;
                }
                throw new RuntimeException("data not match number");
            }
        }
//如果栈里还有元素，此时元素需要依次出栈入列，可以想象栈里剩下栈顶为/，栈底为+，应该依次出栈入列，可以直接翻转整个 stack 添加到队列
        Collections.reverse(stack);
        data.addAll(new ArrayList<>(stack));
        System.out.println(data);
        return data;
    }

    /**
     * 算出结果
     *
     * @param list
     * @return
     */
    public static Double doCalc(List<String> list) {
        Double d = 0d;
        if (list == null || list.isEmpty()) {
            return null;
        }
        if (list.size() == 1) {
            System.out.println(list);
            d = Double.valueOf(list.get(0));
            return d;
        }
        ArrayList<String> list1 = new ArrayList<>();
        for (int i = 0; i < list.size(); i++) {
            list1.add(list.get(i));
            if (isSymbol(list.get(i))) {
                Double d1 = doTheMath(list.get(i - 2), list.get(i - 1), list.get(i));
                list1.remove(i);
                list1.remove(i - 1);
                list1.set(i - 2, d1 + "");
                list1.addAll(list.subList(i + 1, list.size()));
                break;
            }
        }
        doCalc(list1);
        return d;
    }

    /**
     * 运算
     *
     * @param s1
     * @param s2
     * @param symbol
     * @return
     */
    public static Double doTheMath(String s1, String s2, String symbol) {
        Double result;
        switch (symbol) {
            case ADD:
                result = Double.valueOf(s1) + Double.valueOf(s2);
                break;
            case MINUS:
                result = Double.valueOf(s1) - Double.valueOf(s2);
                break;
            case TIMES:
                result = Double.valueOf(s1) * Double.valueOf(s2);
                break;
            case DIVISION:
                result = Double.valueOf(s1) / Double.valueOf(s2);
                break;
            default:
                result = null;
        }
        return result;
    }

    public static void main(String[] args) {
//String math = "9+(3-1)*3+10/2";
        String math = "12.8 + (2 - 3.55)*4+10/5.0";
        try {
            doCalc(doMatch(math));
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}

```



## 递归



​	递归就是方法自己调用自己,每次调用时传入不同的变量

​	有助于编程者解决复杂问题, 监护代码



### **递归调用机制**

1. 当程序执行的时候, 遇到方法就会开辟一个新的空间
2. 每个空间得数据,都是独立的

​	

![1573543128641](images\1573543128641.png)



### **递归能解决什么问题**

1. 各种数学问题如: 8 皇后问题 , 汉诺塔, 阶乘问题, 迷宫问题, 球和篮子的问题(google 编程大赛) 
2. 各种算法中也会使用到递归，比如快排，归并排序，二分查找，分治算法等. 
3. 将用栈解决的问题-->第归代码比较简洁 



###  递归需要遵守的重要规则 



1. 执行一个方法时，就创建一个新的受保护的独立空间(栈空间) 
2. 方法的局部变量是独立的，不会相互影响, 比如 n 变量 
3. 如果方法中使用的是引用类型变量(比如数组)，就会共享该引用类型的数据. 
4. 递归必须向退出递归的条件逼近，否则就是无限递归,出现 StackOverflowError，死龟了: 栈溢出
5. 当一个方法执行完毕，或者遇到 return，就会返回，遵守谁调用，就将结果返回给谁，同时当方法执行完毕或 者返回时，该方法也就执行完毕 



### 递归-迷宫



**分析:**

1. 每个位置有4中形式 0 = 没走过 ,1 = 墙 ,2 可通过 ,3 = 走不通;
2. map 为地图, i,j 标识地图从哪个位置开始
3. 首先判断是否为2,如果是2就直接返回true
4. 否则判断有没有走过,如果走过就直接返回false;
5. 如果没有走过,就进行下一步判断,
   1. 首先将当前点 设置为 2 ,也就是能通 map\[i][j] = 2;
   2. 如果向下走为true,就返回true ,就是调用自己这个方法将 i+1
   3. 如果向右走为true,就返回true, 就是调用自己这个方法将 j+1
   4. 如果向下走为true,就返回true, 就是调用自己这个方法将 i-1
   5. 如果向左走为true,就返回true, 就是调用自己这个方法将 j-1
   6. 如果都不行, 就返回false,  并将当前点设置为3,也就是走不通



**代码实现:**



```java
package com.yanlaoge;

import java.io.PushbackInputStream;

/**
 * @ClassName: MiGong
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/12 14:41
 **/
public class MiGong {

    public static void main(String[] args) {
        int[][]  map = new int[8][7];
        for (int i = 0; i <7 ; i++) {
            map[0][i] = 1;
            map[7][i] = 1;
        }
        for (int i = 0; i <8 ; i++) {
            map[i][0] = 1;
            map[i][6] = 1;
        }
        map[3][1] = 1;
        map[3][2] = 1;
        System.out.println("地图初始化");

        for (int i = 0; i <8 ; i++) {
            for(int j = 0 ;j<7; j++){
                System.out.print(map[i][j]+" ");
            }
            System.out.println();
        }
        System.out.println("走完的");
        boolean b = setWay(map, 1, 1);
        if(b){
            for (int i = 0; i <8 ; i++) {
                for(int j = 0 ;j<7; j++){
                    System.out.print(map[i][j]+" ");
                }
                System.out.println();
            }
        }
    }

    //使用递归回溯给小球找路
    // 1.map为地图
    // 2. i,j 标识地图从哪个位置开始
    // 3. 如果小球能到 map[6][5]说成功
    // 4. map[i][j] == 0 ,为没走过, 1 为墙, 2 为可通过, 3 为走过,但不通
    // 5. 策略: 下->右->上->左 ,走不通, 再回溯
    public static boolean setWay(int[][] map ,int i, int j){
        //首先判断出口
        if(map[6][5] == 2){
            //成功
            return true;
        }else{
            //不是终点执行
            //判断是否走过没有
            if(map[i][j] == 0 ){
                //没有走过
                //首先将此节点标记为走过的节点
                map[i][j] =2;
                if(setWay(map,i+1,j)){
                    // 向下走
                    return true;
                }else if(setWay(map,i,j+1)){
                    // 向右走
                    return true;
                }else if(setWay(map,i-1,j)){
                    // 向上走
                    return true;
                }else if(setWay(map,i,j-1)){
                    // 向左走
                    return true;
                }else{
                    map[i][j] = 3;
                    return false;
                }
            }else{
                return false;
            }
        }
    }
}


```



### 递归-八皇后(回溯算法)



八皇问题, 是回溯算法的经典案例, 该问题是国际西洋棋棋手马克斯·贝瑟尔于 1848 年提出：在 8×8 格的国际象棋上摆放八个皇后，使其不能互相攻击，即：任意两个皇后都不能处于同一行、 同一列或同一斜线上，问有多少种摆法(92)。 

![1573559486964](images\1573559486964.png)



**思路**

1. 第一个皇后先放第一行第一列 
2. 第二个皇后放在第二行第一列、然后判断是否 OK， 如果不 OK，继续放在第二列、第三列、依次把所有列都 放完，找到一个合适 
3. 继续第三个皇后，还是第一列、第二列……直到第 8 个皇后也能放在一个不冲突的位置，算是找到了一个正确 解 
4. 当得到一个正确解时，在栈回退到上一个栈时，就会开始回溯，即将第一个皇后，放到第一列的所有正确解， 全部得到.
5. 然后回头继续第一个皇后放第二列，后面继续循环执行 1,2,3,4 的步骤 



 理论上应该创建一个二维数组来表示棋盘，但是实际上可以通过算法，用一个一维数组即可解决问题. arr[8] = {0 , 4, 7, 5, 2, 6, 1, 3} //对应 arr 下标 表示第几行，即第几个皇后，arr[i] = val , val 表示第 i+1 个皇后，放在第 i+1 行的第 val+1 列 



**代码**

```java
package com.yanlaoge;

import java.util.zip.CheckedInputStream;

/**
 * @ClassName: Queue8
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/12 16:53
 **/
public class Queue8 {
    // 放置多少个皇后
    int max = 8;
    //放置结果
    int[] array = new int[max];
    //统计多少个方法
    static int count = 0;

    public static void main(String[] args) {
        Queue8 queue8 = new Queue8();
        queue8.check(0);
        System.out.println(count);
    }

    //
    public void check(int n ){
        //如果 n == max 那么说明到最后一个位置了
        if(n == max){
            //打印位置
            print();
            return;
        }
        //依次放置皇后, 并判断是否冲突
        for (int i = 0; i < max; i++) {
            //先把当前这个皇后n,放到该行的第一列
            array[n]= i;
            if(judge(n)){
                // 不冲突
                check(n+1);
            }
        }
        

    }

    //放置的时候, 先判断是否和前面放置的冲突; 同一行,同一列,同一斜线
    public boolean judge(int n){
        // 将当前位置和前面的做比较
        // array[n] == array[i]  判断是否和前一个位置在同一列
        // Math.abs(n-i) == Math.abs(array[n] - array[i])  判断是否和前一个在斜线
        // 假如, 现在n是第二个皇后,  值应该是1  n=1
        // 循环第一次
        // Math.abs(n-i)  --> Math.abs(1-0) = 1
        // Math.abs(array[n] - array[i])  --> Math.abs(array[1] - array[0]) --> 1 - 0 = 1
        //
        for (int i = 0; i <n ; i++) {

            if(array[n] == array[i] || Math.abs(n-i) == Math.abs(array[n] - array[i])){
                return false;
            }
        }
        return true;
    }

    //打印摆放的位置
    public void print(){
        count++;
        for (int i = 0; i < array.length ; i++) {
            System.out.print(array[i] + " ");
        }
        System.out.println();
    }
}


```



## 排序算法

排序也称排序算法(SortAlgorithm)，排序是将一组数据，依指定的顺序进行排列的过程。 



### 排序的分类

1. 内部排序: 指将需要处理的所有数据都加载到内部存储器(内存)中进行排序。 
2. 外部排序法： 数据量过大，无法全部加载到内存中，需要借助外部存储(文件等)进行排序。 3.
3. 常见的排序算法分:

![1573630460990](C:\Users\niunan\AppData\Roaming\Typora\typora-user-images\1573630460990.png)



###  算法的时间复杂度 

####  度量一个程序(算法)执行时间的两种方法 

1. 事后统计的方法 

   这种方法可行, 但是有两个问题：一是要想对设计的算法的运行性能进行评测，需要实际运行该程序；二是所 得时间的统计量依赖于计算机的硬件、软件等环境因素, 这种方式，要在同一台计算机的相同状态下运行，才能比  较那个算法速度更快。 

2. 事前估算的方法 

   通过分析某个算法的时间复杂度来判断哪个算法更优. 



####  时间频度 



 **时间频度**：一个算法花费的时间与算法中语句的执行次数成正比例，哪个算法中语句执行次数多，它花费时间 就多。**一个算法中的语句执行次数称为语句频度或时间频度**。记为 **T(n)**。 



 比如计算 1-100 所有数字之和, 我们设计两种算法： 

![1573713505880](images\1573713505880.png)

 **忽略常数项** 

![1573713539963](images\1573713539963.png)

结论:

1. 2n+20 和 2n 随着 n 变大，执行曲线无限接近, 20 可以忽略 
2. 3n+10 和 3n 随着 n 变大，执行曲线无限接近, 10 可以忽略 



 **忽略低次项** 

![1573713593917](images\1573713593917.png)



 结论: 

1. 2n^2+3n+10 和 2n^2 随着 n 变大, 执行曲线无限接近, 可以忽略 3n+10 
2. n^2+5n+20 和 n^2 随着 n 变大,执行曲线无限接近, 可以忽略 5n+20 



 **忽略系数** 

![1573713641756](images\1573713641756.png)

 结论: 

1. 随着 n 值变大，5n^2+7n 和 3n^2 + 2n ，执行曲线重合, 说明 这种情况下, 5 和 3 可以忽略。 
2. 而 n^3+5n 和 6n^3+4n ，执行曲线分离，说明多少次方式关键 



####  时间复杂度 

1. 一般情况下，**算法中的基本操作语句的重复执行次数是问题规模 n 的某个函数**，用 T(n)表示，若有某个辅 助函数 f(n)，使得当 n 趋近于无穷大时，T(n) / f(n) 的极限值为不等于零的常数，则称 f(n)是 T(n)的同数量级函数。 记作 **T(n)=Ｏ( f(n) )**，称Ｏ( f(n) ) 为算法的渐进时间复杂度，简称时间复杂度。
2. T(n) 不同，但时间复杂度可能相同。 如：T(n)=n²+7n+6 与 T(n)=3n²+2n+2 它们的 T(n) 不同，但时间复杂 度相同，都为 **O(n²)**。 
3. 计算时间复杂度的方法： 
   * 用常数 1 代替运行时间中的所有加法常数 T(n)=n²+7n+6 => T(n)=n²+7n+1 
   * 修改后的运行次数函数中，只保留最高阶项 T(n)=n²+7n+1 => T(n) = n² 
   * 去除最高阶项的系数 T(n) = n² => T(n) = n² => O(n²) 



####  常见的时间复杂度 

1. 常数阶 O(1) 
2. 对数阶 O(log2n) 
3. 线性阶 O(n) 
4. 线性对数阶 O(nlog2n) 
5. 平方阶 O(n^2) 
6. 立方阶 O(n^3) 
7. k 次方阶 O(n^k) 
8. 指数阶 O(2^n) 



 **常见的时间复杂度对应的图**: 

![1573713896441](images\1573713896441.png)

 **说明**： 

1. 常见的算法时间复杂度由小到大依次为：**Ο(1)＜Ο(log2n)＜Ο(n)＜Ο(nlog2n)＜Ο(n2)＜Ο(n3)＜ Ο(nk) ＜ Ο(2n)** ，随着问题规模 n 的不断增大，上述时间复杂度不断增大，算法的执行效率越低 
2. 从图中可见，我们应该尽可能避免使用指数阶的算法 



1. 常数阶 O(1) ![1573714171398](images\1573714171398.png)

2. 对数阶 O(log2n) 

   ![1573714244950](images\1573714244950.png)

3. 线性阶 O(n) 

   ![1573714273518](images\1573714273518.png)

4. 线性对数阶 O(nlogN) 

   ![1573714293924](images\1573714293924.png)

5. 平方阶 O(n²) 

   ![1573714318114](images\1573714318114.png)

6. 立方阶 O(n³)、K 次方阶 O(n^k) 

   说明：参考上面的 O(n²) 去理解就好了，O(n³)相当于三层 n 循环，其它的类似 

   



####  平均时间复杂度和最坏时间复杂度 



1. 平均时间复杂度是指所有可能的输入实例均以等概率出现的情况下，该算法的运行时间。 
2. 最坏情况下的时间复杂度称最坏时间复杂度。一般讨论的时间复杂度均是最坏情况下的时间复杂度。这样做的 原因是：最坏情况下的时间复杂度是算法在任何输入实例上运行时间的界限，这就保证了算法的运行时间不会 比最坏情况更长。 
3. 平均时间复杂度和最坏时间复杂度是否一致，和算法有关(如图:) 

![1573714371977](images\1573714371977.png)

 

### 算法的空间复杂度简介 

1. 类似于时间复杂度的讨论，一个算法的空间复杂度(Space Complexity)定义为该算法所耗费的存储空间，它也是 问题规模 n 的函数。 
2. 空间复杂度(Space Complexity)是对一个算法在运行过程中临时占用存储空间大小的量度。有的算法需要占用的 临时工作单元数与解决问题的规模 n 有关，它随着 n 的增大而增大，当 n 较大时，将占用较多的存储单元，例 如快速排序和归并排序算法, 基数排序就属于这种情况 
3. 在做算法分析时，主要讨论的是时间复杂度。从用户使用体验上看，更看重的程序执行的速度。一些缓存产品 (redis, memcache)和算法(基数排序)本质就是用空间换时间.  

### 1.冒泡排序 

 **冒泡排序（Bubble Sorting）**的基本思想是：通过对待排序序列从前向后（从下标较小的元素开始）,**依次比较 相邻元素的值，若发现逆序则交换**，使值较大的元素逐渐从前移向后部，就象水底下的气泡一样逐渐向上冒。 



 **优化**： 因为排序的过程中，各元素不断接近自己的位置，**如果一趟比较下来没有进行过交换，就说明序列有序，**因此要在 排序过程中设置一个标志 flag 判断元素是否进行过交换。从而减少不必要的比较。(这里说的优化，可以在冒泡排 序写好后，在进行) 



**思路**

![1573714497192](images\1573714497192.png)



 小结上面的图解过程: 

1. 一共进行 数组的大小-1 次 大的循环 
2. 每一趟排序的次数在逐渐的减少 
3. 如果我们发现在某趟排序中，没有发生一次交换， 可以提前结束冒泡排序。这个就是优化 



**代码**

```java
import java.lang.reflect.AnnotatedArrayType;
import java.util.Arrays;
import java.util.Date;

/**
 * @ClassName: BubbleSort
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/13 18:32
 **/
public class BubbleSort {

    public static void main(String[] args) {
//        int[] arr = {3 , 9 ,-1 ,10 ,-2};

        int[] arr = new int[80000];

        for (int i = 0; i <80000 ; i++) {
            arr[i] = (int)(Math.random() * 800000);
        }
        long start = System.currentTimeMillis();
        bubbleSort(arr);
        long end = System.currentTimeMillis();
        System.out.println("运行时间:"+((end-start) / 1000) +" ms");


        //因为已经出来一个最大的数了, 需要排除, 所以遍历的时候次数减一
//        for (int j = 0; j< arr.length -1 -1;j++){
//            //对比两个数大小, 如果前数大于后数,那么交换位置
//            if(arr[j] > arr[j+1]){
//                temp = arr[j];
//                arr[j] = arr[j+1];
//                arr[j+1] = temp;
//            }
//        }
//        System.out.println(Arrays.toString(arr));
//
//        //因为已经出来一个最大的数了, 需要排除, 所以遍历的时候次数减一
//        for (int j = 0; j< arr.length -1 -2;j++){
//            //对比两个数大小, 如果前数大于后数,那么交换位置
//            if(arr[j] > arr[j+1]){
//                temp = arr[j];
//                arr[j] = arr[j+1];
//                arr[j+1] = temp;
//            }
//        }
//        System.out.println(Arrays.toString(arr));
//
//        //因为已经出来一个最大的数了, 需要排除, 所以遍历的时候次数减一
//        for (int j = 0; j< arr.length -1 -3;j++){
//            //对比两个数大小, 如果前数大于后数,那么交换位置
//            if(arr[j] > arr[j+1]){
//                temp = arr[j];
//                arr[j] = arr[j+1];
//                arr[j+1] = temp;
//            }
//        }
//        System.out.println(Arrays.toString(arr));


    }

    private static void bubbleSort(int[] arr) {
        //初始化一个变量,用于交换的时候
        int temp = 0;
        //只要循环数组大小-1次, 因为最后一个数本来就是最小了, 就不用再次排序了
        //优化:
        //如果当前循环一次没有进行交换变量,说明已经有序了,就不用交换,退出循环
        boolean flag = false; // 判断是否进入交换
        for (int i = 0; i <arr.length -1 ; i++) {
            //进行循环
            for (int j = 0; j< arr.length -1 - i;j++){
                //对比两个数大小, 如果前数大于后数,那么交换位置
                if(arr[j] > arr[j+1]){
                    flag =true;
                    temp = arr[j];
                    arr[j] = arr[j+1];
                    arr[j+1] = temp;
                }
            }
//            System.out.println("第"+i+"次:");
//            System.out.println(Arrays.toString(arr));

            if(flag){
                flag = false;
            }else {
                break;
            }
        }
    }


}


```



### 2.选择排序

 

 选择式排序也属于内部排序法，是从欲排序的数据中，按指定的规则选出某一元素，再依规定交换位置后达到 排序的目的。 



**思路**

**选择排序（select sorting）**也是一种简单的排序方法。它的基本思想是：

 	第一次从 arr[0]~arr[n-1]中选取最小值， 与 arr[0]交换，第二次从 arr[1]~arr[n-1]中选取最小值，与 arr[1]交换，第三次从 arr[2]~arr[n-1]中选取最小值，与 arr[2] 交换，…，第 i 次从 arr[i-1]~arr[n-1]中选取最小值，与 arr[i-1]交换，…, 第 n-1 次从 arr[n-2]~arr[n-1]中选取最小值， 与 arr[n-2]交换，总共通过 n-1 次，得到一个按排序码从小到大排列的有序序列。 



**图解**



![1573717566244](images\1573717566244.png)





![1573718151176](images\1573718151176.png)



逐步推导
定义一个最小值 ,初始化为arr[0]位置的值,
定义一个保存最小值的下标,用于后面交换位置时使用;
然后开始循环判断,如果当前这个大于当前循环的值, 那么将最小值设置为当前循环的值, 最后再将最小值, 和开头进行交换



**案例**

 有一群牛 , 颜值分别是 101, 34, 119, 1 请使用选择排序从低到高进行排序 [101, 34, 119, 1] 

![1573718181453](images\1573718181453.png)



**代码**

```java
import java.util.Arrays;

/**
 * @ClassName: SelectSort
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/14 14:04
 **/
public class SelectSort {
    public static void main(String[] args) {
//        int[] arr = {101,34,119,1};
//        selectSort(arr);

        int[] arr = new int[80000];

        for (int i = 0; i <80000 ; i++) {
            arr[i] = (int)(Math.random() * 800000);
        }
        long start = System.currentTimeMillis();
        selectSort(arr);
        long end = System.currentTimeMillis();
        System.out.println("运行时间:"+((end-start) / 1000) +" ms");
    }

    public static void selectSort(int[] arr){

        for (int i = 0; i <arr.length -1 ; i++) {
            int minIndex = i;
            int min = arr[i];
            //因为第一个值已经取出最为最小值,所以循环从第二个值开始
            for(int j = i +1; j< arr.length; j++){
                if(min > arr[j]){
                    min = arr[j];
                    minIndex = j;
                }
            }
            //循环完之后, 就会得到一个最小值,然后将最小值,和arr[0]进行交换
            if(minIndex  !=i  ){
                arr[minIndex] = arr[i];
                arr[i] = min;
            }
//            System.out.println(Arrays.toString(arr));
        }

        /*
        //逐步推导
        //定义一个最小值 ,初始化为arr[0]位置的值,
        // 然后开始循环判断,如果当前这个大于当前循环的值, 那么将最小值设置为当前循环的值, 最后再将最小值, 和开头进行交换
        int minIndex = 0;
        int min = arr[0];
        //因为第一个值已经取出最为最小值,所以循环从第二个值开始
        for(int j = 0 +1; j< arr.length; j++){
            if(min > arr[j]){
                min = arr[j];
                minIndex = j;
            }
        }
        //循环完之后, 就会得到一个最小值,然后将最小值,和arr[0]进行交换
        if(minIndex !=0 ){
            arr[minIndex] = arr[0];
            arr[0] = min;
        }
        System.out.println(Arrays.toString(arr));

         minIndex = 1;
         min = arr[1];
        //因为第一个值已经取出最为最小值,所以循环从第二个值开始
        for(int j = 1 +1; j< arr.length; j++){
            if(min > arr[j]){
                min = arr[j];
                minIndex = j;
            }
        }
        //循环完之后, 就会得到一个最小值,然后将最小值,和arr[0]进行交换
        if(minIndex !=1 ){
            arr[minIndex] = arr[1];
            arr[1] = min;
        }
        System.out.println(Arrays.toString(arr));

        minIndex = 2;
        min = arr[2];
        //因为第一个值已经取出最为最小值,所以循环从第二个值开始
        for(int j = 2 +1; j< arr.length; j++){
            if(min > arr[j]){
                min = arr[j];
                minIndex = j;
            }
        }
        //循环完之后, 就会得到一个最小值,然后将最小值,和arr[0]进行交换
        if(minIndex !=2 ){
            arr[minIndex] = arr[2];
            arr[2] = min;
        }
        System.out.println(Arrays.toString(arr));

         */
    }
}


```



### 3.插入排序



 插入式排序属于内部排序法，是对于欲排序的元素以插入的方式找寻该元素的适当位置，以达到排序的目的。 



**思想**

 **插入排序（Insertion Sorting）**的基本思想是：**把 n 个待排序的元素看成为一个有序表和一个无序表**，开始时有 **序表中只包含一个元素**，无序表中包含有 **n-1** 个元素，排序过程中每次从无序表中取出第一个元素，把它的排 序码依次与有序表元素的排序码进行比较，将它插入到有序表中的适当位置，使之成为新的有序表。 



**图解**



![1573722827109](images\1573722827109.png)



**案列**

 有一群小牛, 考试成绩分别是 101, 34, 119, 1 请从小到大排序 

一次推导分析:

1. 首先初始化一个带插入数据 **insertValue**, 这个数据为 **arr[1]** , 因为是从第一个开始;
2. 再初始化一个下标 **insertIndex**, 为前一个数的下表  也就是**arr[1-1]**;
3. 之后开始循环遍历,如果 带插入这个数小于前面的那个数, 那么久将前面那个数后移, **arr[insertIndex +1] = arr[insertIndex]**
4. 移动之后需要将待插入下表-1, 继续和前面的数进行比较 **insertIndex -- **
5. 当循环结束之后,当前 **insertIndex + 1**的位置就是代入数据的位置, 因为 insertIndex 位置实际上市前一个数的位置, 我们需要待插入的数,插入在他后面.也就是 **arr[insertIndex +1 ]  = insertValue**





**代码**

```java
import java.lang.reflect.Array;
import java.util.Arrays;

/**
 * @ClassName: InsertSort
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/14 15:13
 **/
public class InsertSort {

    public static void main(String[] args) {
//        int[] arr = {101,34,119,1,-1,89};
//        insertSort(arr);

        int[] arr = new int[80000];
        for (int i = 0; i < 80000 ; i++) {
            arr[i] = (int)(Math.random() * 8000000);
        }
        long start = System.currentTimeMillis();
        insertSort(arr);
        long end = System.currentTimeMillis();
        System.out.println("运行时间:"+((end-start)) +" ms");
//        System.out.println(Arrays.toString(arr));
    }

    public static void insertSort(int[] arr){
        // 推导之后,使用for循环
        int insertValue = 0;
        int insertIndex = 0;
        for (int i = 1; i < arr.length; i++) {
            insertValue = arr[i];
            // 待插入数索引,因为是需要跟前一个数进行比较,所以应该是0
            insertIndex = i - 1;  // 1是待插入数的索引,应该和他前面的那个数进行比较, 就需要-1

            //进行循环判断 当前数是否小于之前的数,如果小于, 那么就将前数往后移
            while (insertIndex >= 0 && insertValue < arr[insertIndex]){
                arr[insertIndex +1] = arr[insertIndex]; // 变成 {101,101,119,1};
                insertIndex --; //
            }
            //退出循环时, 插入位置找到,为 insertIndex +1
            //因为insertIndex是前一个的下标
            if(insertIndex+1 != i){
                arr[insertIndex +1] = insertValue;
            }
//            System.out.println(Arrays.toString(arr));
        }

        /*
        //第一轮,{101,34,119,1} => {34,101,119,1};
        //101已经在有序列表里面了, 所以应该是给34找位置
        // 待插入数值
        int insertValue = arr[1];
        // 待插入数索引,因为是需要跟前一个数进行比较,所以应该是0
        int insertIndex = 1 - 1;  // 1是待插入数的索引,应该和他前面的那个数进行比较, 就需要-1

        //进行循环判断 当前数是否小于之前的数,如果小于, 那么就将前数往后移
        while (insertIndex >= 0 && insertValue < arr[insertIndex]){
            arr[insertIndex +1] = arr[insertIndex]; // 变成 {101,101,119,1};
            insertIndex --; //
        }
        //退出循环时, 插入位置找到,为 insertIndex +1
        //因为insertIndex是前一个的下标
        arr[insertIndex +1] = insertValue;
        System.out.println(Arrays.toString(arr));


        // 待插入数值
        insertValue = arr[2];
        // 待插入数索引,因为是需要跟前一个数进行比较,所以应该是0
        insertIndex = 2 - 1;  // 1是待插入数的索引,应该和他前面的那个数进行比较, 就需要-1

        //进行循环判断 当前数是否小于之前的数,如果小于, 那么就将前数往后移
        while (insertIndex >= 0 && insertValue < arr[insertIndex]){
            arr[insertIndex +1] = arr[insertIndex]; // 变成 {101,101,119,1};
            insertIndex --; //
        }
        //退出循环时, 插入位置找到,为 insertIndex +1
        //因为insertIndex是前一个的下标
        arr[insertIndex +1] = insertValue;
        System.out.println(Arrays.toString(arr));


        // 待插入数值
        insertValue = arr[3];
        // 待插入数索引,因为是需要跟前一个数进行比较,所以应该是0
        insertIndex = 3 - 1;  // 1是待插入数的索引,应该和他前面的那个数进行比较, 就需要-1

        //进行循环判断 当前数是否小于之前的数,如果小于, 那么就将前数往后移
        while (insertIndex >= 0 && insertValue < arr[insertIndex]){
            arr[insertIndex +1] = arr[insertIndex]; // 变成 {101,101,119,1};
            insertIndex --; //
        }
        //退出循环时, 插入位置找到,为 insertIndex +1
        //因为insertIndex是前一个的下标
        arr[insertIndex +1] = insertValue;
        System.out.println(Arrays.toString(arr));



         */
    }
}


```



### 4.希尔排序

 简单插入排序存在的问题 

 我们看简单的插入排序可能存在的问题. 数组 arr = {2,3,4,5,6,1} 这时需要插入的数 1(最小), 这样的过程是： {2,3,4,5,6,6} 

{2,3,4,5,5,6}

 {2,3,4,4,5,6}

 {2,3,3,4,5,6}

 {2,2,3,4,5,6}

 {1,2,3,4,5,6}

 **结论: 当需要插入的数是较小的数时，后移的次数明显增多，对效率有影响.**  



**希尔排序介绍**

 希尔排序是希尔（Donald Shell）于 1959 年提出的一种排序算法。希尔排序也是一种插入排序，它是简单插入  排序经过改进之后的一个**更高效的版本**，也称为**缩小增量排序**。 



**思想**

 希尔排序是把记录按下标的一定增量分组，对每组使用直接插入排序算法排序；随着增量逐渐减少，每组包含 的关键词越来越多，当**增量减至 1** 时，整个文件恰被分成一组，算法便终止 



**图解**

![1573734585141](images\1573734585141.png)

![1573734615590](images\1573734615590.png)



**案例**

 有一群小牛, 考试成绩分别是 {8,9,1,7,2,3,5,4,6,0} 请从小到大排序. 请分别使用 

1. 希尔排序时， 对有序序列在插入时采用交换法, 并测试排序速度. 
2. 希尔排序时， 对有序序列在插入时采用移动法, 并测试排序速度 



 

```java
import java.io.Serializable;
import java.time.temporal.Temporal;
import java.util.Arrays;

/**
 * @ClassName: ShellSort
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/14 16:52
 **/
public class ShellSort {

    public static void main(String[] args) {
//        int[] arr = {8,9,1,7,2,3,5,4,6,0};
//        shellSort(arr);

        int[] arr = new int[80000];
        for (int i = 0; i < 80000 ; i++) {
            arr[i] = (int)(Math.random() * 8000000);
        }
        long start = System.currentTimeMillis();
        shellSort2(arr);
        long end = System.currentTimeMillis();
        System.out.println("运行时间:"+((end-start)) +" ms");

    }

    public static void shellSort2(int[] arr ){
        for (int gap = arr.length /2 ; gap >0 ; gap /= 2){
            for (int i = gap;i < arr.length; i++){
                // 保存一下
                int j = i;
                int temp = arr[j];
                //判断当前数, 是否大于前一个步长的数
                if(arr[j] < arr[j-gap]){
                    // 循环判断, 当前的数, 是否小于前一个步长的数
                    while (j -gap >=0 && temp < arr[j-gap]){
                        //如果小于, 就让大的数等于小的数, 也就是后移
                        arr[j] = arr[j-gap];
                        // 后移之后,将下表再减去步长, 往前移移动,再次进行比较
                        j -= gap;
                    }
                }
                //循环完之后, 就得到了应该插入的位置
                arr[j] = temp;
            }
        }
//        System.out.println(Arrays.toString(arr));
    }

    public static void shellSort(int[] arr){
        int temp = 0;
        for (int gap = arr.length /2 ; gap >0 ; gap /= 2){
            for (int i = gap; i < arr.length ; i++) {
                //遍历各组中的元素(共5组,每组两个元素),步长5
                for (int j = i-gap;j>=0;j -=gap ){
                    if(arr[j] > arr[j+gap]){
                        temp = arr[j];
                        arr[j] = arr[j+gap];
                        arr[j+gap] = temp;
                    }
                }
            }
        }
//        System.out.println(Arrays.toString(arr));

        /*
        int temp = 0;
        //第一轮,将10个数分成5组
        for (int i = 5; i < arr.length ; i++) {
            //遍历各组中的元素(共5组,每组两个元素),步长5
            for (int j = i-5;j>=0;j -=5 ){
                if(arr[j] > arr[j+5]){
                    temp = arr[j];
                    arr[j] = arr[j+5];
                    arr[j+5] = temp;
                }
            }
        }
        System.out.println(Arrays.toString(arr));

        //第2轮,将10个数分成5组
        for (int i = 2; i < arr.length ; i++) {
            //遍历各组中的元素(共5组,每组两个元素),步长5
            for (int j = i-2;j>=0;j -=2 ){
                if(arr[j] > arr[j+2]){
                    temp = arr[j];
                    arr[j] = arr[j+2];
                    arr[j+2] = temp;
                }
            }
        }
        System.out.println(Arrays.toString(arr));

        //第3轮,将10个数分成5组
        for (int i = 1; i < arr.length ; i++) {
            //遍历各组中的元素(共5组,每组两个元素),步长5
            for (int j = i-1;j>=0;j -=1 ){
                if(arr[j] > arr[j+1]){
                    temp = arr[j];
                    arr[j] = arr[j+1];
                    arr[j+1] = temp;
                }
            }
        }
        System.out.println(Arrays.toString(arr));

         */
    }
}


```



### 5.快速排序

 **快速排序（Quicksort）**是对**冒泡排序**的一种改进。基本思想是：通过一趟排序将要排序的数据分割成独立的两 部分，其中一部分的所有数据都比另外一部分的所有数据都要小，然后再按此方法对这两部分数据分别进行快速排 序，**整个排序过程可以递归进行**，以此达到整个数据变成有序序列 

 

**分解**

![1573807129193](images\1573807129193.png)





![1573811238103](images\1573811238103.png)



**案列**

 要求: 对 [-9,78,0,23,-567,70] 进行从小到大的排序，要求使用快速排序法。【测试 8w 和 800w】 说明[验证分析]: 

1. 如果取消左右递归，结果是 -9 -567 0 23 78 70 
2. 如果取消右递归,结果是 -567 -9 0 23 78 70 
3. 如果取消左递归,结果是 -9 -567 0 23 70 78 



**代码**

```java
import java.util.Arrays;

/**
 * @ClassName: QuickSort
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/15 15:45
 **/
public class QuickSort {
    public static void main(String[] args) {
        int[] arr = {-9, 78, 0, 23, -567, 70,23,11,-4};
        quickSort(arr, 0, arr.length - 1);
        System.out.println(Arrays.toString(arr));
    }

    public static void  quickSort(int[] arr, int left,int right){
        int l = left;
        int r = right;
        //获取中间值
        int pivot  = arr[(l+r)/2];
        int temp = 0;
        //循环
        while (l<r){
            // 左边循环判断是否大于中间值,
            while (arr[l]<pivot){
                l++;
            }
            // 右边循环判断是否小于中间值,
            while (arr[r] > pivot){
                r --;
            }
            // 两个循环结束,如果 左边大于右边了, 那么结束循环
            if(l>=r){
                break;
            }
            // 如果找到, 就将位置进行互换
            temp = arr[l];
            arr[l] = arr[r];
            arr[r] = temp;
            // 位置转换之后, 的值为中间的值的话, 相应的进行++ 或 --,
            if(arr[l] == pivot){
                r--;
            }
            if(arr[r] == pivot){
                l++;
            }

        }
        //大循环结束,就已经将数组以中间数,分开了, 但是左右两边并没有顺序
        // 如果l == r , l++ , r-- ,要不然循环退不出来
        if( l == r){
            l++;
            r--;
        }
        // 进行左右两边的递归排序
        //向左递归
        if(left < r){
            quickSort(arr,left,r);
        }
        //向右递归
        if(right > l){
            quickSort(arr,l,right);
        }
    }




}


```



### 6.归并排序

 **归并排序（MERGE-SORT）**是利用归并的思想实现的排序方法，该算法采用经典的**分治（divide-and-conquer） 策略**（分治法将问题分(divide)成一些**小的问题然后递归求解**，而治(conquer)的阶段则将分的阶段得到的各答案"修 补"在一起，即分而治之) 



**图解**

![1573823021249](images\1573823021249.png)



**思路**

 再来看看治阶段，我们需要将两个已经有序的子序列合并成一个有序序列，比如上图中的最后一次合并，要将 [4,5,7,8]和[1,2,3,6]两个已经有序的子序列，合并为最终序列[1,2,3,4,5,6,7,8]，来看下实现步骤 



![1573823056730](images\1573823056730.png)



**案例**

 给你一个数组, val arr = Array(8, 4, 5, 7, 1, 3, 6, 2 ), 请使用归并排序完成排序。 



**代码**

```java
import java.time.chrono.MinguoChronology;
import java.util.Arrays;

/**
 * @ClassName: MergetSort
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/15 18:38
 **/
public class MergetSort {

    public static void main(String[] args) {
        int[] arr = {8,4,5,7,1,3,6,2};
        int[] temp = new int[arr.length];

        mergeSort(arr,0,arr.length-1,temp);
        System.out.println(Arrays.toString(arr));
    }

    //拆分+合并
    public static void mergeSort(int[] arr, int left ,int right,int[] temp){
        if(left < right){
            int mid = (left + right) / 2;
            mergeSort(arr,left,mid,temp);
            mergeSort(arr,mid+1,right,temp);
            merge(arr,left,mid,right,temp);
        }
    }


    public static void merge(int[] arr,int left ,int mid, int right, int[] temp){
        //右侧下标
        int i = left;
        //左侧下标
        int j = mid +1;
        //temp 下标
        int t = 0;


        //1.对比两组数, 将小的依次拷贝到temp
        //拷贝之后下标后移
        while (i<=mid && j <=right){
            if(arr[i] <= arr[j]){
                temp[t] = arr[i];
                i++;
                t++;
            }else{
                temp[t] = arr[j];
                t++;
                j++;
            }
        }

        //2.上面执行完之后,可能两组会有剩余的,将其拷贝到temp
        while (i<=mid){
            temp[t] = arr[i];
            i++;
            t++;
        }

        while (j<=right){
            temp[t] = arr[j];
            j++;
            t++;
        }

        //3.将temp的元素拷贝到arr
        //每次拷贝时, 其实, 都不一样
        //第一次: tempLeft = 0, right = 1;
        //最后一次: tempLeft = 0 ,right = 7;
        t = 0;
        int tempLeft = left;  //每次分割,合并都不一样.
        System.out.println("left:"+tempLeft);
        System.out.println("right:"+right);
        while (tempLeft <= right){
            arr[tempLeft] = temp[t];
            t ++;
            tempLeft ++;
        }
    }
}


```



### 7.基数排序

1. 基数排序（radix sort）属于“分配式排序”（distribution sort），又称“桶子法”（bucket sort）或 bin sort，顾 名思义，它是通过键值的各个位的值，将要排序的元素分配至某些“桶”中，达到排序的作用 
2. 基数排序法是属于稳定性的排序，基数排序法的是效率高的稳定性排序法 
3. 基数排序(Radix Sort)是桶排序的扩展 
4. 基数排序是 1887 年赫尔曼·何乐礼发明的。它是这样实现的：将整数按位数切割成不同的数字，然后按每个 位数分别比较。 



 **思想** 

1. 将所有待比较数值统一为同样的数位长度，数位较短的数前面补零。然后，从最低位开始，依次进行一次排序。 这样从最低位排序一直到最高位排序完成以后, 数列就变成一个有序序列。 
2. 这样说明，比较难理解，下面我们看一个图文解释，理解基数排序的步骤 



**图解**

![1573953065413](images\1573953065413.png)

![1573953079566](images\1573953079566.png)



**案例**

 要求：将数组 {53, 3, 542, 748, 14, 214} 使用基数排序, 进行升序排序 



**代码**

```java
import java.lang.reflect.Array;
import java.util.Arrays;

/**
 * @ClassName: RadixSort
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/16 22:15
 **/
public class RadixSort {

    public static void main(String[] args) {
        int[] arr = {53,3,4,342,555,13,214};
        radixSort(arr);
    }

    public static void  radixSort(int[] arr){

        //获取最大的位数
        int max = arr[0];
        for (int i = 0; i < arr.length ; i++) {
            if(arr[i] > max){
                max = arr[i];
            }
        }
        //位数长度
        int maxLength = (max+"").length();

        //定义一个二维数组,标识10个桶,每个桶就是一个数组
        int[][] bucket = new int[10][arr.length];
        //为了记录每个桶实际存放了多少个数据.顶一个数组来记录各个桶每次放入数据的个数
        int[] buketElementCounts = new int[10];

        //遍历位数
        for (int i = 0,n = 1; i <maxLength ; i++,n*=10) {
            // 第一轮,取个位数
            for (int j = 0; j < arr.length; j++) {
                int digitOfElement = arr[j] / n % 10;
                bucket[digitOfElement][buketElementCounts[digitOfElement]] = arr[j];
                buketElementCounts[digitOfElement] ++;
            }

            //按照桶的顺序取出数,放回数组
            int index = 0;
            for (int k = 0;k < buketElementCounts.length; k++){
                //判断桶中是否有数
                if(buketElementCounts[k] != 0){
                    //有.就遍历桶
                    for(int l = 0;l < buketElementCounts[k];l++){
                        //添加到原数组
                        arr[index++] = bucket[k][l];
                    }
                }
                //将每个桶里的数放回去之后, 将每个桶的初始化;
                //方便后面使用
                buketElementCounts[k] = 0;
            }

            System.out.println(Arrays.toString(arr));
        }



    /*
        // 第一轮,取个位数
        for (int j = 0; j < arr.length; j++) {
            int digitOfElement = arr[j] % 10;
            bucket[digitOfElement][buketElementCounts[digitOfElement]] = arr[j];
            buketElementCounts[digitOfElement] ++;
        }

        //按照桶的顺序取出数,放回数组
        int index = 0;
        for (int k = 0;k < buketElementCounts.length; k++){
            //判断桶中是否有数
            if(buketElementCounts[k] != 0){
                //有.就遍历桶
                for(int l = 0;l < buketElementCounts[k];l++){
                    //添加到原数组
                    arr[index++] = bucket[k][l];
                }
            }
            //将每个桶里的数放回去之后, 将每个桶的初始化;
            //方便后面使用
            buketElementCounts[k] = 0;
        }

        System.out.println(Arrays.toString(arr));


        // 第2轮,取个位数
        for (int j = 0; j < arr.length; j++) {
            int digitOfElement = arr[j] /10 % 10;
            bucket[digitOfElement][buketElementCounts[digitOfElement]] = arr[j];
            buketElementCounts[digitOfElement] ++;
        }

        //按照桶的顺序取出数,放回数组
        index = 0;
        for (int k = 0;k < buketElementCounts.length; k++){
            //判断桶中是否有数
            if(buketElementCounts[k] != 0){
                //有.就遍历桶
                for(int l = 0;l < buketElementCounts[k];l++){
                    //添加到原数组
                    arr[index++] = bucket[k][l];
                }
            }
            //将每个桶里的数放回去之后, 将每个桶的初始化;
            //方便后面使用
            buketElementCounts[k] = 0;
        }

        System.out.println(Arrays.toString(arr));

        // 第3轮,取个位数
        for (int j = 0; j < arr.length; j++) {
            int digitOfElement = arr[j] /100 % 10;
            bucket[digitOfElement][buketElementCounts[digitOfElement]] = arr[j];
            buketElementCounts[digitOfElement] ++;
        }

        //按照桶的顺序取出数,放回数组
        index = 0;
        for (int k = 0;k < buketElementCounts.length; k++){
            //判断桶中是否有数
            if(buketElementCounts[k] != 0){
                //有.就遍历桶
                for(int l = 0;l < buketElementCounts[k];l++){
                    //添加到原数组
                    arr[index++] = bucket[k][l];
                }
            }
            //将每个桶里的数放回去之后, 将每个桶的初始化;
            //方便后面使用
            buketElementCounts[k] = 0;
        }

        System.out.println(Arrays.toString(arr));

     */
    }
}


```



注意

> 1. 基数排序是对传统桶排序的扩展，速度很快. 
> 2. 基数排序是经典的空间换时间的方式，占用内存很大, 当对海量数据排序时，容易造成 OutOfMemoryError 。
> 3. 基数排序时稳定的。[注:假定在待排序的记录序列中，存在多个具有相同的关键字的记录，若经过排序，这些 记录的相对次序保持不变，即在原序列中，r[i]=r[j]，且 r[i]在 r[j]之前，而在排序后的序列中，r[i]仍在 r[j]之前， 则称这种排序算法是稳定的；否则称为不稳定的] 
> 4. 有负数的数组，我们不用基数排序来进行排序, 如果要支持负数，参考: https://code.i-harness.com/zh-CN/q/e98fa9 



### 常用排序算法总结和对比





![1573953788211](images\1573953788211.png)



**解释**

* 稳定：如果 a 原本在 b 前面，而 a=b，排序之后 a 仍然在 b 的前面； 
* 不稳定：如果 a 原本在 b 的前面，而 a=b，排序之后 a 可能会出现在 b 的后面； 
* 内排序：所有排序操作都在内存中完成； 
* 外排序：由于数据太大，因此把数据放在磁盘中，而排序通过磁盘和内存的数据传输才能进行； 
* 时间复杂度： 一个算法执行所耗费的时间。 
* 空间复杂度：运行完一个程序所需内存的大小。 
* n: 数据规模 8) k: “桶”的个数 
* In-place: 不占用额外内存 
* Out-place: 占用额外内存 

 

## 查找算法

 在 java 中，我们常用的查找有四种: 

1. 顺序(线性)查找
2. 二分查找/折半查找 
3. 插值查找 
4. 斐波那契查找 



###  线性查找算法

  有一个数列：

​	 {1,8, 10, 89, 1000, 1234} ，

判断数列中是否包含此名称【顺序查找】 要求: 如果找到了，就提 示找到，并给出下标值。 

**思路**

​	直接循环判断查找就行



**代码**

```java
package com.yanlaoge;

/**
 * @ClassName: SeqSearch
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/17 10:10
 **/
public class SeqSearch {
    public static void main(String[] args) {
        int[] arr ={1,9,11,-1,34,89};
        int res = seqSearch(arr, 9);
        System.out.println(res);
    }

    public static int seqSearch(int[] arr,int findVal){
        for (int i = 0; i < arr.length; i++) {
            if(arr[i]==findVal){
                return i;
            }
        }
        return  -1;
    }
}


```



### 二分查找



**思路**

将一个数组, 从中间分开, 判断查找的值大于或小于中间值, 如果大于中间值,那么就从右边进行递归查找, 反之亦然, 查找到就返回相应.



**图解**



![1573960589074](images\1573960589074.png)



**案列**

给一组数:  {1,8, 10, 89, 1000, ，1234}

使用二分查找找出给定值的下表



 附加：增加了找到所有的满足条件的元素下标: 

课后思考题： {1,8, 10, 89, 1000, 1000，1234} 当一个有序数组中，有多个相同的数值时，如何将所有的数值 都查找到，比如这里的 1000.  



**代码**

方法一: 查找单个

方法二: 查找多个

```java
package com.yanlaoge;

import java.util.ArrayList;
import java.util.List;

/**
 * @ClassName: BinarySearch
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/17 8:54
 **/
public class BinarySearch {
    public static void main(String[] args) {
        int arr[] = {1,8,10,10,89,1000,10,1234};
//        int res = binarySearch(arr, 0, arr.length - 1, 10);
        List<Integer> integers = binarySearch2(arr, 0, arr.length - 1, 10);
        System.out.println(integers);
    }


    /**
     * @Description:  查找单个
     * @Date:  2019/11/17
     * @Param: [arr, left, right, f indValue]
     * @return:  int
     */
    public static int binarySearch(int[] arr,int left, int right, int findValue){
        int mid = (left + right) /2;
        int midVal = arr[mid];

        //出口
        if(left>right){
            return  -1;
        }

        if(findValue > midVal){
            return binarySearch(arr,mid+1,right,findValue);
        }else if(findValue < midVal){
            return binarySearch(arr,left,mid-1,findValue);
        }else{
            return mid;
        }
    }

    /**
     * @Description:  查找所有
     * @Date:  2019/11/17
     * @Param: [arr, left, right, findValue]
     * @return:  java.util.List<java.lang.Integer>
     */
    public static List<Integer> binarySearch2(int[] arr,int left, int right, int findValue){
        int mid = (left + right) /2;
        int midVal = arr[mid];

        //出口
        if(left>right){
            return  new ArrayList<>();
        }

        if(findValue > midVal){
            return binarySearch2(arr,mid+1,right,findValue);
        }else if(findValue < midVal){
            return binarySearch2(arr,left,mid-1,findValue);
        }else{
            //返回一个数组,将查找到的所有下表都放进去;
            //1. 找到mid索引值的时候,不要立即返回
            //2. 向mid的左边扫描, 将所以满足findValue的元素下表都添加到ArrayList
            //3. 向mid的右边扫描, 将所以满足findValue的元素下表都添加到ArrayList
            //4. 返回ArrayList

            // 创建列表
            List<Integer> resList = new ArrayList<>();
            resList.add(mid);
            // 左边扫描
            int temp = mid -1;
            //循环遍历左边
            while (true){
                //退出条件: 如果 temp移动到最左边, 说明查找玩了
                // 或者,当前数
                if(temp < 0 ){
                    break;
                }
                if(arr[temp]==findValue){
                    resList.add(temp);
                }
                temp--;
            }


            // 右边扫描
            temp = mid +1;
            //循环遍历左边
            while (true){
                //退出条件: 如果 temp移动到最左边, 说明查找玩了
                // 或者,
                if(temp > arr.length -1 ){
                    break;
                }
                if(arr[temp]==findValue){
                    resList.add(temp);
                }
//                resList.add(temp);
                temp++;
            }

            return resList;

        }
    }
}


```



### 插值查找



​	插值算法主要是在二分查找的基础上,优化了查找mid的方法, 二分查找时,  需要不断拆分, 就会存在一个问题, 拆分的次数变多,  

​	插值查找就是将mid的取值, 通过公式改变, 将取值离需要查找的值更近, 以减少拆分的次数



**注意**

* 对于数据量较大，关键字分布比较均匀的查找表来说，采用插值查找, 速度较快. 
* 关键字分布不均匀的情况下，该方法不一定比折半查找要好 



**思路**



1. 插值查找原理介绍: 插值查找算法类似于二分查找，不同的是插值查找每次从自适应 mid 处开始查找。 

2. 将折半查找中的求 mid 索引的公式 , low 表示左边索引 left, high 表示右边索引 right. key 就是前面我们讲的 findVal 

   ![1573962559480](images\1573962559480.png)

3. **int mid = low + (high - low) * (key - arr[low]) / (arr[high] - arr[low])** ;/*插值索引*/ 对应前面的代码公式： **int mid = left + (right – left) * (findVal – arr[left]) / (arr[right] – arr[left])** 

4. 举例说明插值查找算法 1-100 的数组 

![1573962604785](images\1573962604785.png)



**案例**

 请对一个有序数组进行插值查找 {1,8, 10, 89, 1000, 1234} ，输入一个数看看该数组是否存在此数，并且求出下 标，如果没有就提示"没有这个数"。 



**代码**

```java
package com.yanlaoge;

/**
 * @ClassName: InsertValueSearch
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/17 10:34
 **/
public class InsertValueSearch {
    public static void main(String[] args) {
        int[] arr = new int[100];
        for (int i = 0; i <100 ; i++) {
            arr[i] = i+1;
        }
        int res = insertValueSearch(arr, 0, arr.length - 1, 31);
        System.out.println(res);
    }

    public static int insertValueSearch(int[] arr,int left,int right,int findVal){
        System.out.println("调用");
        //递归出口
        if(left>right || findVal > arr[arr.length-1] || findVal < arr[0]){
            return  -1;
        }
        // 获取中间值, 主要改动的地方
        int mid = left + (right-left) * (findVal -arr[left]) / (arr[right]-arr[left]);
        int midVal = arr[mid];
        if(findVal > midVal){
            return  insertValueSearch(arr,mid+1,right,findVal);
        }else if(findVal < midVal){
            return  insertValueSearch(arr,left,mid-1,findVal);
        }else{
            return mid;
        }
    }
}


```







### 斐波那契查找

 斐波那契查找也叫做黄金分割法查找，它也是根据折半查找算法来进行修改和改进的。 

1. 黄金分割点是指把一条线段分割为两部分，使其中一部分与全长之比等于另一部分与这部分之比。取其前三位 数字的近似值是 0.618。由于按此比例设计的造型十分美丽，因此称为黄金分割，也称为中外比。这是一个神 奇的数字，会带来意向不大的效果。 
2. 斐波那契数列 {1, 1, 2, 3, 5, 8, 13, 21, 34, 55 } 发现斐波那契数列的两个相邻数 的比例，无限接近 黄金分割值 0.618 



 斐波那契查找原理与前两种相似，仅仅改变了中间结点（mid）的位置，mid 不再是中间或插值得到，而是位 于黄金分割点附近，即 mid=low+F(k-1)-1（F 代表斐波那契数列） 



**思路**



​	对于斐波那契数列：1、1、2、3、5、8、13、21、34、55、89……（也可以从0开始），前后两个数字的比值随着数列的增加，越来越接近黄金比值0.618。比如这里的89，把它想象成整个有序表的元素个数，而89是由前面的两个斐波那契数34和55相加之后的和，也就是说把元素个数为89的有序表分成由前55个数据元素组成的前半段和由后34个数据元素组成的后半段，那么前半段元素个数和整个有序表长度的比值就接近黄金比值0.618，假如要查找的元素在前半段，那么继续按照斐波那契数列来看，55 = 34 + 21，所以继续把前半段分成前34个数据元素的前半段和后21个元素的后半段，继续查找，如此反复，直到查找成功或失败，这样就把斐波那契数列应用到查找算法中了


![1573973545368](images\1573973545368.png)

​	当有序表的元素个数不是斐波那契数列中的某个数字时，需要把有序表的元素个数长度补齐，让它成为斐波那契数列中的一个数值，当然把原有序表截断肯定是不可能的，不然还怎么查找。然后图中标识每次取斐波那契数列中的某个值时(F[k])，都会进行-1操作，这是因为有序表数组位序从0开始的，纯粹是为了迎合位序从0开始。 



 **对 F(k-1)-1 的理解：**

1. 由斐波那契数列 F[k]=F[k-1]+F[k-2] 的性质，可以得到 （F[k]-1）=（F[k-1]-1）+（F[k-2]-1）+1 。该式说明： 只要顺序表的长度为 F[k]-1，则可以将该表分成长度为 F[k-1]-1 和 F[k-2]-1 的两段，即如上图所示。从而中间  位置为 mid=low+F(k-1)-1 

2. 类似的，每一子段也可以用相同的方式分割 

3. 但顺序表长度 n 不一定刚好等于 F[k]-1，所以需要将原来的顺序表长度 n 增加至 F[k]-1。这里的 k 值只要能使 得 F[k]-1 恰好大于或等于 n 即可，由以下代码得到,顺序表长度增加后，新增的位置（从 n+1 到 F[k]-1 位置）， 都赋为 n 位置的值即可。 

   while(n>fib(k)-1) 

   ​	k++; 



**案列**

 请对一个有序数组进行斐波那契查找 {1,8, 10, 89, 1000, 1234} ，输入一个数看看该数组是否存在此数，并且求 出下标，如果没有就提示"没有这个数"。 



**代码**



```java
package com.yanlaoge;

import java.util.Arrays;

/**
 * @ClassName: FibonacciSearch
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/17 14:17
 **/
public class FibonacciSearch {
    public static int maxSize = 20;

    public static void main(String[] args) {
        int[] arr = {1,8,10,89,1000,1234};
        System.out.println(fibonacciSearch(arr,8));
    }

    //获取一个斐波那契数列
    public static int[] fb(){
        int[] f = new int[maxSize];
        f[0] = 1;
        f[1] = 1;
        for (int i = 2 ; i < maxSize; i++) {
            f[i] = f[i-1] + f[i-2];
        }
        return f;
    }

    public static int fibonacciSearch(int[] arr,int key){
        //1.获取k值;
        int low = 0;
        int height = arr.length -1;
        int k = 0;
        int mid = 0;
        // 斐波那契
        int[] f = fb();

        //获取k值
        while (f[k]-1 < height){
            k++;
        }
        //k值可能大于数组长度,进行补齐
        int[] temp = Arrays.copyOf(arr, f[k]); 
        //将0替换为数组最后一个数
        for (int i = height+1; i<temp.length ; i++){
            temp[i] = arr[height];
        }

        //2.获取mid值, 进行分割
        while (low <= height){
            mid = low + f[k-1] -1;
            if(key < temp[mid]){
                // 在数组的左边查找
                height = mid -1;
                //k--
                // 全部长度  = 前面元素 + 后面元素
                // f[k] = f[k-1] + f[k-2];
                // 所以需要将k的位置往前移动
                // f[k-1] = f[k-2] + f[k-3];
                // 下次循环 mid = low + f[k-1-1] -1
                k --;
            }else if(key > temp[mid]){
                // 右边查找
                low = mid +1;
                // k-=2;
                // 全部长度  = 前面元素 + 后面元素
                // f[k] = f[k-1] + f[k-2];
                // 要走右边就是 f[k-2]
                // 下次循环 mid = low + f[k-1 -2] -1
                k -=2;
            }else{
                //确定返回的下表
                if(mid <= height){
                    return mid;
                }else   {
                    return height;
                }
            }
        }
        return -1;

    }
}


```





​	斐波那契查找的时间复杂度还是O(log2n)，但是与折半查找相比，斐波那契查找的优点是它只涉及加法和减法运算，而不用除法，而除法比加减法要占用更多的时间，因此，斐波那契查找的运行时间理论上比折半查找小，但是还是得视具体情况而定。 



## 哈希表



### 实际需求

1. 看一个实际需求，google 公司的一个上机题: 
2. 有一个公司,当有新的员工来报道时,要求将该员工的信息加入(id,性别,年龄,住址..),当输入该员工的 id 时,要求查 找到该员工的 所有信息.
3. 要求: 不使用数据库,尽量节省内存,速度越快越好=>哈希表(散列) 

### 哈希表的介绍

 **散列表（Hash table，也叫哈希表）**，是根据关键码值(Key value)而直接进行访问的数据结构。也就是说，它通 过把关键码值映射到表中一个位置来访问记录，以加快查找的速度。这个映射函数叫做散列函数，存放记录的数组 叫做散列表。 



![1574049486479](images\1574049486479.png)

![1574049497487](images\1574049497487.png)



****





### 案例

 有一个公司,当有新的员工来报道时,要求将该员工的信息加入(id,性别,年龄,名字,住址..),当输入该员工的 id 时, 要求查找到该员工的 所有信息. 



 **要求**: 

1. 不使用数据库,,速度越快越好=>哈希表(散列) 
2. 添加时，保证按照 id 从低到高插入 [课后思考：如果 id 不是从低到高插入，但要求各条链表仍是从低到 高，怎么解决?] 
3. 使用链表来实现哈希表, 该链表不带表头[即: 链表的第一个结点就存放雇员信息] 
4. 思路分析并画出示意图 

![1574050249248](images\1574050249248.png)



**代码**

```java
package com.yanlaoge;

import javax.sound.midi.Soundbank;
import java.util.Scanner;

/**
 * @ClassName: com.yanlaoge.HashTableDemo
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/17 15:33
 **/
public class HashTableDemo {

    public static void main(String[] args) {
        HashTab hashTab = new HashTab(7);

        String key = "";
        Scanner scanner = new Scanner(System.in);
        while (true){
            System.out.println("add: 添加雇员");
            System.out.println("list: 显示雇员");
            System.out.println("find: 查找雇员");
            System.out.println("exit: 退出菜单");
            key = scanner.next();
            switch (key){
                case "add":
                    System.out.println("输入id");
                    int id = scanner.nextInt();
                    System.out.println("输入名字");
                    String name = scanner.next();
                    Emp emp = new Emp(id,name);
                    hashTab.add(emp);
                    break;
                case "list":
                    hashTab.list();
                    break;
                case "find":
                    System.out.println("输入查找的雇员ID");
                    id = scanner.nextInt();
                    hashTab.findEmpById(id);
                    break;
                case "exit":
                    scanner.close();
                    System.exit(0);
                    break;
            }
        }
    }
}


class HashTab{
    private EmpLinkedList[] empLinkedLists;
    private int size;

    public HashTab(int size) {
        this.size = size;
        empLinkedLists = new EmpLinkedList[size];
        //初始化每个链表
        for (int i =0; i< size; i++){
            empLinkedLists[i] = new EmpLinkedList();
        }
    }

    public int hashFun(int id){
        return id % size;
    }

    public void add(Emp emp){
        //生成放入哪条链表位置
        int empLinkedListNo = hashFun(emp.id);
        //调用链表的添加方法添加
        empLinkedLists[empLinkedListNo].add(emp);
    }

    public void list(){
        for (int i = 0; i <size ; i++) {
            empLinkedLists[i].list(i);
        }
    }

    public void findEmpById(int id){
        int empLinkedListNo = hashFun(id);
        Emp empById = empLinkedLists[empLinkedListNo].findEmpById(id);
        if(empById != null){
            System.out.println("在"+empLinkedListNo+1+"链表找到了该雇员..");
        }else{
            System.out.println("没有找到该雇员...");
        }
    }
}

class EmpLinkedList{
    private Emp head;

    public void add(Emp emp){
        //先判断是否是第一个元素,如果是第一个直接添加,不是的话添加到链表的最后
        if(head == null){
            head = emp;
            return;
        }
        Emp temp = head;
        while (true){
            if(temp.next ==null){
                break;
            }
            temp = temp.next;
        }
        temp.next = emp;
    }

    public void list(int no){
        if(head ==null){
            System.out.println("第"+(no+1)+"链表为空");
            return;
        }
        Emp temp = head;
        System.out.println("第"+(no+1)+"链表信息");
        while (true){
            System.out.print(" => "+temp);
            if(temp.next == null){
                break;
            }
            temp  = temp.next;
        }
    }

    public Emp findEmpById(int id){
        if(head ==null){
            System.out.println("链表为空");
            return null;
        }

        Emp temp = head;
        while (true){
            if(temp.id == id){
                break;
            }
            if(temp.next ==null){
                temp=null;
                break;
            }
            temp = temp.next;
        }
        return temp;
    }

    public void deleteById(int id){
        if(head ==null){
            System.out.println("链表为空");
            return;
        }
        Emp temp = head;
        boolean flag = false;
        while (true){
            if(temp.next == null){
                break;
            }
            if(temp.next.id == id){
                flag = true;
                break;
            }
            temp = temp.next;
        }
        if(flag){
            //找到删除元素的前一个
            temp.next = temp.next.next;
        }else{
            System.out.println("没有找到该元素");
        }
    }
}

class Emp{
    public int id;
    public String name;
    public Emp next;
    public Emp(int id, String name) {
        this.id = id;
        this.name = name;
    }

    @Override
    public String toString() {
        return "com.yanlaoge.Emp{" +
                "id=" + id +
                ", name='" + name + '\'' +
                '}';
    }
}


```



## 树

###  为什么需要树这种数据结构 

1. 数组存储方式的分析 

   优点：通过下标方式访问元素，速度快。对于有序数组，还可使用二分查找提高检索速度。 

   缺点：如果要检索具体某个值，或者插入值(按一定顺序)会整体移动，效率较低 [示意图]

   ![1574058628459](images\1574058628459.png)

2. 链式存储方式的分析 

   优点：在一定程度上对数组存储方式有优化(比如：插入一个数值节点，只需要将插入节点，链接到链表中即可， 删除效率也很好)。

   缺点：在进行检索时，效率仍然较低，比如(检索某个值，需要从头节点开始遍历) 【示意图】 

   ![1574058666084](images\1574058666084.png)

3. 树存储方式的分析 

   能提高数据存储，读取的效率, 比如利用 二叉排序树(Binary Sort Tree)，既可以保证数据的检索速度，同时也 可以保证数据的插入，删除，修改的速度。【示意图,后面详讲】 案例: [7, 3, 10, 1, 5, 9, 12] 

   ![1574058745666](images\1574058745666.png)



### 数示意图

![1574058795109](images\1574058795109.png)



 

 树的常用术语(结合示意图理解): 

1. 节点 
2. 根节点
3. 父节点
4. 子节点 
5. 叶子节点 (没有子节点的节点) 
6. 节点的权(节点值)
7. 路径(从 root 节点找到该节点的路线) 
8. 层 
9. 子树
10. 树的高度(最大层数)
11. 森林 :多颗子树构成森林 



###  二叉树的概念 

1. 树有很多种，每个节点最多只能有两个子节点的一种形式称为二叉树。

2. 二叉树的子节点分为左节点和右节点

   ![1574061444809](images\1574061444809.png)

3. 如果该二叉树的所有**叶子节点**都在**最后一层**，并且结点总数= **2^n -1** , n 为层数，则我们称为**满二叉树。**

   ![1574061496261](images\1574061496261.png)

4. 如果该二叉树的所有**叶子节点**都在**最后一层**或者**倒数第二层**，而且最后一层的叶子节点在左边连续，倒数第二 层的叶子节点在右边连续，我们称为**完全二叉树** 

   ![1574061525274](images\1574061525274.png)





###  二叉树-遍历的说明 

 使用前序，中序和后序对下面的二叉树进行遍历.

1. 前序遍历: 先输出父节点，再遍历左子树和右子树 
2. 中序遍历: 先遍历左子树，再输出父节点，再遍历右子树 
3. 后序遍历: 先遍历左子树，再遍历右子树，最后输出父节点 

 小结: 看输出父节点的顺序，就确定是前序，中序还是后序 





 **二叉树遍历应用实例(前序,中序,后序)** 

![1574064403662](images\1574064403662.png)



**代码**

```java
package com.yanlaoge;

import com.sun.security.auth.NTNumericCredential;

/**
 * @ClassName: BinaryTreeDemo
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/18 13:52
 **/
public class BinaryTreeDemo {
    public static void main(String[] args) {
        BinaryTree binaryTree = new BinaryTree();

        HeroNode root = new HeroNode(1, "宋江");
        HeroNode node2 = new HeroNode(2, "吴勇");
        HeroNode node3 = new HeroNode(3, "卢俊义");
        HeroNode node4 = new HeroNode(4, "林冲");
        HeroNode node5 = new HeroNode(5, "关胜");

        root.setLeft(node2);
        root.setRight(node3);
        node3.setLeft(node5);
        node3.setRight(node4);
        binaryTree.setRoot(root);

        System.out.println("前序遍历");
        binaryTree.preOrder();

        System.out.println("中序遍历");
        binaryTree.infixOrder();

        System.out.println("后序遍历");
        binaryTree.postOrder();

        
    }
}

class BinaryTree{
    private HeroNode root;

    public BinaryTree() {
    }

    public BinaryTree(HeroNode root) {
        this.root = root;
    }

    public HeroNode getRoot() {
        return root;
    }

    public void setRoot(HeroNode root) {
        this.root = root;
    }

    public void preOrder(){
        if(this.root != null){
            this.root.preOrder();
        }else {
            System.out.println("二叉树为空");
        }
    }

    public void infixOrder(){
        if(this.root !=null){
            this.root.infixOrder();
        }else {
            System.out.println("二叉树为空");
        }
    }

    public void postOrder(){
        if(this.root !=null){
            this.root.postOrder();
        }else {
            System.out.println("二叉树为空");
        }
    }


}


class HeroNode{
    private int no;
    private String name;
    private HeroNode left;
    private HeroNode right;

    public HeroNode(int no, String name) {
        this.no = no;
        this.name = name;
    }

    @Override
    public String toString() {
        return "HeroNode{" +
                "no=" + no +
                ", name='" + name + '\'' +
                '}';
    }

    public int getNo() {
        return no;
    }

    public void setNo(int no) {
        this.no = no;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public HeroNode getLeft() {
        return left;
    }

    public void setLeft(HeroNode left) {
        this.left = left;
    }

    public HeroNode getRight() {
        return right;
    }

    public void setRight(HeroNode right) {
        this.right = right;
    }

    //前序遍历
    public void preOrder(){
        //先打印当前节点
        System.out.println(this);

        if(this.left != null){
            this.left.preOrder();
        }

        if(this.right != null){
            this.right.preOrder();
        }
    }

    //中序遍历
    public void infixOrder(){
        if(this.left != null){
            this.left.infixOrder();
        }

        System.out.println(this);

        if(this.right != null){
            this.right.infixOrder();
        }
    }

    //后序遍历
    public void postOrder(){
        if(this.left != null){
            this.left.infixOrder();
        }
        if(this.right != null){
            this.right.infixOrder();
        }
        System.out.println(this);
    }


}


```



###  二叉树-查找指定节点 

 要求

1. 请编写前序查找，中序查找和后序查找的方法。 
2. 并分别使用三种查找方式，查找 heroNO = 5 的节点 
3. 并分析各种查找方式，分别比较了多少次 





![1574064504213](images\1574064504213.png)





**代码**

```java
package com.yanlaoge;

import com.sun.security.auth.NTNumericCredential;

/**
 * @ClassName: BinaryTreeDemo
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/18 13:52
 **/
public class BinaryTreeDemo {
    public static void main(String[] args) {
        BinaryTree binaryTree = new BinaryTree();

        HeroNode root = new HeroNode(1, "宋江");
        HeroNode node2 = new HeroNode(2, "吴勇");
        HeroNode node3 = new HeroNode(3, "卢俊义");
        HeroNode node4 = new HeroNode(4, "林冲");
        HeroNode node5 = new HeroNode(5, "关胜");

        root.setLeft(node2);
        root.setRight(node3);
        node3.setLeft(node5);
        node3.setRight(node4);
        binaryTree.setRoot(root);

        System.out.println("前序遍历");
        binaryTree.preOrder();

        System.out.println("中序遍历");
        binaryTree.infixOrder();

        System.out.println("后序遍历");
        binaryTree.postOrder();
        
        
        int findNo = 5;
        HeroNode resNode = binaryTree.preOrderSearch(findNo);
        if(resNode != null){
            System.out.println("找到的节点信息: "+resNode);
        }else{
            System.out.println("没有找到 no = "+findNo+"的节点");
        }


        resNode = binaryTree.infixOrderSearch(findNo);
        if(resNode != null){
            System.out.println("找到的节点信息: "+resNode);
        }else{
            System.out.println("没有找到 no = "+findNo+"的节点");
        }


        resNode = binaryTree.postOrderSearch(findNo);
        if(resNode != null){
            System.out.println("找到的节点信息: "+resNode);
        }else{
            System.out.println("没有找到 no = "+findNo+"的节点");
        }
    }
}

class BinaryTree{
    private HeroNode root;

    public BinaryTree() {
    }

    public BinaryTree(HeroNode root) {
        this.root = root;
    }

    public HeroNode getRoot() {
        return root;
    }

    public void setRoot(HeroNode root) {
        this.root = root;
    }

    public void preOrder(){
        if(this.root != null){
            this.root.preOrder();
        }else {
            System.out.println("二叉树为空");
        }
    }

    public void infixOrder(){
        if(this.root !=null){
            this.root.infixOrder();
        }else {
            System.out.println("二叉树为空");
        }
    }

    public void postOrder(){
        if(this.root !=null){
            this.root.postOrder();
        }else {
            System.out.println("二叉树为空");
        }
    }

    public HeroNode preOrderSearch(int no){
        if(this.root != null){
            return this.root.preOrderSearch(no);
        }else{
            return null;
        }
    }

    public HeroNode infixOrderSearch(int no){
        if(this.root != null){
            return this.root.infixOrderSearch(no);
        }else{
            return null;
        }
    }

    public HeroNode postOrderSearch(int no){
        if(this.root != null){
            return this.root.postOrderSearch(no);
        }else{
            return null;
        }
    }
}


class HeroNode{
    private int no;
    private String name;
    private HeroNode left;
    private HeroNode right;

    public HeroNode(int no, String name) {
        this.no = no;
        this.name = name;
    }

    @Override
    public String toString() {
        return "HeroNode{" +
                "no=" + no +
                ", name='" + name + '\'' +
                '}';
    }

    public int getNo() {
        return no;
    }

    public void setNo(int no) {
        this.no = no;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public HeroNode getLeft() {
        return left;
    }

    public void setLeft(HeroNode left) {
        this.left = left;
    }

    public HeroNode getRight() {
        return right;
    }

    public void setRight(HeroNode right) {
        this.right = right;
    }

    //前序遍历
    public void preOrder(){
        //先打印当前节点
        System.out.println(this);

        if(this.left != null){
            this.left.preOrder();
        }

        if(this.right != null){
            this.right.preOrder();
        }
    }

    //中序遍历
    public void infixOrder(){
        if(this.left != null){
            this.left.infixOrder();
        }

        System.out.println(this);

        if(this.right != null){
            this.right.infixOrder();
        }
    }

    //后序遍历
    public void postOrder(){
        if(this.left != null){
            this.left.infixOrder();
        }
        if(this.right != null){
            this.right.infixOrder();
        }
        System.out.println(this);
    }

    //前序查找
    public HeroNode preOrderSearch(int no){
        System.out.println("后序查找..");
        //先判断root节点是不是
        if(this.no == no){
            return this;
        }
        //顶一个接受变量
        HeroNode resNode = null;
        if(this.left != null){
            resNode = this.left.preOrderSearch(no);
        }
        if(resNode != null){
            return resNode;
        }
        if(this.right != null){
            resNode = this.right.preOrderSearch(no);
        }
        return resNode;

    }

    //中序查找
    public HeroNode infixOrderSearch(int no){
        //接受变量
        HeroNode resNode = null;
        if(this.left != null){
            resNode = this.left.infixOrderSearch(no);
        }
        if(resNode != null){
            return resNode;
        }
        System.out.println("后序查找..");
        if(this.no == no){
            return this;
        }
        if(this.right != null){
            resNode = this.right.infixOrderSearch(no);
        }
        return resNode;

    }

    //后序查找
    public HeroNode postOrderSearch(int no){
        //接受变量
        HeroNode resNode = null;
        if(this.left != null){
            resNode = this.left.postOrderSearch(no);
        }
        if(resNode != null){
            return resNode;
        }

        if(this.right != null){
            resNode = this.right.postOrderSearch(no);
        }
        if(resNode!=null){
            return resNode;
        }
        System.out.println("后序查找..");
        if(this.no == no){
            return this;
        }
        return resNode;
    }
}


```



###  二叉树-删除节点 



1. 如果删除的节点是叶子节点，则删除该节点 
2. 如果删除的节点是非叶子节点，则删除该子树. 
3. 测试，删除掉 5 号叶子节点 和 3 号子树. 

![1574067520682](images\1574067520682.png)



**代码**

```java
class BinaryTree{
    public void delNode(int no){
        if(root != null){
            if(root.getNo() == no){
                root = null;
            }else{
                root.delNode(no);
            }
        }else {
            System.out.println("空数, 不能删除!");
        }
    }
}


class HeroNode{

    //删除节点
    public void delNode(int no){
        //判断左边节点是否为删除节点,
        if(this.left != null && this.left.no == no){
            this.left = null;
            return;
        }
        //判断右边
        if(this.right != null && this.right.no == no){
            this.right = null;
            return;
        }
        //进行左递归
        if(this.left !=null){
            this.left.delNode(no);
        }
        //右递归
        if(this.right != null){
            this.right.delNode(no);
        }
    }
}


```



**顺序删除**

只测试了右边



```java
public void del(int no){
        //判断左边节点是否为删除节点,
        if(this.left != null && this.left.no == no){
            //找到左边的为删除节点,
            //进行判断,右边有无节点,如果没有,就直接替代
            if(this.left.left !=null && this.left.right ==null){
                this.left = this.left.left;
            }else if(this.left.left !=null && this.left.right !=null){
                this.left = this.left.right;
            }else if(this.left.left == null && this.left.right ==null){
                this.left =null;
            }
            return;
        }
        //判断右边
        HeroNode temp = null;
        if(this.right != null && this.right.no == no){
            if(this.right.right !=null && this.right.left ==null){
                this.right = this.right.right;
            }else if(this.right.right != null && this.right.left !=null) {
//                this.right = this.right.left;
                temp = this.right.left;
                temp.right = this.right.right;
                this.right = temp;

            }
            else if (this.right.left ==null && this.right.right ==null){
                this.right =null;
            }
            return;
        }
        //进行左递归
        if(this.left !=null){
            this.left.delNode(no);
        }
        //右递归
        if(this.right != null){
            this.right.delNode(no);
        }
    }

```



### 二叉树-顺序存储



 从数据存储来看，数组存储方式和树的存储方式可以相互转换，即数组可以转换成树，树也可以转换成数组， 



![1574087012792](C:\Users\niunan\AppData\Roaming\Typora\typora-user-images\1574087012792.png)



**要求**

1. 右图的二叉树的结点，要求以数组的方式来存放 arr : [1, 2, 3, 4, 5, 6, 6] 2) 
2. 要求在遍历数组 arr 时，仍然可以以前序遍历，中序遍历和后序遍历的方式完成结点的遍 



 **顺序存储二叉树的特点**: 

1. 顺序二叉树通常只考虑完全二叉树 
2. 第 n 个元素的左子节点为 2 * n + 1
3. 第 n 个元素的右子节点为 2 * n + 2 
4. 第 n 个元素的父节点为 (n-1) / 2
5. n : 表示二叉树中的第几个元素(按 0 开始编号如图所示) 





**案例**

 需求: 给你一个数组 {1,2,3,4,5,6,7}，要求以二叉树前序遍历的方式进行遍历。 前序遍历的结果应当为 1,2,4,5,3,6,7 





**代码**

```java
package com.yanlaoge;

import java.security.AlgorithmConstraints;

/**
 * @ClassName: ArrBinaryTreeDemo
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/18 18:46
 **/
public class ArrBinaryTreeDemo {
    public static void main(String[] args) {
        int[] arr = {1,2,3,4,5,6,7};
        ArrBinaryTree arrBinaryTree = new ArrBinaryTree(arr);
        arrBinaryTree.preOrder(0);
    }
}

class ArrBinaryTree{
    private  int[] arr;

    public ArrBinaryTree(int[] arr) {
        this.arr = arr;
    }

    public void preOrder(int index){
        //判断下表是否越界
        if(arr == null || index > arr.length || index < 0 ){
            System.out.println("下表不合法");
        }
        // 首先打印自己
        System.out.println(arr[index]);

        // 向左打印
        if(index * 2 + 1 < arr.length){
            preOrder(index * 2 +1);
        }

        //向右打印
        if(index *2 + 1 <arr.length){
            preOrder(index *2 + 2);
        }
    }

    public void infixOrder(int index){
        //判断下表是否越界
        if(arr == null || index > arr.length || index < 0 ){
            System.out.println("下表不合法");
        }
        // 向左打印
        if(index * 2 + 1 < arr.length){
            infixOrder(index * 2 +1);
        }
        // 首先打印自己
        System.out.println(arr[index]);


        //向右打印
        if(index *2 + 1 <arr.length){
            infixOrder(index *2 + 2);
        }
    }

    public void postOrder(int index){
        //判断下表是否越界
        if(arr == null || index > arr.length || index < 0 ){
            System.out.println("下表不合法");
        }
        // 向左打印
        if(index * 2 + 1 < arr.length){
            postOrder(index * 2 +1);
        }

        //向右打印
        if(index *2 + 1 <arr.length){
            postOrder(index *2 + 2);
        }
        // 首先打印自己
        System.out.println(arr[index]);
    }
}


```



### 二叉树-线索化(中序)



 将数列 {1, 3, 6, 8, 10, 14 } 构建成一颗二叉树. n+1=7 

![1574087598591](images\1574087598591.png)

**问题分析**:

1. 当我们对上面的二叉树进行中序遍历时，数列为 {8, 3, 10, 1, 6, 14 } 
2. 但是 6, 8, 10, 14 这几个节点的 左右指针，并没有完全的利用上.
3. 如果我们希望充分的利用 各个节点的左右指针， 让各个节点可以指向自己的前后节点,怎么办? 
4. 解决方案-线索二叉树 



**基本介绍**

1. n 个结点的二叉链表中含有 n+1 【公式 2n-(n-1)=n+1】 个空指针域。利用二叉链表中的空指针域，存放指向 该结点在某种遍历次序下的前驱和后继结点的指针（这种附加的指针称为"线索"） 
2. 这种加上了线索的二叉链表称为线索链表，相应的二叉树称为线索二叉树(Threaded BinaryTree)。根据线索性质 的不同，线索二叉树可分为前序线索二叉树、中序线索二叉树和后序线索二叉树三种 
3. 一个结点的前一个结点，称为前驱结点 
4. 一个结点的后一个结点，称为后继结点 



**案列**

 将下面的二叉树，进行中序线索二叉树。中序遍历的数列为 {8, 3, 10, 1, 14, 6} 

![1574087695747](images\1574087695747.png)



![1574087707204](images\1574087707204.png)



 说明: 当线索化二叉树后，Node 节点的 属性 left 和 right ，有如下情况: 

1. left 指向的是左子树，也可能是指向的前驱节点. 比如 ① 节点 left 指向的左子树, 而 ⑩ 节点的 left 指向的 就是前驱节点. 
2. right 指向的是右子树，也可能是指向后继节点，比如 ① 节点 right 指向的是右子树，而⑩ 节点的 right 指向 的是后继节点. 



**思路**

主要以中序线索来分析

1. 定义一个pre节点,保存上一个节点
2. 左右分别设置一个类型变量, 0标识普通节点, 1表示为特殊节点(前驱,后继)
3. 判断当前节点left如果为空,设置前驱节点为pre ,修改节点类型为1
4. 判断pre的后继节点如果为空, 就设置后继节点为当前node
5. 将当前node 赋值给pre







**代码**

```java
package com.yanlaoge;

import javax.sound.midi.Soundbank;

/**
 * @ClassName: ThreadedBinaryTreeDemo
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/18 19:28
 **/
public class ThreadedBinaryTreeDemo {
    public static void main(String[] args) {
        int[] arr= {};
        HeroNode root = new HeroNode(1, "tom");
        HeroNode node2 = new HeroNode(3, "jack");
        HeroNode node3 = new HeroNode(6, "smith");
        HeroNode node4 = new HeroNode(8, "mary");
        HeroNode node5 = new HeroNode(10, "king");
        HeroNode node6 = new HeroNode(14, "dim");

        root.setLeft(node2);
        root.setRight(node3);
        node2.setLeft(node4);
        node2.setRight(node5);
        node3.setLeft(node6);

        ThreadedBinaryTree threadedBinaryTree = new ThreadedBinaryTree();
        threadedBinaryTree.setRoot(root);
        threadedBinaryTree.threadedNodes();

        //查看10号节点如果是3号节点那就是对的
        HeroNode left = node5.getLeft();
        System.out.println(left);
        //查看10号节点如果是1号节点那就是对的
        HeroNode right = node5.getRight();
        System.out.println(right);

    }
}

class ThreadedBinaryTree{
    private HeroNode root;

    private HeroNode pre;

    public ThreadedBinaryTree() {

    }

    public void threadedNodes() {
        this.threadedNodes(root);
    }

    public ThreadedBinaryTree(HeroNode root) {
        this.root = root;
    }

    public HeroNode getRoot() {
        return root;
    }

    public void setRoot(HeroNode root) {
        this.root = root;
    }

    public void preOrder(){
        if(this.root != null){
            this.root.preOrder();
        }else {
            System.out.println("二叉树为空");
        }
    }

    public void infixOrder(){
        if(this.root !=null){
            this.root.infixOrder();
        }else {
            System.out.println("二叉树为空");
        }
    }

    public void postOrder(){
        if(this.root !=null){
            this.root.postOrder();
        }else {
            System.out.println("二叉树为空");
        }
    }

    public HeroNode preOrderSearch(int no){
        if(this.root != null){
            return this.root.preOrderSearch(no);
        }else{
            return null;
        }
    }

    public HeroNode infixOrderSearch(int no){
        if(this.root != null){
            return this.root.infixOrderSearch(no);
        }else{
            return null;
        }
    }

    public HeroNode postOrderSearch(int no){
        if(this.root != null){
            return this.root.postOrderSearch(no);
        }else{
            return null;
        }
    }

    public void delNode(int no){
        if(root != null){
            if(root.getNo() == no){
                root = null;
            }else{
                root.del(no);
            }
        }else {
            System.out.println("空数, 不能删除!");
        }
    }

    //中序线索化节点
    public void threadedNodes(HeroNode node){
        if(node ==null){
            return;
        }
        //中序处理线索化节点

        //处理左边
        threadedNodes(node.getLeft());

        //处理自己(主要)
        //判断left是否为空,如果为空,设置前驱节点
        if(node.getLeft() == null){
            node.setLeft(pre);
            node.setLeftType(1);
        }

        //因为一次只能处理一个节点, 所以在处理后继节点的时候, 其实是第下一次递归了,
        // 下次节点就是本次节点的后继节点
        if(pre != null && pre.getRight() ==null){
            pre.setRight(node);
            pre.setRightType(1);
        }
        //移动pre节点
        pre = node;

        //处理右边
        threadedNodes(node.getRight());
    }

}


class HeroNode{
    private int no;
    private String name;
    private HeroNode left;
    private HeroNode right;

    private int leftType; // 0表示指向左子树,如果1则表示指向前驱节点
    private int rightType; // 0表示指向右子树,如果1则表示指向后继节点


    public HeroNode(int no, String name) {
        this.no = no;
        this.name = name;
    }

    @Override
    public String toString() {
        return "HeroNode{" +
                "no=" + no +
                ", name='" + name + '\'' +
                '}';
    }

    public int getLeftType() {
        return leftType;
    }

    public void setLeftType(int leftType) {
        this.leftType = leftType;
    }

    public int getRightType() {
        return rightType;
    }

    public void setRightType(int rightType) {
        this.rightType = rightType;
    }

    public int getNo() {
        return no;
    }

    public void setNo(int no) {
        this.no = no;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public HeroNode getLeft() {
        return left;
    }

    public void setLeft(HeroNode left) {
        this.left = left;
    }

    public HeroNode getRight() {
        return right;
    }

    public void setRight(HeroNode right) {
        this.right = right;
    }

    //前序遍历
    public void preOrder(){
        //先打印当前节点
        System.out.println(this);

        if(this.left != null){
            this.left.preOrder();
        }

        if(this.right != null){
            this.right.preOrder();
        }
    }

    //中序遍历
    public void infixOrder(){
        if(this.left != null){
            this.left.infixOrder();
        }

        System.out.println(this);

        if(this.right != null){
            this.right.infixOrder();
        }
    }

    //后序遍历
    public void postOrder(){
        if(this.left != null){
            this.left.infixOrder();
        }
        if(this.right != null){
            this.right.infixOrder();
        }
        System.out.println(this);
    }

    //前序查找
    public HeroNode preOrderSearch(int no){
        System.out.println("后序查找..");
        //先判断root节点是不是
        if(this.no == no){
            return this;
        }
        //顶一个接受变量
        HeroNode resNode = null;
        if(this.left != null){
            resNode = this.left.preOrderSearch(no);
        }
        if(resNode != null){
            return resNode;
        }
        if(this.right != null){
            resNode = this.right.preOrderSearch(no);
        }
        return resNode;

    }

    //中序查找
    public HeroNode infixOrderSearch(int no){
        //接受变量
        HeroNode resNode = null;
        if(this.left != null){
            resNode = this.left.infixOrderSearch(no);
        }
        if(resNode != null){
            return resNode;
        }
        System.out.println("后序查找..");
        if(this.no == no){
            return this;
        }
        if(this.right != null){
            resNode = this.right.infixOrderSearch(no);
        }
        return resNode;

    }

    //后序查找
    public HeroNode postOrderSearch(int no){
        //接受变量
        HeroNode resNode = null;
        if(this.left != null){
            resNode = this.left.postOrderSearch(no);
        }
        if(resNode != null){
            return resNode;
        }

        if(this.right != null){
            resNode = this.right.postOrderSearch(no);
        }
        if(resNode!=null){
            return resNode;
        }
        System.out.println("后序查找..");
        if(this.no == no){
            return this;
        }
        return resNode;
    }

    //删除节点
    public void delNode(int no){
        //判断左边节点是否为删除节点,
        if(this.left != null && this.left.no == no){
            this.left = null;
            return;
        }
        //判断右边
        if(this.right != null && this.right.no == no){
            this.right = null;
            return;
        }
        //进行左递归
        if(this.left !=null){
            this.left.delNode(no);
        }
        //右递归
        if(this.right != null){
            this.right.delNode(no);
        }
    }

    //删除节点
    public void del(int no){
        //判断左边节点是否为删除节点,
        if(this.left != null && this.left.no == no){
            //找到左边的为删除节点,
            //进行判断,右边有无节点,如果没有,就直接替代
            if(this.left.left !=null && this.left.right ==null){
                this.left = this.left.left;
            }else if(this.left.left !=null && this.left.right !=null){
                this.left = this.left.right;
            }else if(this.left.left == null && this.left.right ==null){
                this.left =null;
            }
            return;
        }
        //判断右边
        HeroNode temp = null;
        if(this.right != null && this.right.no == no){
            if(this.right.right !=null && this.right.left ==null){
                this.right = this.right.right;
            }else if(this.right.right != null && this.right.left !=null) {
//                this.right = this.right.left;
                temp = this.right.left;
                temp.right = this.right.right;
                this.right = temp;

            }
            else if (this.right.left ==null && this.right.right ==null){
                this.right =null;
            }
            return;
        }
        //进行左递归
        if(this.left !=null){
            this.left.delNode(no);
        }
        //右递归
        if(this.right != null){
            this.right.delNode(no);
        }
    }
}



```





#### 前序线索化



**思路**

 中序线索化二叉树的网上相关介绍最多。中序遍历的顺序是：左根右，因此第一个节点一定是最左子节点，先找到最左子节点，依次沿着right指针指向进行处理（无论是指向子节点还是指向后继节点），直到节点的right指针为空，说明是最后一个，遍历完成。 



**代码**



```java
 //前序线索化节点
    public void preThreadedNodes(HeroNode node){
        if(node ==null){
            return;
        }
        //处理自己(主要)
        //判断left是否为空,如果为空,设置前驱节点
        if(node.getLeft() == null){
            node.setLeft(pre);
            node.setLeftType(1);
        }
        //因为一次只能处理一个节点, 所以在处理后继节点的时候, 其实是第下一次递归了,
        // 下次节点就是本次节点的后继节点
        if(pre != null && pre.getRight() ==null){
            pre.setRight(node);
            pre.setRightType(1);
        }
        //移动pre节点
        pre = node;


        //中序处理线索化节点
        //处理左边
        if(node.getLeft() != null && node.getLeftType() !=1){
            preThreadedNodes(node.getLeft());
        }
        //处理右边
        if(node.getRight()!=null && node.getRightType() !=1){
            preThreadedNodes(node.getRight());
        }
    }

```



#### 后序线索化



**思路**







**代码**



```java
//后序线索化节点
    public void postThreadedNodes(HeroNode node){
        if(node ==null){
            return;
        }

        //中序处理线索化节点
        //处理左边
        if(node.getLeft() != null && node.getLeftType() !=1){
            postThreadedNodes(node.getLeft());
        }
        //处理右边
        if(node.getRight()!=null && node.getRightType() !=1){
            postThreadedNodes(node.getRight());
        }
        //处理自己(主要)
        //判断left是否为空,如果为空,设置前驱节点
        if(node.getLeft() == null){
            node.setLeft(pre);
            node.setLeftType(1);
        }
        //因为一次只能处理一个节点, 所以在处理后继节点的时候, 其实是第下一次递归了,
        // 下次节点就是本次节点的后继节点
        if(pre != null && pre.getRight() ==null){
            pre.setRight(node);
            pre.setRightType(1);
        }
        //移动pre节点
        pre = node;
    }

```



### 二叉树-线索化遍历



因为线索化后，各个结点指向有变化，因此原来的遍历方式不能使用，这时需要使用新的方式遍历 线索化二叉树，各个节点可以通过线型方式遍历，因此无需使用递归方式，这样也提高了遍历的效率。 遍历的次 序应当和中序遍历保持一致。 



#### 中序遍历



**思路**

 中序遍历的顺序是：左根右，因此第一个节点一定是最左子节点，先找到最左子节点，依次沿着right指针指向进行处理（无论是指向子节点还是指向后继节点），直到节点的right指针为空，说明是最后一个，遍历完成。 



**代码**

```java
//中序线索化遍历
    public void threadedList(){
        //定义一个node变量
        HeroNode node = root;

        //如果Node不为空就一直循环
        while (node != null){
            //中序遍历,应该先输出最左边的,最左边的节点, 也就是他的leftType == 1
            while (node.getLeftType() == 0){
                node = node.getLeft();
            }
            //找到之后, 输出
            System.out.println(node);
            //输出完之后,找他的后继节点, 然后输出
            while (node.getRightType() ==1){
                node = node.getRight();
                System.out.println(node);
            }
            //如果没有后继节点了, 就移动指针
            node = node.getRight();
        }
    }

```



#### 前序遍历



**思路**

由于前序遍历的顺序是：根左右，所以从根节点开始，沿着左子树进行处理，当子节点的left指针类型是线索时，说明到了最左子节点，然后处理子节点的right指针指向的节点，可能是右子树，也可能是后继节点，无论是哪种类型继续按照上面的方式（先沿着左子树处理，找到子树的最左子节点，然后处理right指针指向），以此类推，直到节点的right指针为空，说明是最后一个，遍历完成。



**代码**

```java
 //前序线索化遍历
    public void preThreadedList(){
        //定义一个node变量
        HeroNode node = root;
        //如果Node不为空就一直循环
        while (node != null){
            //找到之后, 输出
            System.out.println(node);
            //中序遍历,应该先输出最左边的,最左边的节点, 也就是他的leftType == 1
            while ( node.getLeftType() == 0){
                node = node.getLeft();
                System.out.println(node);
            }
            //输出完之后,找他的后继节点, 然后输出
            while (node.getRightType() ==1){
                node = node.getRight();
                System.out.println(node);
            }
            //如果没有后继节点了, 就移动指针
            node = node.getRight();
        }
    }

```



#### 后序遍历(复杂)



**思路**

通用的二叉树数节点存储结构不能够满足后序线索化，因此我们扩展了节点的数据结构，增加了父节点的指针。后序的遍历顺序是：左右根，先找到最左子节点，沿着right后继指针处理，当right不是后继指针时，并且上一个处理节点是当前节点的右节点，则处理当前节点的右子树，遍历终止条件是：当前节点是root节点，并且上一个处理的节点是root的right节点。



**代码**

```java
 //后序线索化遍历
    public void postThreadedList(){
        //定义一个node变量
        HeroNode node = root;
        //如果Node不为空就一直循环
        HeroNode preNode = null;
        while (node != null){
            while ( node.getLeftType() == 0){
                node = node.getLeft();
            }

            while (node.getRightType() ==1){
                System.out.println(node);
                preNode = node;
                node = node.getRight();
            }

            System.out.println(node);

            //如果当前节不是后继节点
            if(node.getRightType() !=1){
                //当前节点是主节点, 结束
                if(node ==root){
                    return;
                }
                //上一个节点和当前节点的右节点是同一个节点
                if(preNode == node.getRight()){
                    //那就说明, 当前左子树遍历完成,
                    //回到当前节点的父节点, 遍历他的右子树
                    node = node.getParent().getRight();
                }

            }else{
                node = node.getRight();
            }
        }
    }

```



### 堆排序



#### 介绍

1. 堆排序是利用堆这种数据结构而设计的一种排序算法，堆排序是一种选择排序，它的最坏，最好，平均时间复 杂度均为 O(nlogn)，它也是不稳定排序。 
2. 堆是具有以下性质的完全二叉树：每个结点的值都大于或等于其左右孩子结点的值，称为大顶堆, 注意 : 没有 要求结点的左孩子的值和右孩子的值的大小关系。
3. 每个结点的值都小于或等于其左右孩子结点的值，称为小顶堆 
4. 一般升序采用大顶堆，降序采用小顶堆 



**大顶堆**

![1574156097837](images\1574156097837.png)



**小顶堆**

![1574156140752](images\1574156140752.png)



####  堆排序基本思想 



1. 将待排序序列构造成一个大顶堆 
2. 此时，整个序列的最大值就是堆顶的根节点。
3. 将其与末尾元素进行交换，此时末尾就为最大值。
4. 然后将剩余 n-1 个元素重新构造成一个堆，这样会得到 n 个元素的次小值。如此反复执行，便能得到一个有序 序列了。 



可以看到在构建大顶堆的过程中，元素的个数逐渐减少，最后就得到一个有序序列了



#### 图解

 要求：给你一个数组 {4,6,8,5,9} , 要求使用堆排序法，将数组升序排序。

 

#####  步骤一  构造初始堆

​	将给定无序序列构造成一个大顶堆（一般升序采用大顶堆，降序采用小顶堆)。 

 原始的数组 [4, 6, 8, 5, 9] 

1. 假设给定无序序列结构如下 

   ![1574156326400](images\1574156326400.png)

2. 此时我们从最后一个非叶子结点开始（叶结点自然不用调整，第一个非叶子结点 arr.length/2-1=5/2-1=1，也就是下面的 6 结点），从左至右，从下至上进行调整。 

   ![1574156352130](images\1574156352130.png)

3. 找到第二个非叶节点 4，由于[4,9,8]中 9 元素最大，4 和 9 交换。 

   ![1574156448785](images\1574156448785.png)

4. 这时，交换导致了子根[4,5,6]结构混乱，继续调整，[4,5,6]中 6 最大，交换 4 和 6。 

   ![1574156469265](images\1574156469265.png)



 此时，我们就将一个无序序列构造成了一个大顶堆 



#####  步骤二 排序

 	将堆顶元素与末尾元素进行交换，使末尾元素最大。然后继续调整堆，再将堆顶元素与末尾元素交换，得到第二大元素。如此反复进行交换、重建、交换。 



1. 将堆顶元素 9 和末尾元素 4 进行交换 

   ![1574156567669](images\1574156567669.png)

2. .重新调整结构，使其继续满足堆定义 

   ![1574156594001](images\1574156594001.png)

3. .再将堆顶元素 8 与末尾元素 5 进行交换，得到第二大元素 8. 

   ![1574156614425](images\1574156614425.png)

4. 后续过程，继续进行调整，交换，如此反复进行，最终使得整个序列有序 

   ![1574156636425](images\1574156636425.png)

#####  再简单总结下堆排序的基本思路：

1. 将无序序列构建成一个堆，根据升序降序需求选择大顶堆或小顶堆; 
2. 将堆顶元素与末尾元素交换，将最大元素"沉"到数组末端
3. .重新调整结构，使其满足堆定义，然后继续交换堆顶元素与当前末尾元素，反复执行调整+交换步骤， 直到整个序列有序。 
4. 

**代码**

```java
package com.yanlaoge;

import javax.sound.midi.Soundbank;
import java.lang.reflect.Array;
import java.util.Arrays;

/**
 * @ClassName: HeapSort
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/19 14:21
 **/
public class HeapSort {
    public static void main(String[] args) {
        int[] arr= {4,6,8,5,9};
        heapSort(arr);
    }

    public static void heapSort(int[] arr){

        int temp = 0;
        for (int i = arr.length /2 -1; i >=0;i--){
            adjustHeap(arr,i,arr.length);
        }
        System.out.println(Arrays.toString(arr));

        //将对顶的数,和最后一个数进行交换
        //在重新调整结构
        for (int j =arr.length -1;j>0;j--){
            temp = arr[j];
            arr[j] = arr[0];
            arr[0] = temp;
            //交换完之后,需要对堆进行调整, 使其满足大顶堆
            //i: 为0, 从上往下进行调整;
            //j: 因为每次都要去掉交换位置的那个所以,而每次都在减少
            adjustHeap(arr,0,j);
        }
        System.out.println(Arrays.toString(arr));
    }

    //将数组调整为大顶堆
    // i : 非叶子节点的索引
    public static void adjustHeap(int[] arr ,int i, int lenght){
        //定义一个变量,存储当前非叶子节点;
        int temp = arr[i];
        //开始调整, 找i对应的左子节点
        for (int k = i * 2 +1; k< lenght ; k = k *2 + 1){
            //右边大于左边
            if(k+1< lenght && arr[k] < arr[k+1]){
                //移动下标,指向右边
                k++;
            }
            //如果父节点下雨右子节点
            if(temp < arr[k]){
                //进行替换
                arr[i] =arr[k];
                //如果子节点更换了，那么，以子节点为根的子树会不会受到影响呢？
                // 所以，循环对子节点所在的树继续进行判断
                i = k; //!!!  让i 指向k, 继续循环比较
            }else{
                break;
            }
        }
        //for循环结束,i就是当前树最大得值,
        //将temp放到调整后的位置
        arr[i] = temp;
    }
}


```





### 赫夫曼树

1. 给定 n 个权值作为 n 个叶子结点，构造一棵二叉树，**若该树的带权路径长度(wpl)达到最小**，称这样的二叉树为 最优二叉树，也称为**哈夫曼树(Huffman Tree)**, 还有的书翻译为霍夫曼树
2. 赫夫曼树是带权路径长度最短的树，权值较大的结点离根较近 



#### 赫夫曼树的几个概念



*  **路径和路径长度**：在一棵树中，从一个结点往下可以达到的孩子或孙子结点之间的通路，称为路径。**通路 中分支的数目称为路径长度**。若规定根结点的层数为 1，则从根结点到第 L 层结点的路径长度为 L-1 
*  **结点的权及带权路径长度**：若将树中结点赋给一个有着某种含义的数值，则这个数值称为该结点的权。**结 点的带权路径长度为**：从根结点到该结点之间的路径长度与该结点的权的乘积 
*  **树的带权路径长度**：树的带权路径长度规定为**所有叶子结点的带权路径长度之和**，记为 WPL(weighted path length) ,权值越大的结点离根结点越近的二叉树才是最优二叉树。 
*  **WPL** 最小的就是赫夫曼树 



![1574165670287](images\1574165670287.png)

 

####  赫夫曼树创建思路图解 

 给你一个数列 {13, 7, 8, 3, 29, 6, 1}，要求转成一颗赫夫曼树. 



构成赫夫曼树的步骤：

1. ​	从小到大进行排序, 将每一个数据，每个数据都是一个节点 ， 每个节点可以看成是一颗最简单的二叉树
2. 取出根节点权值最小的两颗二叉树 
3. 组成一颗新的二叉树, 该新的二叉树的根节点的权值是前面两颗二叉树根节点权值的和 
4. 再将这颗新的二叉树，以根节点的权值大小 再次排序， 不断重复 1-2-3-4 的步骤，直到数列中，所有的数 据都被处理，就得到一颗赫夫曼树  



![1574165751947](images\1574165751947.png)



**代码**

```java
package com.yanlaoge;

import javax.management.ValueExp;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

/**
 * @ClassName: huffmanTree
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/19 18:23
 **/
public class huffmanTree {

    public static void main(String[] args) {
        int arr[] = {13,7,8,3,29,6,1};
        Node root = createHuffman(arr);
        preOrder(root);
    }

    public static  void preOrder(Node root){
        if(root != null){
            root.preOrder();
        }else{
            System.out.println("空");
        }
    }

    public static Node createHuffman(int[] arr){
        //将数组放入列表中,进行排序
        List<Node > nodes = new ArrayList<>();
        for (int value : arr) {
            nodes.add(new Node(value));
        }


        //开始
        while (nodes.size() > 1){
            Collections.sort(nodes);
            System.out.println(nodes);
            //取出前两个
            Node left = nodes.get(0);
            Node right = nodes.get(1);
            //然后创建一个父节点
            Node parent = new Node(left.value + right.value);
            //挂载带父节点
            parent.left = left;
            parent.right = right;
            //删除两个节点
            nodes.remove(left);
            nodes.remove(right);
            //添加新节点
            nodes.add(parent);

        }

        return nodes.get(0);
    }

}

class Node implements Comparable<Node>{
    int value;
    Node left;
    Node right;

    public Node(int value) {
        this.value = value;
    }

    @Override
    public String toString() {
        return "Node{" +
                "value=" + value +
                '}';
    }

    @Override
    public int compareTo(Node o) {
        return this.value - o.value;
    }

    public void preOrder(){
        System.out.println(this);

        if(this.left != null){
            this.left.preOrder();
        }

        if(this.right != null){
            this.right.preOrder();
        }
    }
}

```



### 赫夫曼编码

1. 赫夫曼编码也翻译为 哈夫曼编码(Huffman Coding)，又称霍夫曼编码，是一种编码方式, 属于一种程序算法 
2. 赫夫曼编码是赫哈夫曼树在电讯通信中的经典的应用之一。 
3. 赫夫曼编码广泛地用于数据文件压缩。其压缩率通常在 20%～90%之间 
4. 赫夫曼码是可变字长编码(VLC)的一种。Huffman 于 1952 年提出一种编码方法，称之为最佳编 



#### 原理

##### 定长编码

![1574172917241](images\1574172917241.png)



##### 变长编码 

![1574172944282](images\1574172944282.png)



##### 赫夫曼编码 



 传输的 字符串 

1. ​	i like like like java do you like a java
2. d:1 y:1 u:1 j:2 v:2 o:2 l:4 k:4 e:4 i:5 a:5 :9 // 各个字符对应的个数 
3. 按照上面字符出现的次数构建一颗赫夫曼树, 次数作为权值
4. 根据赫夫曼树，给各个字符,规定编码 (前缀编码)， 向左的路径为 0 向右的路径为 1 





 **构成赫夫曼树的步骤**： 

1. 从小到大进行排序, 将每一个数据，每个数据都是一个节点 ， 每个节点可以看成是一颗最简单的二叉树

2. 取出根节点权值最小的两颗二叉树

3. 组成一颗新的二叉树, 该新的二叉树的根节点的权值是前面两颗二叉树根节点权值的和 

4. 再将这颗新的二叉树，以根节点的权值大小 再次排序， 不断重复 1-2-3-4 的步骤，直到数列中，所有的数据都被处理， 就得到一颗赫夫曼树 

   ![1574173065371](images\1574173065371.png)

5. 根据赫夫曼树，给各个字符,规定编码 (前缀编码)， 向左的路径为 0 向右的路径为 1 ， 编码 如下:  

   o: 1000 	u: 10010 	d: 100110	 y: 100111	 i: 101	 a : 110 

   k: 1110 	e: 1111 	j: 0000	 v: 0001	 l: 001 	: 01 

6. 按照上面的赫夫曼编码，我们的"i like like like java do you like a java" 字符串对应的编码为 (注 意这里我们使用的无损压缩)

   10101001101111011110100110111101111010011011110111101000011000011100110011110000110 01111000100100100110111101111011100100001100001110 通过赫夫曼编码处理 长度为 133

7. 长度为 ： 133

   原来长度是 359 , 压缩了 (359-133) / 359 = 62.9%



 此编码满足前缀编码, 即字符的编码都不能是其他字符编码的前缀。不会造成匹配的多义性 赫夫曼编码是无损处理方案 



**注意事项** 

>  注意, 这个赫夫曼树根据排序方法不同，也可能不太一样，这样对应的赫夫曼编码也不完全一样，但是 wpl 是 一样的，都是最小的, 最后生成的赫夫曼编码的长度是一样，比如: 如果我们让每次生成的新的二叉树总是排在权 值相同的二叉树的最后一个，则生成的二叉树为: 

![1574173652219](images\1574173652219.png)



#### 赫夫曼-数据压缩



 将给出的一段文本，比如 "i like like like java do you like a java" ， 根据前面的讲的赫夫曼编码原理，对其进行数 据 压 缩 处 理 ， 形 式 如 "1010100110111101111010011011110111101001101111011110100001100001110011001111000011001111000100100100 110111101111011100100001100001110 



#####  步骤 1,创建赫夫曼树

​	根据赫夫曼编码压缩数据的原理，需要创建 "i like like like java do you like a java" 对应的赫夫曼树. 

​	前面有讲过如何创建一个赫夫曼树直接上代码

**代码**

主要代码

```java
 //将一个字节数组转为node的列表 
 //创建赫夫曼树时使用
    public static List<Node> getNodes(byte[] bytes){
        List<Node> nodes = new ArrayList<>();
        Map<Byte,Integer> map = new HashMap<>();
        for (byte b : bytes) {
            map.put(b,map.getOrDefault(b,0)+1);
        }
        for (Map.Entry<Byte, Integer> entry : map.entrySet()) {
            nodes.add(new Node(entry.getKey(),entry.getValue()));
        }
        return nodes;
    }
//创建赫夫曼树
    public static Node createHuffmanTree(List<Node> nodes){
        while (nodes.size() >1){
            //排序,将最小的放前面
            Collections.sort(nodes);
            //取出前两个
            Node left = nodes.get(0);
            Node right = nodes.get(1);
            //创建一个parent
            Node parent = new Node(null, left.weight + right.weight);
            //将两个挂载到paren上
            parent.left = left;
            parent.right = right;
            //删除前两个元素
            nodes.remove(left);
            nodes.remove(right);
            //添加paren到nodes
            nodes.add(parent);
        }
        return nodes.get(0);
    }

```



##### 步骤2: 生成赫夫曼编码和赫夫曼编码后的数据 



 我们已经生成了 赫夫曼树, 下面我们继续完成任务

1. 生成赫夫曼树对应的赫夫曼编码 , 如下表: =01 a=100 d=11000 u=11001 e=1110 v=11011 i=101 y=11010 j=0010 k=1111 l=000 o=0011 
2. 使用赫夫曼编码来生成赫夫曼编码数据 ,即按照上面的赫夫曼编码，将"i like like like java do you like a java" 字符串生成对应的编码数据, 形式如下. 10101000101111111100100010111111110010001011111111001001010011011100011100000110111010001111001010 00101111111100110001001010011011100 3) 
3. 思路：前面已经分析过了，而且我们讲过了生成赫夫曼编码的具体实现。 



**主要代码**

```java
    //拼接路径,存储
    static StringBuilder stringBuilder = new StringBuilder();
    //结果集,对应的是每个字符key,权重value
    static Map<Byte,String> huffmanCodes = new HashMap<>();

	//生成赫夫曼编码
    //node: 节点
    //code: 节点的编码
    //stringBuilder: 字符串拼接
    private static void getCodes(Node node,String code,StringBuilder stringBuilder){
        StringBuilder stringBuilder1 = new StringBuilder(stringBuilder);
        //将code加入到stringbuilder
        stringBuilder1.append(code);
        //递归调用
        if(node !=null){
            //判断是叶子节点还是非叶子节点,如果是叶子节点, 进行处理
            if(node.data == null){
                //向左递归
                getCodes(node.left,"0",stringBuilder1);
                //向右递归
                getCodes(node.right,"1",stringBuilder1);
            }else{
                //叶子节点,说明拼接完成, 添加到map
                huffmanCodes.put(node.data,stringBuilder1.toString());
            }
        }
    }

//为了调用方便, 重载getCodes方法
 private static Map<Byte,String> getCodes(Node root){
       if(root ==null){
           return null;
       }
       getCodes(root.left,"0",stringBuilder);
       getCodes(root.right,"1",stringBuilder);
       return huffmanCodes;
    }


//处理赫夫曼编码后的数组
    // bytes : 原始数组
    // 编码表
    // 返回huffman编码后的数组
    private static byte[] zip(byte[] bytes,Map<Byte,String> huffmanCodes){
        StringBuilder stringBuilder = new StringBuilder();
        //先将 huffmancode 转换为 字符串
        for (byte by : bytes) {
            stringBuilder.append(huffmanCodes.get(by));
        }
        //创建一个byte数组
        // 获取byte数组的长度
        int len;
        if(stringBuilder.length() % 8 ==0){
            len = stringBuilder.length() / 8;
        }else{
            len = stringBuilder.length() / 8 +1;
        }
        // 创建
        byte[] huffmanBytes = new byte[len];
        //将字符串每8 转成一个byte, 组成一个byte数组
        int index = 0; // 数组下标
        for (int i = 0;i<stringBuilder.length(); i+=8){
            String str;
            //如果i+8大于,也就是说, 到最后一个元素了, 这个元素不满足8,就直接全取
            if(i+8 >stringBuilder.length()){
                str = stringBuilder.substring(i);
            }else{
                str = stringBuilder.substring(i, i + 8);
            }
            //转为2byte添加数组
            huffmanBytes[index] = (byte)Integer.parseInt(str,2);
            index ++;
        }
        // 最后返回
        return  huffmanBytes;
    }

```



#### 赫夫曼-数据解压



 使用赫夫曼编码来解码数据，具体要求是

1. 前面我们得到了赫夫曼编码和对应的编码 byte[] , 即:[-88, -65, -56, -65, -56, -65, -55, 77 , -57, 6, -24, -14, -117, -4, -60, -90, 28] 
2. 现在要求使用赫夫曼编码， 进行解码，又 重新得到原来的字符串"i like like like java do you like a java" 
3. 思路：解码过程，就是编码的一个逆向操作。 



**代码**

```java
	/**
     * @Description:  解码
     * @Date:  2019/11/20
     * @Param: [huffmanCodes, huffmanBytes]
     * @Param: huffmanCodes 赫夫曼编码表
     * @Param: huffmanBytes 赫夫曼字节数组
     * @return:  byte[]
     */
    private static byte[] decode(Map<Byte,String> huffmanCodes,byte[] huffmanBytes){
        //新建一个拼接字符串
        StringBuilder stringBuilder = new StringBuilder();
        //循环进行拼接
        for (int i = 0; i < huffmanBytes.length; i++) {
            byte b = huffmanBytes[i];
            boolean flag =  i == huffmanBytes.length -1;
            stringBuilder.append(byteToBitString(!flag,b));
        }
        //把字符串按照赫夫曼解码
        //需要先将赫夫曼表key和val对换,生成一个新的map, 解码用
        Map<String,Byte> map = new HashMap<>();
        for (Map.Entry<Byte, String> entry : huffmanCodes.entrySet()) {
            map.put(entry.getValue(),entry.getKey());
        }
        //将上面的字符串,进行解码,放入一个集合
        List<Byte> list = new ArrayList<>();
        //需要遍历字符串
        for (int i = 0; i <stringBuilder.length() ;) {
            boolean flag = true;
            int count = 1;
            Byte b = null;
            while (flag){
                b = map.get(stringBuilder.substring(i, i + count));
                if(b == null){
                    count++;
                }else{
                    flag = false;
                }
            }
            list.add(b); //添加到集合
            i += count; // 移动到i+count 的位置
        }
//        System.out.println(list);
        //循环结束,集合中的内容已经是字符了
        // 转换为byte
        byte[] bytes = new byte[list.size()];
        for (int i = 0; i < list.size(); i++) {
            bytes[i] = list.get(i);
        }
        return bytes;
    }

    /**
     * @Description:  讲一个byte转成一个二进制字符串
     * @Date:  2019/11/20
     * @Param: flag 是否补高位
     * @Param: b 单个字节
     * @return:  java.lang.String
     */
    private static String byteToBitString(boolean flag , byte b){
        //使用变量保存b
        int temp =b;
        //如果是正数,需要补高位
        if(flag){
            temp |= 256;
        }
        //转换为二进制码
        String str = Integer.toBinaryString(temp);
        //如果补了高位, 就需要截取
        if(flag){
            return str.substring(str.length()-8);
        }else{
            //没补
            return str;
        }
    }

```



#### 赫夫曼-文件压缩



 我们学习了通过赫夫曼编码对一个字符串进行编码和解码, 下面我们来完成对文件的压缩和解压， 

具体要求： 给你一个图片文件，要求对其进行无损压缩, 看看压缩效果如何。 



 **赫夫曼编码压缩文件注意事项** 

1. 如果文件本身就是经过压缩处理的，那么使用赫夫曼编码再压缩效率不会有明显变化, 比如视频,ppt 等等文件 [举例压一个 .ppt] 
2. 赫夫曼编码是按字节来处理的，因此可以处理所有的文件(二进制文件、文本文件) [举例压一个.xml 文件] 
3. 如果一个文件中的内容，重复的数据不多，压缩效果也不会很明显. 



 **思路**

读取文件-> 得到赫夫曼编码表 -> 完成压缩 

使用对象输出, 方便解码



**代码**

```java
**
     * @Description:  文件压缩
     * @Date:  2019/11/20
     * @Param: [srcFile, dstFile]
     * @return:  void
     */
    public static void zipFile(String srcFile,String dstFile){
        //创建文件输入流,
        InputStream is = null;
        //创建输出流
        OutputStream os = null;
        //对象输出流
        ObjectOutputStream oos = null;
        try {
            //创建输入流
            is = new FileInputStream(srcFile);
            //将文件流转为byte数组
            byte[] b = new byte[is.available()];
            //读取文件
            is.read(b);
            //进行压缩
            byte[] huffmanBytes = huffmanZip(b);
            //获取文件输出流
            os = new FileOutputStream(dstFile);
            //获取对象输出流
            oos = new ObjectOutputStream(os);
            //输出压缩后的编码
            //对象输出
            oos.writeObject(huffmanBytes);
            //需要将赫夫曼编码也输出, 用于解码
            oos.writeObject(huffmanCodes);
        } catch (Exception e) {
            e.printStackTrace();
        }finally {
            try {
                if(is != null){
                    is.close();
                }
                if(oos !=null){
                    oos.close();
                }
                if(os != null){
                    os.close();
                }
            } catch (IOException e) {
                e.printStackTrace();
            }

        }

    }

```





#### 赫夫曼-文件解码

 将前面压缩的文件，重新恢复成原来的文件。 

 **思路**

读取压缩文件(数据和赫夫曼编码表)-> 完成解压(文件恢复) 



**代码**

```java
/**
     * @Description:  解压
     * @Date:  2019/11/20
     * @Param: [zipFile, dstFile]
     * @return:  void
     */
    public static void unZip(String zipFile,String dstFile){
        //创建文件输入流
        InputStream is =null;
        //文件对象输入流
        ObjectInputStream ois = null;
        //文件输出流
        OutputStream os = null;
        try {
            //读取文件
            is = new FileInputStream(zipFile);
            ois = new ObjectInputStream(is);
            //读取字节
            byte[] huffmanBytes =  (byte[]) ois.readObject();
            //读取赫夫曼表
            Map<Byte,String> huffmanCodes = (Map<Byte,String>)ois.readObject();
            //解码
            byte[] bytes = decode(huffmanCodes, huffmanBytes);
            //写入文件
            os = new FileOutputStream(dstFile);
            os.write(bytes);
        } catch (Exception e) {
            e.printStackTrace();
        }finally {
            try {
                if(is != null){
                    is.close();
                }
                if(ois != null){
                    ois.close();
                }
                if(os != null){
                    os.close();
                }
            }catch (Exception e ){
                e.printStackTrace();
            }
        }
    }

```



#### 代码汇总

从下至上

数据压缩

数据解压

文件压缩

文件解压

```java
package com.yanlaoge;


import java.io.*;
import java.util.*;


/**
 * @ClassName: HuffmanCode
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/20 8:09
 **/
public class HuffmanCode {
    public static void main(String[] args) {
//        String content = "i like like like java do you like a java";
//        byte[] contentBytes = content.getBytes();
//        byte[] huffmanBytes = huffmanZip(contentBytes);
//        System.out.println(Arrays.toString(huffmanBytes));
//
//        byte[] decode = decode(huffmanCodes, huffmanBytes);
//        System.out.println("解码后的: " + new String(decode));
        String srcFile = "C:\\Users\\niunan\\Desktop\\123.png";
        String dstFile = "C:\\Users\\niunan\\Desktop\\321.zip";
        zipFile(srcFile,dstFile);
    }

    /**
     * @Description:  解压
     * @Date:  2019/11/20
     * @Param: [zipFile, dstFile]
     * @return:  void
     */
    public static void unZip(String zipFile,String dstFile){
        //创建文件输入流
        InputStream is =null;
        //文件对象输入流
        ObjectInputStream ois = null;
        //文件输出流
        OutputStream os = null;
        try {
            //读取文件
            is = new FileInputStream(zipFile);
            ois = new ObjectInputStream(is);
            //读取字节
            byte[] huffmanBytes =  (byte[]) ois.readObject();
            //读取赫夫曼表
            Map<Byte,String> huffmanCodes = (Map<Byte,String>)ois.readObject();
            //解码
            byte[] bytes = decode(huffmanCodes, huffmanBytes);
            //写入文件
            os = new FileOutputStream(dstFile);
            os.write(bytes);
        } catch (Exception e) {
            e.printStackTrace();
        }finally {
            try {
                if(is != null){
                    is.close();
                }
                if(ois != null){
                    ois.close();
                }
                if(os != null){
                    os.close();
                }
            }catch (Exception e ){
                e.printStackTrace();
            }
        }
    }

    /**
     * @Description:  文件压缩
     * @Date:  2019/11/20
     * @Param: [srcFile, dstFile]
     * @return:  void
     */
    public static void zipFile(String srcFile,String dstFile){
        //创建文件输入流,
        InputStream is = null;
        //创建输出流
        OutputStream os = null;
        //对象输出流
        ObjectOutputStream oos = null;
        try {
            //创建输入流
            is = new FileInputStream(srcFile);
            //将文件流转为byte数组
            byte[] b = new byte[is.available()];
            //读取文件
            is.read(b);
            //进行压缩
            byte[] huffmanBytes = huffmanZip(b);
            //获取文件输出流
            os = new FileOutputStream(dstFile);
            //获取对象输出流
            oos = new ObjectOutputStream(os);
            //输出压缩后的编码
            //对象输出
            oos.writeObject(huffmanBytes);
            //需要将赫夫曼编码也输出, 用于解码
            oos.writeObject(huffmanCodes);
        } catch (Exception e) {
            e.printStackTrace();
        }finally {
            try {
                if(is != null){
                    is.close();
                }
                if(oos !=null){
                    oos.close();
                }
                if(os != null){
                    os.close();
                }
            } catch (IOException e) {
                e.printStackTrace();
            }

        }

    }

    /**
     * @Description:  解码
     * @Date:  2019/11/20
     * @Param: [huffmanCodes, huffmanBytes]
     * @Param: huffmanCodes 赫夫曼编码表
     * @Param: huffmanBytes 赫夫曼字节数组
     * @return:  byte[]
     */
    private static byte[] decode(Map<Byte,String> huffmanCodes,byte[] huffmanBytes){
        //新建一个拼接字符串
        StringBuilder stringBuilder = new StringBuilder();
        //循环进行拼接
        for (int i = 0; i < huffmanBytes.length; i++) {
            byte b = huffmanBytes[i];
            boolean flag =  i == huffmanBytes.length -1;
            stringBuilder.append(byteToBitString(!flag,b));
        }
        //把字符串按照赫夫曼解码
        //需要先将赫夫曼表key和val对换,生成一个新的map, 解码用
        Map<String,Byte> map = new HashMap<>();
        for (Map.Entry<Byte, String> entry : huffmanCodes.entrySet()) {
            map.put(entry.getValue(),entry.getKey());
        }
        //将上面的字符串,进行解码,放入一个集合
        List<Byte> list = new ArrayList<>();
        //需要遍历字符串
        for (int i = 0; i <stringBuilder.length() ;) {
            boolean flag = true;
            int count = 1;
            Byte b = null;
            while (flag){
                b = map.get(stringBuilder.substring(i, i + count));
                if(b == null){
                    count++;
                }else{
                    flag = false;
                }
            }
            list.add(b); //添加到集合
            i += count; // 移动到i+count 的位置
        }
//        System.out.println(list);
        //循环结束,集合中的内容已经是字符了
        // 转换为byte
        byte[] bytes = new byte[list.size()];
        for (int i = 0; i < list.size(); i++) {
            bytes[i] = list.get(i);
        }
        return bytes;
    }

    /**
     * @Description:  讲一个byte转成一个二进制字符串
     * @Date:  2019/11/20
     * @Param: flag 是否补高位
     * @Param: b 单个字节
     * @return:  java.lang.String
     */
    private static String byteToBitString(boolean flag , byte b){
        //使用变量保存b
        int temp =b;
        //如果是正数,需要补高位
        if(flag){
            temp |= 256;
        }
        //转换为二进制码
        String str = Integer.toBinaryString(temp);
        //如果补了高位, 就需要截取
        if(flag){
            return str.substring(str.length()-8);
        }else{
            //没补
            return str;
        }
    }


    private static byte[] huffmanZip(byte[] contentBytes) {
        //1.将byte数组转为NodeList, 每个节点代表的是出现的字符和权重
        List<Node> nodes = getNodes(contentBytes);
        //2.创建为赫夫曼树
        Node huffmanTreeRoot = createHuffmanTree(nodes);
        //3.根据路径转换为赫夫曼编码
        Map<Byte, String> huffmanCodes = getCodes(huffmanTreeRoot);
        //4.将编码压缩为byte数组
        byte[] huffmanBytes = zip(contentBytes, huffmanCodes);
        return huffmanBytes;
    }

    //处理赫夫曼编码后的数组
    // bytes : 原始数组
    // 编码表
    // 返回huffman编码后的数组
    private static byte[] zip(byte[] bytes,Map<Byte,String> huffmanCodes){
        StringBuilder stringBuilder = new StringBuilder();
        //先将 huffmancode 转换为 字符串
        for (byte by : bytes) {
            stringBuilder.append(huffmanCodes.get(by));
        }
        //创建一个byte数组
        // 获取byte数组的长度
        int len;
        if(stringBuilder.length() % 8 ==0){
            len = stringBuilder.length() / 8;
        }else{
            len = stringBuilder.length() / 8 +1;
        }
        // 创建
        byte[] huffmanBytes = new byte[len];
        //将字符串每8 转成一个byte, 组成一个byte数组
        int index = 0; // 数组下标
        for (int i = 0;i<stringBuilder.length(); i+=8){
            String str;
            //如果i+8大于,也就是说, 到最后一个元素了, 这个元素不满足8,就直接全取
            if(i+8 >stringBuilder.length()){
                str = stringBuilder.substring(i);
            }else{
                str = stringBuilder.substring(i, i + 8);
            }
            //转为2byte添加数组
            huffmanBytes[index] = (byte)Integer.parseInt(str,2);
            index ++;
        }
        // 最后返回
        return  huffmanBytes;
    }


    //拼接路径,存储
    static StringBuilder stringBuilder = new StringBuilder();
    //结果集
    static Map<Byte,String> huffmanCodes = new HashMap<>();

    private static Map<Byte,String> getCodes(Node root){
       if(root ==null){
           return null;
       }
       getCodes(root.left,"0",stringBuilder);
       getCodes(root.right,"1",stringBuilder);
       return huffmanCodes;
    }

    //生成赫夫曼编码
    //node: 节点
    //code: 节点的编码
    //stringBuilder: 字符串拼接
    private static void getCodes(Node node,String code,StringBuilder stringBuilder){
        StringBuilder stringBuilder1 = new StringBuilder(stringBuilder);
        //将code加入到stringbuilder
        stringBuilder1.append(code);
        //递归调用
        if(node !=null){
            //判断是叶子节点还是非叶子节点,如果是叶子节点, 进行处理
            if(node.data == null){
                //向左递归
                getCodes(node.left,"0",stringBuilder1);
                //向右递归
                getCodes(node.right,"1",stringBuilder1);
            }else{
                //叶子节点,说明拼接完成, 添加到map
                huffmanCodes.put(node.data,stringBuilder1.toString());
            }
        }
    }

    //将一个字节数组转为node的列表
    public static List<Node> getNodes(byte[] bytes){
        List<Node> nodes = new ArrayList<>();
        Map<Byte,Integer> map = new HashMap<>();
        for (byte b : bytes) {
            map.put(b,map.getOrDefault(b,0)+1);
        }
        for (Map.Entry<Byte, Integer> entry : map.entrySet()) {
            nodes.add(new Node(entry.getKey(),entry.getValue()));
        }
        return nodes;
    }

    //创建赫夫曼树
    public static Node createHuffmanTree(List<Node> nodes){
        while (nodes.size() >1){
            //排序,将最小的放前面
            Collections.sort(nodes);
            //取出前两个
            Node left = nodes.get(0);
            Node right = nodes.get(1);
            //创建一个parent
            Node parent = new Node(null, left.weight + right.weight);
            //将两个挂载到paren上
            parent.left = left;
            parent.right = right;
            //删除前两个元素
            nodes.remove(left);
            nodes.remove(right);
            //添加paren到nodes
            nodes.add(parent);
        }
        return nodes.get(0);
    }

    //前序遍历
    public static void preOrder(Node root){
        if(root != null){
            root.preOrder();
        }else{
            System.out.println("空");
        }
    }
}

class Node implements  Comparable<Node>{
    Byte data;
    int weight;
    Node left;
    Node right;

    public Node(Byte data, int weight) {
        this.data = data;
        this.weight = weight;
    }

    @Override
    public String toString() {
        return "Node{" +
                "data=" + data +
                ", weight=" + weight +
                '}';
    }

    @Override
    public int compareTo(Node o) {
        return this.weight - o.weight;
    }

    public void preOrder(){
        System.out.println(this);
        if(this.left != null){
            this.left.preOrder();
        }
        if(this.right != null){
            this.right.preOrder();
        }
    }
}


```







### 二叉排序树

 **先看一个需求**

​	 给你一个数列 (7, 3, 10, 12, 5, 1, 9)，要求能够高效的完成对数据的查询和添加 

**分析**



* 使用数组 数组未排序， 优点：直接在数组尾添加，速度快。 缺点：查找速度慢. [示意图] 数组排序，优点：可以使用二分查找，查找速度快，缺点：为了保证数组有序，在添加新数据时，找到插入位 置后，后面的数据需整体移动，速度慢。[示意图] 
* 使用链式存储-链表 不管链表是否有序，查找速度都慢，添加数据速度比数组快，不需要数据整体移动。[示意图] 
* 使用二叉排序树 





####  二叉排序树介绍 

​	 **二叉排序树：BST: (Binary Sort(Search) Tree)**, 对于二叉排序树的任何一个非叶子节点，**要求左子节点的值比当 前节点的值小，右子节点的值比当前节点的值大**。

 	**特别说明**：如果有相同的值，可以将该节点放在左子节点或右子节点 



比如针对前面的数据 (7, 3, 10, 12, 5, 1, 9) ，对应的二叉排序树为：



![1574309008655](images\1574309008655.png)



####  二叉排序树创建和遍历 



 一个数组创建成对应的二叉排序树，并使用中序遍历二叉排序树，比如: 数组为 Array(7, 3, 10, 12, 5, 1, 9) ， 创 建成对应的二叉排序树为 

![1574309081323](images\1574309081323.png)



####  二叉排序树的删除 

 二叉排序树的删除情况比较复杂，有下面三种情况需要考虑 

1. 删除叶子节点 (比如：2, 5, 9, 12)
2. 删除只有一颗子树的节点 (比如：1) 
3. 删除有两颗子树的节点. (比如：7, 3，10 ) 
4. 操作的思路分析 

![1574309168433](images\1574309168433.png)



对删除结点的各种情况的思路分析: 

第一种情况: 

​	删除叶子节点 (比如：2, 5, 9, 12) 

​	思路

1. 需求先去找到要删除的结点 targetNode 
2. 找到 targetNode 的 父结点 parent 
3. 确定 targetNode 是 parent 的左子结点 还是右子结点 
4. 根据前面的情况来对应删除 左子结点 parent.left = null 右子结点 parent.right = null; 



第二种情况: 

​	删除只有一颗子树的节点 比如 1 

​	思路 

1. 需求先去找到要删除的结点 targetNode 
2. 找到 targetNode 的 父结点 parent 
3. 确定 targetNode 的子结点是左子结点还是右子结点 
4. targetNode 是 parent 的左子结点还是右子结点
5. 如果 targetNode 有左子结点
   1. 如果 targetNode 是 parent 的左子结点  parent.left = targetNode.left; 
   2. 如果 targetNode 是 parent 的右子结点   parent.right = targetNode.left; 
6. 如果 targetNode 有右子结点 
   1.  如果 targetNode 是 parent 的左子结点   parent.left = targetNode.right; 
   2.  如果 targetNode 是 parent 的右子结点  parent.right = targetNode.right 



 情况三 ： 

​	删除有两颗子树的节点. (比如：7, 3，10 ) 

​	思路 

1. 需求先去找到要删除的结点 targetNode 
2. 找到 targetNode 的 父结点 parent 
3. 从 targetNode 的右子树找到最小的结点 
4. 用一个临时变量，将 最小结点的值保存 temp = 11 
5. 删除该最小结点 
6. targetNode.value = temp 



 **二叉排序树删除结点的代码实现** 



```java
import javax.management.NotificationEmitter;
import java.lang.reflect.Parameter;

/**
 * @ClassName: BinarySortTreeDemo
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/20 18:18
 **/
public class BinarySortTreeDemo {
    public static void main(String[] args) {
        int[] arr = {7,3,10,12,5,1,9};
        BinarySortTree binarySortTree = new BinarySortTree();
        for (int i = 0; i <arr.length ; i++) {
            binarySortTree.add(new Node(arr[i]));
        }
        binarySortTree.infixOrder();
        binarySortTree.del(7);
        System.out.println("删除后");
        binarySortTree.infixOrder();

    }

}

class BinarySortTree{
    private Node root;

    public Node delRightTreeMin(Node node){
        Node temp = node;
        //传一个查找数的父节点开始查找
        while (temp.left != null){
            temp = temp.left;
        }
        //循环结束,就是最小值
        //删除
        del(temp.value);
        return temp;
    }


    /**
     * @Description:  删除节点
     * @Date:  2019/11/21
     * @Param: [value]
     * @return:  void
     */
    public void del(int value){
        //判断是否有根节点
        if(root ==null){
            System.out.println("树为空!");
            return;
        }else{
            //不为空
            //先获取要删除的节点
            Node targetNode = searchValue(value);
            if(targetNode == null){
                //说明, 没有要删除的节点
                System.out.println("删除节点不存在");
                return;
            }else{
                //有删除的节点
                //有如下几种情况
                //1.删除的是叶子节点
                //2.删除只有一个子树的节点
                //3.删除有两个子树的节点

                //如果当前树只有一个节点, 就直接删除
                if(root.left ==null && root.right ==null){
                    root = null;
                    return;
                }

                //删除节点是叶子节点
                //需要从父节点删除
                Node parentNode = searchParent(value);
                if(targetNode.left ==null && targetNode.right ==null){
                    //判断删除节点是父节点的右节点还是左节点
                    if(parentNode.left !=null && parentNode.left.value == value){
                        //是左边节点, 就直接值为空
                        parentNode.left =null;
                    }else if(parentNode.right !=null && parentNode.right.value == value){
                        //右节点
                        parentNode.right =null;
                    }
                }else if(targetNode.left !=null && targetNode.right !=null){
                    //删除有两个子树的节点
                    //找到最小值,删除,然后赋值给targetNode就可以了
                    //定义一个方法来完成查找,删除最小节点
                    Node min = delRightTreeMin(targetNode.right);
                    targetNode.value = min.value;
                } else{
                    //删除一个子树的节点
                    //判断是左还是右
                    if(targetNode.left !=null){
                        //左
                        if(parentNode != null){
                            //判断删除节点是父节点的左边还是右边
                            if(parentNode.left.value ==value){
                                parentNode.left = targetNode.left;
                            }else{
                                parentNode.right = targetNode.left;
                            }
                        }else{
                            root = targetNode.left;
                        }
                    }else{
                        //右
                        if(parentNode != null){
                            //判断删除节点是父节点的左边还是右边
                            if(parentNode.left.value == value){
                                parentNode.left = targetNode.right;
                            }else{
                                parentNode.right = targetNode.right;
                            }
                        }else{
                            root = targetNode.right;
                        }

                    }
                }


            }
        }
    }

    /**
     * @Description:  查询删除的节点
     * @Date:  2019/11/21
     * @Param: [value]
     * @return:  Node
     */
    public Node searchValue(int value){
        if(root == null){
            return null;
        }else{
            return root.searchValue(value);
        }
    }


    /**
     * @Description:  查询删除节点的父节点
     * @Date:  2019/11/21
     * @Param: [value]
     * @return:  Node
     */
    public Node searchParent(int value){
        if(root == null){
            return  null;
        }else{
            return root.searchParent(value);
        }
    }

    /**
     * @Description:  添加
     * @Date:  2019/11/20
     * @Param: [node]
     * @return:  void
     */
    public void add(Node node){
        if(root == null){
            root= node;
        }else{
            root.add(node);
        }
    }

    public void infixOrder(){
        if(root !=null){
            root.infixOrder();
        }else {
            System.out.println("为空");
        }

    }
}

class Node {
    int value;
    Node left;
    Node right;

    public Node(int value) {
        this.value = value;
    }

    @Override
    public String toString() {
        return "Node{" +
                "value=" + value +
                '}';
    }

    /**
     * @Description:  查找删除节点的父节点
     * @Date:  2019/11/21
     * @Param: [value]
     * @return:  Node
     */
    public Node searchParent(int value){
        //判断当前节点是否为父节点
        if((this.left != null &&this.left.value == value) || (this.right !=null && this.right.value == value)){
            return this;
        }else{
            if(value < this.value && this.left != null){
                //如果当前节点不是, 需要递归在左右两边查找
                return  this.left.searchParent(value);
            }else if(value > this.value && this.right != null){
                //查找右边
                return  this.right.searchParent(value);
            }else{
                //没找到
                return null;
            }
        }
    }

    /**
     * @Description:  查找删除节点
     * @Date:  2019/11/21
     * @Param: [value]
     * @return:  Node
     */
    public Node searchValue(int value){
        if(value == this.value){
            return this;
        } else if(value < this.value){
            //向左边查找
            if(this.left ==null){
                return null;
            }
            return this.left.searchValue(value);
        }else{
            //向右边查找
            if(this.right ==null){
                return null;
            }
            return this.right.searchValue(value);
        }
    }

    /**
     * @Description: 添加
     * @Date:  2019/11/20
     * @Param: [node]
     * @return:  void
     */
    public void add(Node node){
        if(node ==null){
            return;
        }
        if(node.value < this.value){
            if(this.left ==null){
                this.left = node;
            }else{
                this.left.add(node);
            }
        }else{
            if(this.right == null){
                this.right =node;
            }else{
                this.right.add(node);
            }
        }
    }

    public void infixOrder(){
        if(this.left != null){
            this.left.infixOrder();
        }
        System.out.println(this);
        if(this.right != null){
            this.right.infixOrder();
        }
    }
}


```



### 平衡二叉树(AVL)



 给你一个数列{1,2,3,4,5,6}，要求创建一颗二叉排序树(BST), 并分析问题所在. 



 左边 BST 存在的问题分析: 

1. 左子树全部为空，从形式上看，更像一个单链表. 
2. 插入速度没有影响 
3. 查询速度明显降低(因为需要依次比较), 不能发挥 BST  的优势，因为每次还需要比较左子树，其查询速度比  单链表还慢 
4. 解决方案-平衡二叉树(AVL) 



####  基本介绍 

1. 平衡二叉树也叫平衡**二叉搜索树（Self-balancing binary search tree）**又被称为 AVL 树， 可以保证查询效率较高。 
2. 具有以下特点：它是**一 棵空树**或**它的左右两个子树的高度差的绝对值不超过 1**，并且**左右两个子树都是一棵 平衡二叉树。**平衡二叉树的常用实现方法有红黑树、AVL、替罪羊树、Treap、伸展树等。 
3. 举例说明, 看看下面哪些 AVL 树, 为什么? 

![1574324664846](images\1574324664846.png)



#### 单旋转



首先需要几个方法,做为辅助, 为了找出子树的高度

在节点类中添加如下方法

```java
    /**
     * @Description:  返回左子树高度
     * @Date:  2019/11/21
     * @Param: []
     * @return:  int
     */
    public int leftHeight(){
        if(left ==null){
            return 0;
        }
        return left.height();
    }

    /**
     * @Description:  返回做子树高度
     * @Date:  2019/11/21
     * @Param: []
     * @return:  int
     */
    public int rightHeight(){
       if(right ==null){
           return 0;
       }
       return right.height();
    }

    /**
     * @Description:  返回当前节点的高度,以当前节点为根的高度
     * @Date:  2019/11/21
     * @Param: []
     * @return:  int
     */
    public int height(){
        return  Math.max(left == null? 0:left.height(),right == null? 0:right.height()) +1;
    }

```





##### 左旋转

 **要求**:

 给你一个数列，创建出对应的平衡二叉树.

​	数列 {4,3,6,5,7,8 }

**分析**

![1574324826732](images\1574324826732.png)



**代码**

在前面二叉排序树的基础上,增加方法

```java
	/**
     * @Description:  左旋
     * @Date:  2019/11/21
     * @Param: []
     * @return:  void
     */
    public void leftRotate(){
        //创建新的节点,为当前根节点的值
        Node newNode  = new Node(value);
        //把新节点的节点的左子树设置成当前节点的左子树
        newNode.left = left;
        //把新的节点的右子树设置成当前节点的右子树的左子树
        newNode.right = right.left;
        //把当前节点的值换为右节点的值
        value = right.value;
        //把当前节点的右子树设置成右子树的右子树
        right = right.right;
        //把当前节点的左子树设置为新节点
        left = newNode;
    }
    
    //在add方法中进行判断
	//每次添加一个数, 在结束的时候, 都需要进行判断,
	 public void add(Node node){
         //....
         //如果(左子树的高度-右子树的高度) >1 那么左旋
         if((leftHeight() - rightHeight())>1){
         	rightRotate();
         }
     }
    

```





##### 右旋转



 **要求**: 

​	给你一个数列，创建出对应的平衡二叉树.

​		数列 {10,12, 8, 9, 7, 6} 



**分析**



![1574325191298](images\1574325191298.png)



**代码**

```java
/**
     * @Description:  右旋转
     * @Date:  2019/11/21
     * @Param: []
     * @return:  void
     */
    public void rightRotate(){
        //和左旋类似
        //创建一个新的节点值未当前节点的值
        Node newNode = new Node(value);
        //新节点的右子树为当前节点的右子树
        newNode.right = right;
        //新节点的左子树为当前节点的左子树的右子树
        newNode.left = left.right;
        //当前节点值改为当前节点左子树的值
        value = left.value;
        //当前节点的左子树为当前节点的左子树的左子树
        left = left.left;
        //当前节点右子树为新的节点
        right = newNode;
    }
    
    //在添加方法中增加判断
    public void add(Node node){
  		//....
        //当添加完一个条件完成后,
        //如果(右子树的高度-左子树的高度) >1 那么左旋
        if((rightHeight() - leftHeight()) >1){
            leftRotate();
        }
        //如果(左子树的高度-右子树的高度) >1 那么左旋
        if((leftHeight() - rightHeight())>1){
            rightRotate();
        }
    }

```



#### 双旋转

 前面的两个数列，进行单旋转(即一次旋转)就可以将非平衡二叉树转成平衡二叉树,但是在某些情况下，单旋转 不能完成平衡二叉树的转换。

​	比如数列

int[] arr = { 10, 11, 7, 6, 8, 9 }; 运行原来的代码可以看到，并没有转成 AVL 树. 

int[] arr = {2,1,6,5,7,3}; // 运行原来的代码可以看到，并没有转成 AVL 树 



**问题分析**

![1574325397181](images\1574325397181.png)



**解决思路分析**

1. 当符号右旋转的条件时 
2. 如果它的左子树的右子树高度大于它的左子树的高度 
3. 先对当前这个结点的左节点进行左旋转 
4. . 在对当前结点进行右旋转的操作即可 



**代码**

```java
/**
     * @Description: 添加
     * @Date:  2019/11/20
     * @Param: [node]
     * @return:  void
     */
    public void add(Node node){
		//..
        //当添加完一个条件完成后,
        //如果(右子树的高度-左子树的高度) >1 那么左旋
        if((rightHeight() - leftHeight()) >1){
            //如果他的 右子树的左子树 大于 右子树的右子树 ,进行右旋转
            if(right != null && right.leftHeight() > right.rightHeight()){
                right.rightRotate();
                leftRotate();
            }else{
                leftRotate();
            }
            return; //!! 需要退出
        }
        //如果(左子树的高度-右子树的高度) >1 那么左旋
        if((leftHeight() - rightHeight())>1){
            //如果它的 左子树的右子树大于 左子树先对左子树 进行左旋转
            if(left != null && left.rightHeight() > left.leftHeight()){
                left.leftRotate();
                rightRotate();
            }else{
                rightRotate();
            }
        }
    }

```



#### 代码汇总

```java
package com.yanlaoge;

/**
 * @ClassName: AvlTreeDemo
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/21 13:47
 **/
public class AvlTreeDemo {
    public static void main(String[] args) {
//        int[] arr = {4,3,6,5,7,8};
//        int[] arr = {10,12,8,9,7,6};
        int[] arr = {10,11,7,6,8,9};
        AvlTree avlTree = new AvlTree();
        for (int i = 0; i < arr.length; i++) {
            avlTree.add(new Node(arr[i]));
        }
        avlTree.infixOrder();
        System.out.println(avlTree.getRoot().height());      // 4
        System.out.println(avlTree.getRoot().leftHeight());  // 1
        System.out.println(avlTree.getRoot().rightHeight()); // 3
        System.out.println(avlTree.getRoot());


    }
}

class AvlTree{
    private Node root;

    public Node getRoot() {
        return root;
    }

    /**
     * @Description:  删除右子树的最小值
     * @Date:  2019/11/21
     * @Param: [node]
     * @return:  com.yanlaoge.Node
     */
    public Node delRightTreeMin(Node node){
        Node temp = node;
        //传一个查找数的父节点开始查找
        while (temp.left != null){
            temp = temp.left;
        }
        //循环结束,就是最小值
        //删除
        del(temp.value);
        return temp;
    }


    /**
     * @Description:  删除节点
     * @Date:  2019/11/21
     * @Param: [value]
     * @return:  void
     */
    public void del(int value){
        //判断是否有根节点
        if(root ==null){
            System.out.println("树为空!");
            return;
        }else{
            //不为空
            //先获取要删除的节点
            Node targetNode = searchValue(value);
            if(targetNode == null){
                //说明, 没有要删除的节点
                System.out.println("删除节点不存在");
                return;
            }else{
                //有删除的节点
                //有如下几种情况
                //1.删除的是叶子节点
                //2.删除只有一个子树的节点
                //3.删除有两个子树的节点

                //如果当前树只有一个节点, 就直接删除
                if(root.left ==null && root.right ==null){
                    root = null;
                    return;
                }

                //删除节点是叶子节点
                //需要从父节点删除
                Node parentNode = searchParent(value);
                if(targetNode.left ==null && targetNode.right ==null){
                    //判断删除节点是父节点的右节点还是左节点
                    if(parentNode.left !=null && parentNode.left.value == value){
                        //是左边节点, 就直接值为空
                        parentNode.left =null;
                    }else if(parentNode.right !=null && parentNode.right.value == value){
                        //右节点
                        parentNode.right =null;
                    }
                }else if(targetNode.left !=null && targetNode.right !=null){
                    //删除有两个子树的节点
                    //找到最小值,删除,然后赋值给targetNode就可以了
                    //定义一个方法来完成查找,删除最小节点
                    Node min = delRightTreeMin(targetNode.right);
                    targetNode.value = min.value;
                } else{
                    //删除一个子树的节点
                    //判断是左还是右
                    if(targetNode.left !=null){
                        //左
                        if(parentNode != null){
                            //判断删除节点是父节点的左边还是右边
                            if(parentNode.left.value ==value){
                                parentNode.left = targetNode.left;
                            }else{
                                parentNode.right = targetNode.left;
                            }
                        }else{
                            root = targetNode.left;
                        }
                    }else{
                        //右
                        if(parentNode != null){
                            //判断删除节点是父节点的左边还是右边
                            if(parentNode.left.value == value){
                                parentNode.left = targetNode.right;
                            }else{
                                parentNode.right = targetNode.right;
                            }
                        }else{
                            root = targetNode.right;
                        }

                    }
                }


            }
        }
    }

    /**
     * @Description:  查询删除的节点
     * @Date:  2019/11/21
     * @Param: [value]
     * @return:  Node
     */
    public Node searchValue(int value){
        if(root == null){
            return null;
        }else{
            return root.searchValue(value);
        }
    }


    /**
     * @Description:  查询删除节点的父节点
     * @Date:  2019/11/21
     * @Param: [value]
     * @return:  Node
     */
    public Node searchParent(int value){
        if(root == null){
            return  null;
        }else{
            return root.searchParent(value);
        }
    }

    /**
     * @Description:  添加
     * @Date:  2019/11/20
     * @Param: [node]
     * @return:  void
     */
    public void add(Node node){
        if(root == null){
            root= node;
        }else{
            root.add(node);
        }
    }

    /**
     * @Description:  中序遍历
     * @Date:  2019/11/21
     * @Param: []
     * @return:  void
     */
    public void infixOrder(){
        if(root !=null){
            root.infixOrder();
        }else {
            System.out.println("为空");
        }

    }
}

class Node {
    int value;
    Node left;
    Node right;

    public Node(int value) {
        this.value = value;
    }

    /**
     * @Description:  返回左子树高度
     * @Date:  2019/11/21
     * @Param: []
     * @return:  int
     */
    public int leftHeight(){
        if(left ==null){
            return 0;
        }
        return left.height();
    }

    /**
     * @Description:  返回做子树高度
     * @Date:  2019/11/21
     * @Param: []
     * @return:  int
     */
    public int rightHeight(){
       if(right ==null){
           return 0;
       }
       return right.height();
    }

    /**
     * @Description:  返回当前节点的高度,以当前节点为根的高度
     * @Date:  2019/11/21
     * @Param: []
     * @return:  int
     */
    public int height(){
        return  Math.max(left == null? 0:left.height(),right == null? 0:right.height()) +1;
    }

    /**
     * @Description:  左旋
     * @Date:  2019/11/21
     * @Param: []
     * @return:  void
     */
    public void leftRotate(){
        //创建新的节点,为当前根节点的值
        Node newNode  = new Node(value);
        //把新节点的节点的左子树设置成当前节点的左子树
        newNode.left = left;
        //把新的节点的右子树设置成当前节点的右子树的左子树
        newNode.right = right.left;
        //把当前节点的值换为右节点的值
        value = right.value;
        //把当前节点的右子树设置成右子树的右子树
        right = right.right;
        //把当前节点的左子树设置为新节点
        left = newNode;
    }

    /**
     * @Description:  右旋转
     * @Date:  2019/11/21
     * @Param: []
     * @return:  void
     */
    public void rightRotate(){
        //和左旋类似
        //创建一个新的节点值未当前节点的值
        Node newNode = new Node(value);
        //新节点的右子树为当前节点的右子树
        newNode.right = right;
        //新节点的左子树为当前节点的左子树的右子树
        newNode.left = left.right;
        //当前节点值改为当前节点左子树的值
        value = left.value;
        //当前节点的左子树为当前节点的左子树的左子树
        left = left.left;
        //当前节点右子树为新的节点
        right = newNode;
    }

    /**
     * @Description:  查找删除节点的父节点
     * @Date:  2019/11/21
     * @Param: [value]
     * @return:  Node
     */
    public Node searchParent(int value){
        //判断当前节点是否为父节点
        if((this.left != null &&this.left.value == value) || (this.right !=null && this.right.value == value)){
            return this;
        }else{
            if(value < this.value && this.left != null){
                //如果当前节点不是, 需要递归在左右两边查找
                return  this.left.searchParent(value);
            }else if(value > this.value && this.right != null){
                //查找右边
                return  this.right.searchParent(value);
            }else{
                //没找到
                return null;
            }
        }
    }

    /**
     * @Description:  查找删除节点
     * @Date:  2019/11/21
     * @Param: [value]
     * @return:  Node
     */
    public Node searchValue(int value){
        if(value == this.value){
            return this;
        } else if(value < this.value){
            //向左边查找
            if(this.left ==null){
                return null;
            }
            return this.left.searchValue(value);
        }else{
            //向右边查找
            if(this.right ==null){
                return null;
            }
            return this.right.searchValue(value);
        }
    }

    /**
     * @Description: 添加
     * @Date:  2019/11/20
     * @Param: [node]
     * @return:  void
     */
    public void add(Node node){
        if(node ==null){
            return;
        }
        if(node.value < this.value){
            if(this.left ==null){
                this.left = node;
            }else{
                this.left.add(node);
            }
        }else{
            if(this.right == null){
                this.right =node;
            }else{
                this.right.add(node);
            }
        }

        //当添加完一个条件完成后,
        //如果(右子树的高度-左子树的高度) >1 那么左旋
        if((rightHeight() - leftHeight()) >1){
            //如果他的 右子树的左子树 大于 右子树的右子树 ,进行右旋转
            if(right != null && right.leftHeight() > right.rightHeight()){
                right.rightRotate();
                leftRotate();
            }else{
                leftRotate();
            }
            return; //!! 需要退出
        }
        //如果(左子树的高度-右子树的高度) >1 那么左旋
        if((leftHeight() - rightHeight())>1){
            //如果它的 左子树的右子树大于 左子树先对左子树 进行左旋转
            if(left != null && left.rightHeight() > left.leftHeight()){
                left.leftRotate();
                rightRotate();
            }else{
                rightRotate();
            }
        }
    }

    /**
     * @Description:  中序遍历
     * @Date:  2019/11/21
     * @Param: []
     * @return:  void
     */
    public void infixOrder(){
        if(this.left != null){
            this.left.infixOrder();
        }
        System.out.println(this);
        if(this.right != null){
            this.right.infixOrder();
        }
    }

    @Override
    public String toString() {
        return "Node{" +
                "value=" + value +
                '}';
    }
}

```



### 多路查找树



#### 二叉树问题分析

 二叉树的操作效率较高，但是也存在问题, 请看下面的二叉树 



![1574337124937](images\1574337124937.png)

1. 二叉树需要加载到内存的，如果二叉树的节点少，没有什么问题，但是如果二叉树的节点很多(比如 1 亿)， 就 存在如下问题: 
2. 问题 1：在构建二叉树时，需要多次进行 i/o 操作(海量数据存在数据库或文件中)，节点海量，构建二叉树时， 速度有影响 
3. 问题 2：节点海量，也会造成二叉树的高度很大，会降低操作速度 



####  多叉树 

1. 在二叉树中，每个节点有数据项，最多有两个子节点。如果允许每个节点可以有更多的数据项和更多的子节点， 就是多叉树（multiway tree） 
2. 后面我们讲解的 2-3 树，2-3-4 树就是多叉树，多叉树通过重新组织节点，减少树的高度，能对二叉树进行优化。 
3. 举例说明(下面 2-3 树就是一颗多叉树) 

![1574338524954](images\1574338524954.png)



####  B 树的基本介绍 

 B 树通过重新组织节点，降低树的高度，并且减少 i/o 读写次数来提升效率。 

![1574339376662](images\1574339376662.png)

1. 如图 B 树通过重新组织节点， 降低了树的高度. 
2. 文件系统及数据库系统的设计者利用了磁盘预读原理，将一个节点的大小设为等于一个页(页得大小通常为 4k)， 这样每个节点只需要一次 I/O 就可以完全载入 
3. 将树的度 M 设置为 1024，在 600 亿个元素中最多只需要 4 次 I/O 操作就可以读取到想要的元素, B 树(B+)广泛 应用于文件存储系统以及数据库系统中 



####  2-3 树 

2-3 树是最简单的 B 树结构, 具有如下特点: 

1. 2-3 树的所有叶子节点都在同一层.(只要是 B 树都满足这个条件) 
2. 有两个子节点的节点叫二节点，二节点要么没有子节点，要么有两个子节点. 
3. 有三个子节点的节点叫三节点，三节点要么没有子节点，要么有三个子节点 
4. 2-3 树是由二节点和三节点构成的树。 

 **2-3 树应用案例** 

 将数列{16, 24, 12, 32, 14, 26, 34, 10, 8, 28, 38, 20} 构建成 2-3 树，并保证数据插入的大小顺序。(演示一下构建 2-3 树的过程.) 

![1574341229531](images\1574341229531.png)



 插入规则: 

1. 2-3 树的所有叶子节点都在同一层.(只要是 B 树都满足这个条件) 
2. 有两个子节点的节点叫二节点，二节点要么没有子节点，要么有两个子节点. 
3. 有三个子节点的节点叫三节点，三节点要么没有子节点，要么有三个子节点
4. 当按照规则插入一个数到某个节点时，不能满足上面三个要求，就需要拆，先向上拆，如果上层满，则拆本层， 拆后仍然需要满足上面 3 个条件。 
5. 对于三节点的子树的值大小仍然遵守(BST 二叉排序树)的规则 



 除了 23 树，还有 234 树等，概念和 23 树类似，也是一种 B 树。 如图: 

![1574341339211](images\1574341339211.png)



####  B 树、B+树和 B*树 



#####  B 树的介绍

 B-tree 树即 B 树，B 即 Balanced，平衡的意思。有人把 B-tree 翻译成 B-树，容易让人产生误解。会以为 B-树 是一种树，而 B 树又是另一种树。实际上，B-tree 就是指的 B 树。 

![1574342555673](images\1574342555673.png)

 对上图的说明: 

1. B 树的阶：节点的最多子节点个数。比如 2-3 树的阶是 3，2-3-4 树的阶是 4 
2. B-树的搜索，从根结点开始，对结点内的关键字（有序）序列进行二分查找，如果命中则结束，否则进入查询 关键字所属范围的儿子结点；重复，直到所对应的儿子指针为空，或已经是叶子结点 
3. 关键字集合分布在整颗树中, 即叶子节点和非叶子节点都存放数据. 
4. 搜索有可能在非叶子结点结束 5) 其搜索性能等价于在关键字全集内做一次二分查找 



#####  B+树的介绍 

B+树是 B 树的变体，也是一种多路搜索树 



![1574342718290](images\1574342718290.png)



 **对上图的说明:** 

1. B+树的搜索与 B 树也基本相同，区别是 B+树只有达到叶子结点才命中（B 树可以在非叶子结点命中），其性 能也等价于在关键字全集做一次二分查找 
2. 所有关键字都出现在叶子结点的链表中（即数据只能在叶子节点【也叫稠密索引】），且链表中的关键字(数据) 恰好是有序的。 
3. 不可能在非叶子结点命中 
4. 非叶子结点相当于是叶子结点的索引（稀疏索引），叶子结点相当于是存储（关键字）数据的数据层
5. 更适合文件索引系统 
6. B 树和 B+树各有自己的应用场景，不能说 B+树完全比 B 树好，反之亦然  



#####  **B*树的介绍** 

 B*树是 B+树的变体，在 B+树的非根和非叶子结点再增加指向兄弟的指针。 



![1574343742811](images\1574343742811.png)



 B*树的说明: *

1. B树定义了非叶子结点关键字个数至少为(2/3)*M，即块的最低使用率为 2/3，而 B+树的块的最低使用率为的 1/2。 *
2. *从第 1 个特点我们可以看出，B*树分配新结点的概率比 B+树要低，空间使用率更高 



## 图

###  图基本介绍 

1. 前面我们学了线性表和树 
2. 线性表局限于一个直接前驱和一个直接后继的关系 
3. 树也只能有一个直接前驱也就是父节点 
4. 当我们需要表示多对多的关系时， 这里我们就用到了图。 



###  图的举例说明 

 图是一种数据结构，其中结点可以具有零个或多个相邻元素。两个结点之间的连接称为边。 结点也可以称为 顶点。如图： 

![1574405824161](images\1574405824161.png)

###  图的常用概念 

* 顶点(vertex) 
* 边(edge) 
* 路径 
* 无向图(图1)
* 有向图
* 带权图





**无向图**

![1574405884702](images\1574405884702.png)



**有向图&带权图**



![1574405976124](images\1574405976124.png)

###  图的表示方式 

 图的表示方式有两种：

1. 二维数组表示（邻接矩阵）
2. 链表表示（邻接表）。 

####  邻接矩阵 

 邻接矩阵是表示图形中顶点之间相邻关系的矩阵，对于 n 个顶点的图而言，矩阵是的 row 和 col 表示的是 1....n 个点。 

![1574406046068](images\1574406046068.png)



####  邻接表 

1. 邻接矩阵需要为每个顶点都分配 n 个边的空间，其实有很多边都是不存在,会造成空间的一定损失. 
2. 邻接表的实现只关心存在的边，不关心不存在的边。因此没有空间浪费，邻接表由数组+链表组成 

![1574406093043](images\1574406093043.png)

###  快速入门案例 

 **要求**

代码实现如下图结构. 



![1574406192980](images\1574406192980.png)

 **思路分析**

1. 存储顶点 String 使用 ArrayList 
2. 保存矩阵 int[][] edges 



**代码**

```java
/**
     * @Description:  插入顶点
     * @Date:  2019/11/22
     * @Param: [vertex]
     * @return:  void
     */
    public void insertVertex(String vertex){
        vertexList.add(vertex);
    }

    /**
     * @Description:  添加边
     * @Date:  2019/11/22
     * @Param: [v1, v2, weight]
     * @return:  void
     */
    public void insertEdge(int v1,int v2,int weight){
        edges[v1][v2] = weight;
        edges[v2][v1] = weight;
        numOfedges ++;
    }


```



###  深度优先遍历介绍 

####  图遍历介绍

​	 所谓图的遍历，即是对结点的访问。一个图有那么多个结点，如何遍历这些结点，需要特定策略，一般有两种 访问策略: (1)深度优先遍历 (2)广度优先遍历 

####  深度优先遍历基本思想

 图的深度优先搜索(Depth First Search) 。 

1. 深度优先遍历，从初始访问结点出发，初始访问结点可能有多个邻接结点，深度优先遍历的策略就是首先访问 第一个邻接结点，然后再以这个被访问的邻接结点作为初始结点，访问它的第一个邻接结点， 可以这样理解： 每次都在访问完当前结点后首先访问当前结点的第一个邻接结点。 
2. 我们可以看到，这样的访问策略是优先往纵向挖掘深入，而不是对一个结点的所有邻接结点进行横向访问。 
3. 显然，深度优先搜索是一个递归的过程 



#### 深度优先遍历算法步骤

1. 访问初始结点 v，并标记结点 v 为已访问。 
2. 查找结点 v 的第一个邻接结点 w。 
3. 若 w 存在，则继续执行 4，如果 w 不存在，则回到第 1 步，将从 v 的下一个结点继续。 4
4. 若 w 未被访问，对 w 进行深度优先遍历递归（即把 w 当做另一个 v，然后进行步骤 123）。 5
5. 查找结点 v 的 w 邻接结点的下一个邻接结点，转到步骤 3。 



![1574406537139](images\1574406537139.png)

#### 代码实现

```java
/**
     * @Description:  循环遍历所有节点
     * @Date:  2019/11/22
     * @Param: []
     * @return:  void
     */
    public void dfs(){
        for (int i = 0; i < getNumOfVertex(); i++) {
            if(!isVisited[i]){
                dfs(isVisited,i);
            }
        }
        
    }


    /**
     * @Description:  遍历能够直接访问的节点
     * @Date:  2019/11/22
     * @Param: [isVisited, i]
     * @return:  void
     */
    private void dfs(boolean[] isVisited,int i){
        //访问节点
        System.out.print(getValueByIndex(i)+ "->");
        //先将当前下标设置为已经访问
        isVisited[i] = true;
        //查找下一个邻接节点
        int w = getFirstNeighbor(i);
        //循环递归遍历
        while (w != -1){
            //需要先判断有没有被访问过
            if(!isVisited[w]){
                dfs(isVisited,w);
            }
            //如果被访问过
            //获取下一个邻接节点
            w = getNextNeighbor (i,w);
        }

        //如果w不存在就退出循环,
        //在重载的方法里开始下一轮查找
    }

```



###  广度优先遍历

####  广度优先遍历基本思想 

1. 图的广度优先搜索(Broad First Search) 。 
2. 类似于一个分层搜索的过程，广度优先遍历需要使用一个队列以保持访问过的结点的顺序，以便按这个顺序来 访问这些结点的邻接结点 



#### 广度优先遍历算法步骤

1. 访问初始结点 v 并标记结点 v 为已访问。
2. 结点 v 入队列 
3. 当队列非空时，继续执行，否则算法结束。 
4. 出队列，取得队头结点 u。 
5. 查找结点 u 的第一个邻接结点 w。
6. 若结点 u 的邻接结点 w 不存在，则转到步骤 3；否则循环执行以下三个步骤：
   1.  若结点 w 尚未被访问，则访问结点 w 并标记为已访问。 
   2.  结点 w 入队列 
   3.  查找结点 u 的继 w 邻接结点后的下一个邻接结点 w，转到步骤 6。   



####  广度优先算法的图示 

![1574406725233](images\1574406725233.png)



#### 代码实现

```java
public void bfs(){
        for (int i =0;i<getNumOfVertex();i++){
            if(!isVisited[i]){
                bfs(isVisited,i);
            }
        }
    }


    /**
     * @Description:  一个节点进行广度优先遍历
     * @Date:  2019/11/22
     * @Param: [isVisited, i]
     * @return:  void
     */
    private void bfs(boolean[] isVisited,int i){
        int u; // 标识队列的头节点对应下标
        int w; // 邻接节点
        //队列,记录节点访问的顺序
        LinkedList<Integer> queue = new LinkedList<>();
        //访问节点
        System.out.print(getValueByIndex(i)+"->");
        //将节点置为已访问
        isVisited[i] = true;
        //将节点添加到队列
        queue.addLast(i);
        //队列非空就一直循环
        while ( !queue.isEmpty()){
            //取出队列元素
            u = queue.removeFirst();
            //获取第一个邻接节点下标
            w = getFirstNeighbor(u);
            //如果w存在就进行
            while (w != -1){
                //判断有没有被访问
                if(!isVisited[w]){
                    //进行访问
                    System.out.print(getValueByIndex(w)+"->");
                    //访问之后置为已访问
                    isVisited[w] = true;
                    //访问之后需要将元素放入已访问的队列里, 如果下次有不能访问的时候,就取出已访问的过的, 进行遍历
                    queue.addLast(w);
                }
                //已经访问
                //以u为前驱,找w后面的下一个邻接节点
                //假如: A 的C已经访问了,  下一次, 就A的C进行,看对D访问了没有
                //体现出广度优先
                w = getNextNeighbor(u,w);
            }
        }

    }

```



###  图的代码汇总 

```java
package com.yanlaoge;

import java.util.*;

/**
 * @ClassName: Graph
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/22 8:31
 **/
public class Graph {
    private List<String> vertexList;
    private int[][] edges;
    private int numOfedges;
    private boolean[] isVisited;

    public static void main(String[] args) {
        int n = 5;
        String[] Vertexs = {"A","B","C","D","E"};
        Graph graph = new Graph(n);
        for (String vertex : Vertexs) {
            graph.insertVertex(vertex);
        }

        graph.insertEdge(0,1,1);
        graph.insertEdge(0,2,1);
        graph.insertEdge(1,2,1);
        graph.insertEdge(1,3,1);
        graph.insertEdge(1,4,1);

//        graph.show();
//        graph.dfs();
        graph.bfs();
    }


    /**
     * @Description:  构造方法, 初始化变量
     * @Date:  2019/11/22
     * @Param: [n]
     * @return:
     */
    public Graph(int n) {
        vertexList = new ArrayList<>();
        edges = new int[n][n];
        numOfedges = 0;
        isVisited = new boolean[n];
    }


    public void bfs(){
        for (int i =0;i<getNumOfVertex();i++){
            if(!isVisited[i]){
                bfs(isVisited,i);
            }
        }
    }


    /**
     * @Description:  一个节点进行广度优先遍历
     * @Date:  2019/11/22
     * @Param: [isVisited, i]
     * @return:  void
     */
    private void bfs(boolean[] isVisited,int i){
        int u; // 标识队列的头节点对应下标
        int w; // 邻接节点
        //队列,记录节点访问的顺序
        LinkedList<Integer> queue = new LinkedList<>();
        //访问节点
        System.out.print(getValueByIndex(i)+"->");
        //将节点置为已访问
        isVisited[i] = true;
        //将节点添加到队列
        queue.addLast(i);
        //队列非空就一直循环
        while ( !queue.isEmpty()){
            //取出队列元素
            u = queue.removeFirst();
            //获取第一个邻接节点下标
            w = getFirstNeighbor(u);
            //如果w存在就进行
            while (w != -1){
                //判断有没有被访问
                if(!isVisited[w]){
                    //进行访问
                    System.out.print(getValueByIndex(w)+"->");
                    //访问之后置为已访问
                    isVisited[w] = true;
                    //访问之后需要将元素放入已访问的队列里, 如果下次有不能访问的时候,就取出已访问的过的, 进行遍历
                    queue.addLast(w);
                }
                //已经访问
                //以u为前驱,找w后面的下一个邻接节点
                //假如: A 的C已经访问了,  下一次, 就A的C进行,看对D访问了没有
                //体现出广度优先
                w = getNextNeighbor(u,w);
            }
        }

    }

    /**
     * @Description:  循环遍历所有节点
     * @Date:  2019/11/22
     * @Param: []
     * @return:  void
     */
    public void dfs(){
        for (int i = 0; i < getNumOfVertex(); i++) {
            if(!isVisited[i]){
                dfs(isVisited,i);
            }
        }
        
    }


    /**
     * @Description:  遍历能够直接访问的节点
     * @Date:  2019/11/22
     * @Param: [isVisited, i]
     * @return:  void
     */
    private void dfs(boolean[] isVisited,int i){
        //访问节点
        System.out.print(getValueByIndex(i)+ "->");
        //先将当前下标设置为已经访问
        isVisited[i] = true;
        //查找下一个邻接节点
        int w = getFirstNeighbor(i);
        //循环递归遍历
        while (w != -1){
            //需要先判断有没有被访问过
            if(!isVisited[w]){
                dfs(isVisited,w);
            }
            //如果被访问过
            //获取下一个邻接节点
            w = getNextNeighbor (i,w);
        }

        //如果w不存在就退出循环,
        //在重载的方法里开始下一轮查找
    }


    /**
     * @Description:  查找邻接节点
     * @Date:  2019/11/22
     * @Param: [index]
     * @return:  int
     */
    public int getFirstNeighbor(int index){
        for (int i = 0;i<vertexList.size();i++){
            if(edges[index][i] > 0){
                return i;
            }
        }
        return -1;
    }

    /**
     * @Description:  根据前一个邻接节点的下标,获取下一个邻接节点
     * @Date:  2019/11/22
     * @Param: []
     * @return:  int
     */
    public int getNextNeighbor( int v1,int v2){
        for (int i = v2 +1; i < vertexList.size(); i++) {
            if(edges[v1][i]> 0){
                return i;
            }
        }
        return  -1;
    }


    /**
     * @Description:  遍历
     * @Date:  2019/11/22
     * @Param: []
     * @return:  void
     */
    public void show(){
        for (int[] edge : edges) {
            System.out.println(Arrays.toString(edge));
        }
    }

    /**
     * @Description:  返回顶点个数
     * @Date:  2019/11/22
     * @Param: []
     * @return:  int
     */
    public int getNumOfVertex(){
       return vertexList.size();
    }

    /**
     * @Description:  返回边的数量
     * @Date:  2019/11/22
     * @Param: []
     * @return:  int
     */
    public int getNumofEdges(){
        return numOfedges;
    }

    /**
     * @Description:  通过索引获取顶点对应的数据
     * @Date:  2019/11/22
     * @Param: [index]
     * @return:  java.lang.String
     */
    public String getValueByIndex(int index){
        return vertexList.get(index);
    }

    /**
     * @Description:  获取权重
     * @Date:  2019/11/22
     * @Param: [v1, v2]
     * @return:  int
     */
    public int getWeight(int v1,int v2){
        return edges[v1][v2];
    }

    /**
     * @Description:  插入顶点
     * @Date:  2019/11/22
     * @Param: [vertex]
     * @return:  void
     */
    public void insertVertex(String vertex){
        vertexList.add(vertex);
    }

    /**
     * @Description:  添加边
     * @Date:  2019/11/22
     * @Param: [v1, v2, weight]
     * @return:  void
     */
    public void insertEdge(int v1,int v2,int weight){
        edges[v1][v2] = weight;
        edges[v2][v1] = weight;
        numOfedges ++;
    }


}


```

 

### 图的深度优先 VS 广度优先 

![1574406871329](images\1574406871329.png)

