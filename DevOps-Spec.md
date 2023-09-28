# 开发规范

### 开发协作流程
1. 整体使用[Git Flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)开发模式

2. 为简化开发流程，各开发人员直接在主仓库创建分支进行开发，并直接push到对应分支（不用fork）
<img width="1046" alt="截屏2023-09-28 02 25 53" src="https://github.com/zachary-zhuangli/PolyU-COMP5424-GroupA/assets/8315928/01311098-ae2d-4f6f-a9f0-75b46ef1711e">

3. 某一功能开发验证完成后，通过Pull Request（后面简称`PR`）将对应分支请求合并到`dev`分支
<img width="1405" alt="截屏2023-09-28 02 43 59" src="https://github.com/zachary-zhuangli/PolyU-COMP5424-GroupA/assets/8315928/ec0480a1-652a-40a2-950e-1626a44a7799">

4. 对于每一个PR，需要至少一位其他开发者进行code review（后面简称`CR`）之后才能合入，以确保代码质量
<img width="1055" alt="截屏2023-09-28 03 11 19" src="https://github.com/zachary-zhuangli/PolyU-COMP5424-GroupA/assets/8315928/365b89a6-d18b-465b-ac2a-9bb94b8ff735">
<img width="1483" alt="截屏2023-09-28 03 16 19" src="https://github.com/zachary-zhuangli/PolyU-COMP5424-GroupA/assets/8315928/a9358d2d-ca65-4ad0-9874-82e56781b573">

5. CR完成后，由最终检视人合入对应PR
<img width="1054" alt="截屏2023-09-28 03 24 01" src="https://github.com/zachary-zhuangli/PolyU-COMP5424-GroupA/assets/8315928/445dda7f-971a-4a39-893c-e1566e9e3439">

6. 经过不断迭代，当达成某里程碑并测试稳定后，由代码库的owner将`dev`分支通过PR的形式合入到`master`，并打`tag`，标识为正式版本。

### Git操作规范
1. 分支命名规范
    * `feature_xxx`: xxx特性分支
    * `dev_{name}`: 个人分支，只用于个人开发，其他人禁止使用
    * `bugfix_xxx`: 修复xxx bug的分支
    * `hotfix_xxx`: 紧急修复问题分支（用于快速合并到主干分支）
2. [commit message规范](https://www.ruanyifeng.com/blog/2016/01/commit_message_change_log.html)

<br/>

# 调试 & 发布环境
### 调试方式
* `Meta Quest2 cable link`（有限的VR设备提供给对实机测试有强依赖的开发者）
* `HDM Mock`（对于非强依赖VR设备的功能开发，使用mock甚至传统3D游戏的方式进行测试）

### 发布运行方式
`Meta Quest2 Standalone`（充分解除用户物理移动空间的束缚）

<br/>

# 其它
### 基于Mac的开发流程
1. 除了VR实机调试难以完成，正常功能的开发、设计均不受影响
2. 本地开发完成后，提交到git仓库，到实验室`pull`最新的代码后进行VR实机调试

### Unity Editor版本管理
若无必要，不修改项目中设置的Unity版本。

本地开发可使用不同版本的Unity Editor进行开发。