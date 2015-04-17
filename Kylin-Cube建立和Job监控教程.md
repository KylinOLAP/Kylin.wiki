### Cube建立
首先，确认你拥有你想要建立的cube的权限。

1. 在`Cubes`页面中，点击cube栏右侧的`Action`下拉按钮并选择`Build`操作。

   ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/cube_build_job_monitor/1%20action-build.png)

2. 选择后会出现一个弹出窗口。

   ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/cube_build_job_monitor/2%20pop-up.png)

3. 点击`END DATE`输入框选择建立这个增量cube的结束日期。

   ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/cube_build_job_monitor/3%20end-date.png)

4. 点击`Submit`提交请求。

   ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/cube_build_job_monitor/4%20submit.png)

   ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/cube_build_job_monitor/4.1%20success.png)

   提交请求成功后，你将会看到`Jobs`页面新建了job。

   ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/cube_build_job_monitor/5%20jobs-page.png)

5. 如要放弃这个job，点击`Discard`按钮。

   ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/cube_build_job_monitor/6%20discard.png)

### Job监控
在`Jobs`页面，点击job详情按钮查看显示于右侧的详细信息。

![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/cube_build_job_monitor/7%20job-steps.png)

job详细信息为跟踪一个job提供了它的每一步记录。你可以将光标停放在一个步骤状态图标上查看基本状态和信息。

![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/cube_build_job_monitor/8%20hover-step.png)

点击每个步骤显示的图标按钮查看详
情：`Parameters`、`Log`、`MRJob`、`EagleMonitoring`。

* Parameters

   ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/cube_build_job_monitor/9%20parameters.png)

   ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/cube_build_job_monitor/9%20parameters-d.png)

* Log
        
   ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/cube_build_job_monitor/9%20log.png)

   ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/cube_build_job_monitor/9%20log-d.png)

* MRJob(MapReduce Job)

   ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/cube_build_job_monitor/9%20mrjob.png)

   ![](https://github.com/KylinOLAP/kylinolap.github.io/blob/master/docs/cube_build_job_monitor/9%20mrjob-d.png)