# 基于SpringBoot+Vue的游戏交易平台

**项目编号** `A-172`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-172，基于SpringBoot+Vue的游戏交易平台」。具体材料以回复为准。

## 项目简介

本项目是一个基于Spring Boot + MyBatis + Vue3 + Element Plus的游戏交易平台，支持游戏虚拟物品/账号/道具的发布、浏览、交易、评价等全流程管理。系统分为前台用户端和后台管理端。

为管理员提供订单、商品、仪表盘、角色、用户、Game等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员(admin)**　系统最高权限，管理所有模块。
- **普通用户(user)**　可发布商品、购买商品、参与交易。

#### 核心功能

**用户注册**

- **注册信息**　用户名、密码、确认密码、手机号、邮箱。
- 注册成功自动分配普通用户角色。

**个人信息管理**

修改个人信息（昵称、手机号、邮箱、个人简介）。上传/更换头像（头像同步显示在右上角）。

管理员可管理角色、分配菜单权限。

**商品发布**

- **发布信息**　商品名称、商品分类（游戏账号/游戏道具/游戏币/CDK）、所属游戏、商品描述、商品图片（图片上传）、价格、库存数量。
- 普通用户和管理员均可发布。

**商品浏览**

商品列表（支持分页、搜索、筛选）。按分类筛选、按游戏筛选、按价格区间筛选。前台展示已审核通过的商品。

- **订单信息**　订单编号、商品信息、买家信息、卖家信息、订单金额、订单状态、创建时间。

处理纠纷（支持买家/支持卖家/协商解决）。

**信用评分**

- 交易完成后自动调整信用分。
- 管理员可手动调整用户信用分。
- **信用等级**　优秀(90-100)、良好(70-89)、一般(50-69)、较差(0-49)。

交易完成后买家可评价（评分1-5星 + 文字评价）。

交易进行中资金托管（冻结金额）。

按类型筛选（充值/消费/收入/退款）。

- **游戏信息**　游戏名称、游戏图标（图片上传）、游戏分类、游戏描述、状态。

订单数量及状态分布柱状图。

**菜单管理**

- **菜单信息**　菜单名称、路由路径、组件路径、图标、排序、父级菜单、状态。
- 在菜单管理和分配菜单中隐藏"菜单管理"选项。

- **展示列**　订单ID(关联trade_order.id) / 评价人ID(关联sys_user.id) / 被评价人ID(关联sys_user.id) / 评分(1-5) / 评价内容 / 创建时间。
- **展示列**　订单编号 / 商品ID(关联product.id) / 商品标题(冗余) / 商品图片(冗余) / 买家ID(关联sys_user.id) / 卖家ID(关联sys_user.id) / 交易金额 / 购买数量。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-172/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-172/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-172/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-172/02.jpg)

[![演示视频 00:23](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-172/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-172/03.jpg)
[![演示视频 01:17](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-172/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-172/04.jpg)

[![演示视频 01:35](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-172/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-172/05.jpg)
[![演示视频 01:53](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-172/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-172/06.jpg)

[![演示视频 02:29](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-172/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-172/07.jpg)
[![订单状态流转图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-172/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-172/08.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-172」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
