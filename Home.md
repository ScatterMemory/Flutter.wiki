Welcome to the Flutter wiki!
# 红柚阅读

[![Travis](https://img.shields.io/badge/language-Kotlin-green.svg)]()
[![Travis](https://img.shields.io/badge/language-Java-yellow.svg)]()

## 编译环境
java环境 - java8

android Mini - 26

android target - 29

kotlin_version - 1.3.50

gradle - gradle 3.5.0

IDE - Android Studio 3.5


## 项目结构 

### 项目结构依赖图
![项目结构图](./images/image3.jpg)

#### 结构说明：

主要拆分为三大模块

- Lib开头的Moudle：基础库类模块。

> LibLog为日志打印工具，为各个模块提供统一日志打印服务，可通过配置开关在debug时开启，release时关闭。

> LibBaseMVVM为MVVM架构基础类封装库，集成网络请求底层封装，view等基类封装。

> LibCommon为整个项目通用模块，包含网络请求上层基础封装，通用控件widget封装，通用工具类封装，activity路由配置集成等通用代码类。

- AppMoudle：项目主启动模块，用于配置要加载的模块。

- Feature开头Moudle：具体业务层模块。

eg.

> Feature_Base为业务层基础模块，提供业务层通用配置，参数等数据封装

> Feature_Main为首页MainActivity所在的模块

> Feature_Login为登录模块

etc

各个模块通过路由Arouter实现跳转链接，方便直接通过URL访问各个模块，并为热更新实现
做初步配置。

### 项目架构图
![项目架构图](./images/img2.jpg)

## 架构说明：

采用MVVM模式

数据层分为网络和本地数据，网络数据通过Retrofit请求，通过Gson转换成对应的model，
本地数据则用[MMKV](https://github.com/Tencent/MMKV/wiki/android_benchmark_cn),
替代SharedPreferences，提高小数据存贮性能;大数据存储则计划使用[Room](https://stackoverflow.com/questions/50650077/sqlite-database-vs-room-persistence-library)
(暂未引入)替代Sqlite



## 关键依赖

Databinding双向绑定

Arouter 路由

Dagger 依赖注入

Rxjava 

Retrofit 网络请求库

Glide 图片加载库


## 后续工作

- 引入ROOM替代Sqlite

- 针对module热更新

- lottie动画库引入

- Dagger2替换成Koin

- ~~RxJava用kotlin协程替代~~

- Paging引入，提供更流畅的上下拉体验
# 红柚阅读

[![Travis](https://img.shields.io/badge/language-Kotlin-green.svg)]()
[![Travis](https://img.shields.io/badge/language-Java-yellow.svg)]()

## 编译环境
java环境 - java8

android Mini - 26

android target - 29

kotlin_version - 1.3.50

gradle - gradle 3.5.0

IDE - Android Studio 3.5


## 项目结构 

### 项目结构依赖图
![项目结构图](./images/image3.jpg)

#### 结构说明：

主要拆分为三大模块

- Lib开头的Moudle：基础库类模块。

> LibLog为日志打印工具，为各个模块提供统一日志打印服务，可通过配置开关在debug时开启，release时关闭。

> LibBaseMVVM为MVVM架构基础类封装库，集成网络请求底层封装，view等基类封装。

> LibCommon为整个项目通用模块，包含网络请求上层基础封装，通用控件widget封装，通用工具类封装，activity路由配置集成等通用代码类。

- AppMoudle：项目主启动模块，用于配置要加载的模块。

- Feature开头Moudle：具体业务层模块。

eg.

> Feature_Base为业务层基础模块，提供业务层通用配置，参数等数据封装

> Feature_Main为首页MainActivity所在的模块

> Feature_Login为登录模块

etc

各个模块通过路由Arouter实现跳转链接，方便直接通过URL访问各个模块，并为热更新实现
做初步配置。

### 项目架构图
![项目架构图](./images/img2.jpg)

## 架构说明：

采用MVVM模式

数据层分为网络和本地数据，网络数据通过Retrofit请求，通过Gson转换成对应的model，
本地数据则用[MMKV](https://github.com/Tencent/MMKV/wiki/android_benchmark_cn),
替代SharedPreferences，提高小数据存贮性能;大数据存储则计划使用[Room](https://stackoverflow.com/questions/50650077/sqlite-database-vs-room-persistence-library)
(暂未引入)替代Sqlite



## 关键依赖

Databinding双向绑定

Arouter 路由

Dagger 依赖注入

Rxjava 

Retrofit 网络请求库

Glide 图片加载库


## 后续工作

- 引入ROOM替代Sqlite

- 针对module热更新

- lottie动画库引入

- Dagger2替换成Koin

- ~~RxJava用kotlin协程替代~~

- Paging引入，提供更流畅的上下拉体验
