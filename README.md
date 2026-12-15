# 基于SpringBoot+Vue的企业仓储管理系统

**项目编号** `A-062`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-062，基于SpringBoot+Vue的企业仓储管理系统」。具体材料以回复为准。

## 项目简介

本系统是一套面向中小企业的仓储管理系统，采用前后端分离架构，后端使用Spring Boot + MyBatis，前端使用Vue3 + Element Plus，数据库使用MySQL。系统实现库存信息实时监控、出入库流程数字化、货物信息精准管理等功能，简化仓储管理操作流程，提升仓储数据的准确性和管理效率。

#### 适用角色

- 新增角色（角色名称、角色标识、描述）。
- 系统首页根据用户角色自动展示不同的仪表盘界面，三种角色的首页各有侧重，满足不同岗位的数据需求。
- 菜单数据通过 getMenuTree 接口加载，加载后过滤掉"菜单管理"节点。
- **回显已分配菜单**　获取角色已有的菜单ID列表，通过 setCheckedKeys 设置选中状态。
- 这种设计使得不同角色的用户在登录后能够立即看到与其职责最相关的数据信息，提升了系统的易用性。

#### 核心功能

**用户管理**

- 新增用户（用户名、密码、真实姓名、手机号、邮箱、头像、角色分配）。
- **搜索条件**　用户名、手机号、状态。

**菜单管理（隐藏，仅超级管理员可见）**

新增菜单（菜单名称、路由地址、组件路径、图标、排序、类型：目录/菜单/按钮）。菜单根据角色权限动态获取。在角色分配菜单时隐藏"菜单管理"选项。

新增仓库（仓库名称、仓库编码、仓库地址、仓库面积、负责人、联系电话、状态、仓库图片、备注）。

新增分类（分类名称、父级分类、排序、备注）。

**货物管理**

- 新增货物（货物名称、货物编码、分类、规格型号、单位、单价、货物图片、备注）。
- **搜索条件**　货物名称、货物编码、分类。

**供应商管理**

- 新增供应商（供应商名称、联系人、联系电话、邮箱、地址、备注）。
- **搜索条件**　供应商名称、联系人。

**入库管理**

- 新增入库单（入库单号自动生成、仓库、供应商、货物、数量、入库时间、经办人、备注）。
- 入库审核（审核通过后自动增加库存）。
- **搜索条件**　入库单号、仓库、供应商、状态。

**出库管理**

- 新增出库单（出库单号自动生成、仓库、客户、货物、数量、出库时间、经办人、备注）。
- 出库审核（审核通过后自动减少库存，库存不足时提示）。
- **搜索条件**　出库单号、仓库、客户、状态。

库存预警（低于安全库存提示）。

**数据统计模块（首页仪表盘）**

各仓库库存占比 - 饼图/环形图展示各仓库库存占比。货物分类库存统计 - 柱状图展示各分类货物库存数量。近期入库/出库记录 - 最近的入库出库记录列表。供应商供货排名 - 柱状图展示供应商供货量TOP10。

**个人信息管理**

修改个人信息（真实姓名、手机号、邮箱）。上传头像（上传后右上角同步显示）。

**登录注册**

用户注册（用户名、密码、确认密码）。登录页面需要专业商业化设计，符合仓储管理主题。

#### 业务流程与规则

**业务流程**

- **用户名唯一性校验**　根据用户输入的用户名，查询数据库中是否已存在同名用户。
- **返回用户信息与菜单树**　控制器层在登录成功后，额外查询该角色对应的菜单权限树，组装为统一数据结构返回给前端。

- **前端根据入库单状态动态控制操作按钮的显示**　待审核状态显示编辑、删除、通过、驳回按钮。已审核或已驳回状态仅显示查看按钮。

- **前端根据状态条件性渲染操作按钮**　待处理状态显示完整操作组（编辑、删除、通过、驳回），其他状态仅显示查看按钮。

该方法在编辑或删除带有图片的仓库、商品、用户头像等数据时被调用，确保旧文件不会遗留在服务器上占用存储空间。

## 界面截图

[![演示视频 00:09](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-062/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-062/01.jpg)
[![演示视频 00:37](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-062/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-062/02.jpg)

[![系统管理泳道图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-062/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-062/03.jpg)
[![仓库管理泳道图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-062/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-062/04.jpg)

[![数据看板泳道图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-062/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-062/05.jpg)
[![个人中心泳道图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-062/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-062/06.jpg)

[![个人中心泳道图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-062/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-062/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-062/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-062/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-062/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-062/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-062/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-062/10.jpg)

图片来自项目原始截图、演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-062」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
