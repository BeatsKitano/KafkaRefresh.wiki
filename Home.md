
[![GitHub license](https://img.shields.io/github/license/xorshine/KafkaRefresh.svg)](https://github.com/xorshine/KafkaRefresh/blob/master/LICENSE)
[![CocoaPods Compatible](https://img.shields.io/cocoapods/v/KafkaRefresh.svg)](https://img.shields.io/cocoapods/v/KafkaRefresh.svg)
![cocoapods](https://img.shields.io/cocoapods/v/{KafkaRefresh}.svg?style=flat) 
![platform](https://img.shields.io/badge/platform-ios-lightgrey.svg)
![language](https://img.shields.io/badge/language-objc-orange.svg) 
[![Email](https://img.shields.io/badge/e--mail-xorshine%40icloud.com-blue.svg)](mailto:xorshine@icloud.com)

### 特点
<table>
<tr align="center" height="60px"> 
  <td width="30%"><strong>特点</strong></td>
  <td width="70%"><strong>描述</strong></td> 
</tr>
<tr align="center" height="60px"> 
  <td><strong>支持多样式选择与自定义</strong></td>
  <td align="left">KafkaRefresh内置多种刷新样式，且可对样式进行自定义。扩展接口可让开发者集成更多丰富的UI效果。</td> 
</tr>
<tr align="center" height="60px"> 
  <td><strong>非刷新状态自动隐藏</strong></td>
  <td align="left">能避免开发者手动调整contentInset后刷新控件的出现而影响视觉体验；最常见的情况时，不存在数据时，底部的刷新的控件未隐藏，使用KafkaRefresh能避免该问题。</td> 
</tr>
<tr align="center" height="60px"> 
  <td><strong>刷新结束时滑动抗抖动</strong></td>
  <td align="left">当控件结束刷新，UIScrollView如果处于滑动状态，KafkaRefresh将根据刷新控件此时是否显示控制UIScrollView的contntOffset</td> 
</tr>
<tr align="center" height="60px"> 
  <td><strong>支持抗内容偏移的滚动刷新</strong></td>
  <td align="left">当用户滑动列表时，KafkaRefresh不会擅自调整列表的cntentOffset，KafkaRefresh不管处于何种刷新状态，都不会过多的调整列表位置。因此，您的列表集成KafkaRefresh后，滑动依旧是预期效果</td> 
</tr>
<tr align="center" height="60px"> 
  <td><strong>支持设置触发刷新的偏移阀值</strong></td>
  <td align="left">偏移阀值可自定义，自我把控触发刷新的条件；偏移阀值是基于控件高度的倍数，且必须大于1.0；否则无效。</td> 
</tr>
<tr align="center" height="60px"> 
  <td><strong>支持全局配置</strong></td>
  <td align="left">KafkaRefreshDefaults支持全局设置样式</td> 
</tr>
<tr align="center" height="60px"> 
  <td><strong>支持进度回调</strong></td>
  <td align="left">实时回调拖拽的偏移比例，对于扩展接口，可根据进度调整动画</td> 
</tr>
<tr align="center" height="60px"> 
  <td><strong>自适应contentInset系统调整与手动调整</strong></td>
  <td align="left">
  自适应iOS7以后UINavigationController自动调整scrollview contentOffset，KafkaRefresh也对iOS 11进行了适配；当您手动设置了contentInset的值，也无需担心KafkaRefresh会影响到视觉效果。
  </td> 
</tr>
<tr align="center" height="60px"> 
  <td><strong>解决刷新状态分组视图悬停问题</strong></td>
  <td align="left">
  当UITableView优多个分组，且分组视图的高度非0时，刷新状态将出现半空悬停的效果。从EGO以来，尝试解决该问题的刷新框架始于MJRefresh，但可惜的是，MJRefresh并未完美解决该问题(本质是因为contentOffset并非连续变化)。KafkaRefresh即使在刷新状态快速滑动，也能避开该问题的出现。
  </td> 
</tr>
<tr align="center" height="60px"> 
  <td><strong>文档覆盖率100%</strong></td>
  <td align="left">可在头文件中查看所有方法和类的使用</td> 
</tr>
<tr align="center" height="60px"> 
  <td><strong>支持横竖屏切换自适应</strong></td>
  <td align="left">无需在横竖屏切换时考虑刷新问题</td> 
</tr>
<tr align="center" height="60px"> 
  <td><strong>iOS 7+</strong></td>
  <td align="left">支持iOS 7以上系统。包括iPhone X</td> 
</tr>
</table>
 
### 安装
* CocoaPods
```ruby
pod 'KafkaRefresh'
```

* Carthage 

如果您想通过*carthage*安装 , 请您申请一个pull request.

### 使用

##### 1.引入头文件
```objective-c
 #import "KafkaRefresh.h" 
```

##### 2.初始化控件
* 方式一
```objective-c
 [self.tableView bindRefreshStyle:KafkaRefreshStyleAnimatableArrow
						   fillColor:MainColor
						  atPosition:KafkaRefreshPositionHeader refreshHanler:^{
		 //.......
	}];

 [self.tableView bindRefreshStyle:KafkaRefreshStyleAnimatableArrow
						   fillColor:MinorColor
						  atPosition:KafkaRefreshPositionFooter
					   refreshHanler:^{
		 //.....
	}];
```
* 方式二
```objective-c
 KafkaArrowHeader * arrow = [[KafkaArrowHeader alloc] init];
 arrow.refreshHandler = ^{
	 //.....
 };
 self.tableView.headRefreshControl = arrow;
```

* 方式三 全局配置
```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
	[[KafkaRefreshDefaults standardRefreshDefaults] setHeaderDefaultStyle:KafkaRefreshStyleAnimatableRing];
	return YES;
}

[self.tableView bindDefaultRefreshStyleAtPosition:KafkaRefreshPositionHeader refreshHanler:^{
		//.....
}];

```
##### 3.手动触发刷新
```objective-c
 [self.tableView.headRefreshControl beginRefreshing];

 [self.tableView.footRefreshControl beginRefreshing];
```

##### 4.结束刷新
```objective-c
 [self.tableView.headRefreshControl endRefreshing];

 [self.tableView.footRefreshControl endRefreshing];
```

### 自定义
以KafkaheadRefreshControl为例：
```objective-c
 #import "KafkaheadRefreshControl.h"
 @interface CustomHeader : KafkafootRefreshControl
 @end
 ```
 ***
 .m
 
 ```objective-c
 @implementation CustomHeader 
 
 - (void)setupProperties{
	[super setupProperties];
	//初始化属性
}
 
- (void)kafkaDidScrollWithProgress:(CGFloat)progress max:(const CGFloat)max{
	//进度回调
}

- (void)kafkaRefreshStateDidChange:(KafkaRefreshState)state{
	[super kafkaRefreshStateDidChange:state];
	
	switch (state) {
		case KafkaRefreshStateNone:{
			break;
		}
		case KafkaRefreshStateScrolling:{
			break;
		}
		case KafkaRefreshStateReady:{
			break;
		}
		case KafkaRefreshStateRefreshing:{ 
			break;
		}
		case KafkaRefreshStateWillEndRefresh:{ 
			break;
		}
	}
}
 @end
```

### 交流
> 1. 如需要帮助，请邮件 <xorshine@icloud.com>或者wechat：Xiangxh1015；
> 2. 如遇到bug，请在Github open an issue，烦请您提供重现步骤；
> 3. 个人精力有限，Kafka提供的回调接口足够去增加更丰富的UI效果，很欢迎您一起参与，并提交pull request；
> 4. 如果您对该库有更好的设计思路，请务必e-mail或wechat。
	
### License
KafkaRefresh采用MIT开源协议。
