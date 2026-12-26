# 应用开发

- [应用开发导读](application-dev-guide.md)
- 了解ArkUI-X
  - [了解ArkUI-X开源项目](../ArkUI-X-Overview-zh.md)
  - [术语](../glossary.md)
  - [版本说明](../release-notes/README.md)

## 快速开始

### 快速入门

- [开发准备](quick-start/start-overview.md)
- [ArkUI-X之初体验](quick-start/start-with-deveco-studio.md)
- [编写第一个ArkUI-X应用](quick-start/start-with-ets-stage.md)

### 开发基础知识

- [应用工程结构介绍](quick-start/package-structure-guide.md)
- [ArkUI-X SDK目录结构介绍](quick-start/sdk-structure-guide.md)
- [资源分类与访问](quick-start/resource-categories-and-access.md)
- Ability开发说明
  - [Android平台](quick-start/start-with-ability-on-android.md)
  - [iOS平台](quick-start/start-with-ability-on-ios.md)
- 跨语言调用说明
  - [平台桥接(@arkui-x.bridge)](quick-start/platform-bridge-introduction.md)
  - [FFI能力(Node-API)](quick-start/ffi-napi-introduction.md)
- 平台差异化
  - [运行态差异化(@ohos.deviceInfo)](quick-start/platform-different-introduction.md)
- [动态化介绍](quick-start/dynamic-introduction.md)

## 开发指南

### UI开发指南

- 状态管理<!--arkts-state-management-->
  - 自定义组件<!--arkts-custom-components-->
    - [自定义组件成员属性访问限定符使用限制](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/state-management/arkts-custom-components-access-restrictions.md)
  - 组件扩展<!--arkts-extend-components-->
    - [\@Styles装饰器：定义组件重用样式](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/state-management/arkts-style.md)
    - [\@Extend装饰器：定义扩展组件样式](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/state-management/arkts-extend.md)
  - [@Require装饰器：校验构造传参](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/state-management/arkts-require.md)
  - [@Reusable装饰器：V1组件复用](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/state-management/arkts-reusable.md)
  - 语法糖<!--arkts-state-management-syntactic-sugar-->
    - [$$语法：系统组件双向同步](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/state-management/arkts-two-way-sync.md)
    - [!!语法：双向绑定](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/state-management/arkts-new-binding.md)
  - 状态管理V1-V2迁移指导<!--arkts-v1-v2-guide-->
    - 状态管理V1向V2迁移场景<!--arkts-state-management-v1-v2-migration-guide-->
      - [循环渲染迁移](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/state-management/arkts-v1-v2-migration-rendering-control-repeat.md)
- 渲染控制<!--arkts-rendering-control-->
  - [渲染控制概述](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/rendering-control/arkts-rendering-control-overview.md)
  - [if/else：条件渲染](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/rendering-control/arkts-rendering-control-ifelse.md)
  - [ForEach：循环渲染](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/rendering-control/arkts-rendering-control-foreach.md)
  - [LazyForEach：数据懒加载](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/rendering-control/arkts-rendering-control-lazyforeach.md)
  - [Repeat：可复用的循环渲染](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/rendering-control/arkts-new-rendering-control-repeat.md)
  - [ContentSlot：混合开发](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/rendering-control/arkts-rendering-control-contentslot.md)
- 使用自定义能力<!--arkts-user-defined-capabilities-->
  - [自定义能力概述](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/arkts-user-defined.md)
  - 自定义节点<!--arkts-nodes-->
    - [自定义节点概述](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/arkts-user-defined-node.md)
    - [自定义占位节点](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/arkts-user-defined-place-holder.md)
    - [自定义组件节点 (FrameNode)](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/arkts-user-defined-arktsNode-frameNode.md)
    - [自定义渲染节点 (RenderNode)](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/arkts-user-defined-arktsNode-renderNode.md)
    - [自定义声明式节点 (BuilderNode)](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/arkts-user-defined-arktsNode-builderNode.md)
  - 自定义绘制<!--arkts-draw-->
    - [自定义绘制修改器 (DrawModifier)](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/arkts-user-defined-extension-drawModifier.md)
    - [自定义绘制](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/arkts-user-defined-draw.md)
  - Modifier机制<!--arkts-modifier-->
    - [自定义扩展概述](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/arkts-user-defined-modifier.md)
    - [属性修改器 (AttributeModifier)](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/arkts-user-defined-extension-attributeModifier.md)
    - [属性更新器 (AttributeUpdater)](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/arkts-user-defined-extension-attributeUpdater.md)

### Android平台开发

