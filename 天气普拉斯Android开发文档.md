## 项目中引用的第三方

- pod 'Masonry
- pod 'DateTools
- pod 'HeWeatherSDK
- pod 'ReactiveObjC
- pod 'YYText
- pod 'YYCache
- pod 'FDFullscreenPopGesture
- pod 'QMUIKit
- pod 'CocoaLumberjack
- pod 'AMapLocation
- pod 'MJRefresh'

## 项目结构说明

| 文件夹           | 对应内容                                  |
| ---------------- | ----------------------------------------- |
| Supporting Files | 存放一些工程需要的资源配置                |
| Define           | 存放pch文件和一些工程需要的宏定义、头文件 |
| Helpers          | 存放一些工具类                            |
| Category         | 存放一些工程需要的分类                    |
| Base             | 存放一些工程需要的基类                    |
| Modules          | 存放Controller-Model-View                 |
| AppDelegate      | 存放AppDelegate                           |

## 工程运行

1.下载项目，将cocoapod更新到最新版本，cd到项目目录执行 pod install，打开HeFengWeather.xcworkspace

2.本项目使用高德定位sdk和、和风天气sdk，需要用户自己注册相应的key并进行替换，否则不能成功运行.对应的宏定义key如下所示

- 包含对应key的宏定义在Define->CommonMacros文件中

| key     | 高德定位            | 和风天气                 |
| ------- | ------------------- | ------------------------ |
| appkey  | KAMapLocationAPPKey | HeWeatherSDK_USERKey     |
| userkey | -                   | HeWeatherSDK_USERNameKey |

## 自定义项
> 不替换则使用默认图片、LOGO等

### 更欢首界面背景图片

- 更换Assets.xcassets中weatherStatebg文件加下的图片
- 图片命名规则xxx100d xxx100n 
- 其中xxx为前缀，替换代码HeFengBgImageFormatString 宏定义 
- 100为和风天气代码 
- n为夜晚 d为白天

### 更换天气图标图片

- 更换Assets.xcassets中weatherStatebg文件加下的图片
- 图片命名规则xxx100d xxx100n 
- 其中xxx为前缀 替换代码HeFengWeatherImageFormatString 宏定义 
- 100为和风天气代码 
- n为夜晚 d为白天

### 更换APP LOGO

- 更换Assets.xcassets中homeImage文件夹下hefeng_about图片

### 更换APP ICON

- 更换Assets.xcassets中AppIcon
