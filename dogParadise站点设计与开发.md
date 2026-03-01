### 技术栈：vue+小程序+java

前端：vue3
后端：java springboot


### 整体流程：

需求->原型页面->正式页面->后端开发->测试->上线


| 需求环节 | cursor开发量 | 人工开发量 | 说明                                              | 输出               |
| ---- | --------- | ----- | ----------------------------------------------- | ---------------- |
| 需求   | 50%       | 50%   | 通用需求，大部分由cursor完成，我提出一个想法                       | 前端、后端简要需求功能      |
| 原型页面 | 100%      | 0%    | 全部AI生成                                          | 原型界面             |
| 正式页面 | 100%      | 0%    | 生成正式界面和接口文档，这一步非常重要，如果做不好，可能后面前后端对接的时候将会是灾难     | 前端界面（可直接使用）、接口文档 |
| 后端开发 | 90%       | 10%   | 人工两部分：1.项目分层结构 ；2. 固定的数据表设计和初始化；3. 拦截器、日志类、权限验证 | 服务               |
| 测试   | 80%       | 20%   | AI做单元测试，人工做联调测试                                 |                  |



### 一、开发模式
#### 前后端集中开发
**优点**：
**缺点**：
#### 前后端分离开发
**优点**：
**缺点**：

### 二、项目初始化

先用springboot.io初始化一个空项目，手动建好代码分层结构，比如：controller->service->mapper

或者通过cursor plan模式直接生成。
### 三、前后端协作流程

#### Cursor rules
第一，通用规则：设置成 Always，所有聊天窗口必须遵守
第二，语言规则：基于文件后缀，设置你所使用语言的编码规范和最佳实践。
第三，文档规则：生成文档的规范
第四，Git 规则：生成规范的提交记录

<img width="1020" height="363" alt="image" src="https://github.com/user-attachments/assets/f79e848b-7a8a-4e8a-a9db-45b853429537" />

**项目rules**
<img width="1322" height="608" alt="image" src="https://github.com/user-attachments/assets/6708c3b6-9a0e-4a73-9f0d-4b7e3e3e6aff" />

准备好两份rules：
一个rules是描述java编程规范和分层结构。
一个rules是代码方法的索引，让cursor在生成代码的时候优先找已存在的方法，提高代码复用度。

> github上比较好的cursor rules实践： https://github.com/flyeric0212/cursor-rules

先用springboot.io初始化一个空项目，手动建好代码分层结构，比如：controller->service->mapper

或者通过cursor plan模式直接生成。

### 四、文档阶段

API接口文档，定义统一的返回值格式。

接口文档非常重要，接口文档越早弄越好，如果没有接口文档，后面的前后端将是灾难。在生成页面的时候，就要同时生成接口文档，可以配置一下rules来帮助自动生成，可以设置成always
```
## API文档规范

### 文档同步要求
**当生成或修改API接口时，一下内容变更必须同步更新API文档：**
- 入参结构变更
- 返回参数变更
- URL地址变更
- 请求方式变更
  
### 文档格式标准

#### 基本信息
markdown

## 接口名称
**接口名称：** 简短描述接口功能
**功能描述：** /api/endpoint
**请求方式：** GET/POST

#### 功能说明

### 功能说明


```

参数说明和功能描述最重要
### 五、前端开发

cursor生成原型界面、正式页面，及接口文档

### 六、后端开发
<img width="877" height="810" alt="image" src="https://github.com/user-attachments/assets/422a7778-9ad3-4d38-91a5-abd70d10b44c" />
cursor重点生成service层。


<img width="824" height="1248" alt="image" src="https://github.com/user-attachments/assets/83285f98-50d6-4403-9151-a8f65b88f12f" />


### 数据库初始化
直接执行cursor生成的001_init_schema.sql脚本（前提条件：本地已经安装了数据库，如MySQL。Spring的配置中配置了datasource信息）
<img width="865" height="595" alt="image" src="https://github.com/user-attachments/assets/b2bebb32-432e-4deb-b0cc-0139a1fc4bec" />

#### 生成Mapper
根据表结构生成mapper，mapper一般是通用的，可以用下面的提示词生成

```
请读取tables.md sql语句，为每个表生成独立entity、mapper接口以及对应的xml文件，要求包含通用的增加、修改、查询、删除方法，详细如下：
- 单个增加
- 批量增加
- 根据id更新
- 通用查询，以entity为condition
- 根据id查询
- 根据ids查询
- 根据id删除（标记删除）
- 根据ids删除（标记删除）
```
根据rules和这个提示词生成mapper后，算是完成了底层的通用性结构

#### 根据接口文档生成controller层和service层


**任务细分的工具**: 
- 神奇的rules
- MCP工具，shrimp-task-manager：https://mcp.so/server/mcp-shrimp-task-manager/cjo4m06

先用plan模式进行分析，然后再用执行模式来执行代码生成



<img width="847" height="1206" alt="image" src="https://github.com/user-attachments/assets/dd44874b-9bb8-45e5-a735-92069dcba473" />


测试问题：
<img width="816" height="778" alt="image" src="https://github.com/user-attachments/assets/48269ee8-9eeb-409b-99f8-ab6dd127d795" />
修复：
<img width="857" height="886" alt="image" src="https://github.com/user-attachments/assets/88499b80-4ea1-4d4c-8b65-8d05ee31b915" />