- [将ArkUI-X添加到现有Android应用](./tutorial/how-to-integrate-arkui-into-android.md)
- [Node-API开发指南](./tutorial/how-to-use-napi-on-android.md)
- [平台接口扩展指南](./tutorial/how-to-explore-native-interface-on-android.md)
- [平台桥接开发指南](./tutorial/how-to-use-bridge-on-android.md)
- [Library库开发指南](./tutorial/how-to-use-library-on-android.md)
- [动态化开发指南](./tutorial/how-to-use-dynamic-on-android.md)
- [Plugin生命周期开发指南](./tutorial/how-to-use-arkui-x-plugin-on-android.md)
- [联动编译开发指南](./tutorial/how-to-linkage-compilation-on-android.md)
- [Fragment跨平台开发指南](./tutorial/how-to-use-fragment-on-android.md)
- [ArkUI-X框架LogInterface使用指南](./tutorial/how-to-use-arkui-x-loginterface-on-android.md)
- [预加载应用特性abc开发指南](./tutorial/how-to-use-preloadEtsModule-on-android.md)
- [平台视图开发指南](./tutorial/how-to-use-platformview-on-android.md)
- [以Hap为主体的共享逻辑包开发指南](./tutorial/how-to-decoupled-UI-and-Logic-on-android.md)
- [Android原生页面与跨平台页面跳转开发指南](./tutorial/how-to-use-arkuix-on-nativePageLaunch-Android.md)
- [hwSymbol文件按需加载开发指导](./tutorial/how-to-use-symbol-subset.md)
- [特性级跨平台场景，退出跨平台页面，主动释放ArkTS运行时占用开发指导](./tutorial/how-to-use-destroyVm-on-android.md)
- [跨平台方舟Debug应用堆栈查看开发指导](./tutorial/how-to-debug-arkui-x-application.md)

### iOS平台开发

- [将ArkUI-X添加到现有iOS应用](./tutorial/how-to-integrate-arkui-into-ios.md)
- [Node-API开发指南](./tutorial/how-to-use-napi-on-ios.md)
- [平台接口扩展指南](./tutorial/how-to-explore-native-interface-on-ios.md)
- [平台桥接开发指南](./tutorial/how-to-use-bridge-on-ios.md)
- [Library库开发指南](./tutorial/how-to-use-library-on-ios.md)
- [动态化开发指南](./tutorial/how-to-use-dynamic-on-ios.md)
- [Plugin生命周期开发指南](./tutorial/how-to-use-arkui-x-plugin-on-ios.md)
- [联动编译开发指南](./tutorial/how-to-linkage-compilation-on-ios.md)
- [ArkUI-X框架LogInterface使用指南](./tutorial/how-to-use-arkui-x-loginterface-on-ios.md)
- [预加载应用特性abc开发指南](./tutorial/how-to-use-preloadEtsModule-on-ios.md)
- [平台视图开发指南](./tutorial/how-to-use-platformview-on-ios.md)
- [iOS跨平台页面实现手势返回指南](./quick-start/ios-slip-left-back.md)
- [以Hap为主体的共享逻辑包开发指南](./tutorial/how-to-decoupled-UI-and-Logic-on-ios.md)
- [iOS原生页面与跨平台页面跳转开发指南](./tutorial/how-to-use-arkuix-on-nativePageLaunch-iOS.md)
- [hwSymbol文件按需加载开发指导](./tutorial/how-to-use-symbol-subset.md)
- [特性级跨平台场景，退出跨平台页面，主动释放ArkTS运行时占用开发指导](./tutorial/how-to-use-destroyVm-on-ios.md)
- [跨平台方舟Debug应用堆栈查看开发指导](./tutorial/how-to-debug-arkui-x-application.md)

### 应用改造

- [应用改造指南](./tutorial/how-to-use-arkuix-on-applicationRetrofit.md)
- [跨平台Bridge最佳实践](./tutorial/how-to-use-bridge-on-applicationRetrofit.md)
- [跨平台应用开发工程模块设计](./tutorial/how-to-design-arkui-x-app-development-engineering-module.md)
- [跨平台工程文件引用和三方库依赖隔离指南](./tutorial/how-to-achieve-file-and-dependency-isolation.md)
- [cacheDownload图片加载HTTPS安全证书配置指导](./tutorial/how-to-configure-https-cert-for-image-download.md)

### 开发工具

- [ArkUI-X SDK](tools/how-to-use-arkui-x-sdk.md)
- [DevEco Studio](tools/how-to-use-deveco-studio.md)
- [ACE Tools](tools/how-to-use-ace-tools.md)
- [ACE Tools三方件](tools/how-to-use-ace-tools-third-party.md)

### 测试

- [单元/UI测试](./test/arkxtest.md)
- [Appium](./test/how-to-use-appium.md)

### 常见问题

- [跨平台框架规格说明](./tutorial/specification/framework-specification.md)
- [FAQ](./tutorial/faq/README.md)
- UI开发常见问题<!--ui-development-faq-->
  - [命令式节点常见问题](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/arkts-arkui-frameNode-faq.md)
  - [动态属性设置常见问题](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/arkts-attribute-modifier-faq.md)
  - [自定义节点常见问题](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/arkts-user-defined-node-faq.md)

## API参考

- [ArkTS API参考](reference/arkts-apis/README.md)
- [ArkUI API参考](reference/arkui-ts/README.md)
- [子系统 API参考](reference/apis/README.md)
- 接口参考
  - [ArkUI-X Native API](reference/native-apis/README.md)
  - [Native API标准库](./reference/native-lib/third_party_napi/napi.md)
- 平台集成
  - [Android](reference/arkui-for-android/README.md)
  - [iOS](reference/arkui-for-ios/README.md)

## 最佳实践

- [ArkUI-X落地运动健康](./tutorial/how-to-use-arkuix-on-huaweiHealth.md)

## 示例教程

- [示例代码](https://gitcode.com/arkui-x/samples)
