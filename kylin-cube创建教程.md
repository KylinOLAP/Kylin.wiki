### I. 新建一个项目
1. 由顶部菜单栏进入`Query`页面，然后点击`Manage Projects`。

   ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/1%20manage-prject.png)

2. 点击`+ Project`按钮添加一个新的项目。

   ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/2%20%2Bproject.png)

3. 填写下列表单并点击`submit`按钮发送请求。

   ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/3%20new-project.png)

4. 成功后，底部会显示通知。

   ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/3.1%20pj-created.png)

### II. 同步一张表
1. 在顶部菜单栏点击`Tables`，然后点击`+ Sync`按钮加载hive表元数据。

   ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/4%20%2Btable.png)

2. 输入表名并点击`Sync`按钮发送请求。

   ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/5%20hive-table.png)

### III. 新建一个cube
首先，在顶部菜单栏点击`Cubes`。然后点击`+Cube`按钮进入cube designer页面。

![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/6%20%2Bcube.png)

**步骤1. Cube信息**

填写cube基本信息。点击`Next`进入下一步。

你可以使用字母、数字和“_”来为你的cube命名（注意名字中不能使用空格）。

![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/7%20cube-info.png)

**步骤2. Dimensions**

1. 建立fact表。

    ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/8%20dim-factable.png)

2. 点击`+Dimension`按钮添加一个新的dimension。

    ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/8%20dim-%2Bdim.png)

3. 可以选择不同类型的dimensions加入一个cube。我们在这里列出其中一部分供你参考。

    * 从fact表获取dimensions。
          ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/8%20dim-typeA.png)

    * 从look up表获取dimensions。
          ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/8%20dim-typeB-1.png)

          ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/8%20dim-typeB-2.png)     
   
    * 从有分级结构的look up表获取dimensions。
          ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/8%20dim-typeC.png)

    * 从有衍生dimensions的look up表获取dimensions。
          ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/8%20dim-typeD.png)

4. 用户可以在保存dimension后进行编辑。
   ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/8%20dim-edit.png)

**步骤3. Measures**

1. 点击`+Measure`按钮添加一个新的measure。
   ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/9%20meas-%2Bmeas.png)

2. 根据它的表达式共有5种不同类型的measure：`SUM`、`MAX`、`MIN`、`COUNT`和`COUNT_DISTINCT`。请谨慎选择返回类型，它与`COUNT(DISTINCT)`的误差率相关。
   * SUM

     ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/9%20meas-sum.png)

   * MIN

     ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/9%20meas-min.png)

   * MAX

     ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/9%20meas-max.png)

   * COUNT

     ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/9%20meas-count.png)

   * DISTINCT_COUNT

     ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/9%20meas-distinct.png)

**步骤4. 过滤器**

这一步骤是可选的。你可以使用`SQL`格式添加一些条件过滤器。

![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/10%20filter.png)

**Step 5. Refresh Setting步骤5. 更新设置**

这一步骤是为创建incremental cube而设计的。

![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/11%20refresh-setting1.png)

选择分区类型、分区列和开始日期。

![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/11%20refresh-setting2.png)

**步骤6. 高级设置**

![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/12%20advanced.png)

**步骤7. 概览 & 保存**

你可以概览你的cube并返回之前的步骤进行修改。点击`Save`按钮完成cube创建。

![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/tutorial/13%20overview.png)