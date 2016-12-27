Welcome to the GoogleAnalyticsServicesiOS_3.17 wiki!
使用：
[[GAI sharedInstance] setDispatchInterval:120]; //自动上传时间间隔，默认120
[[GAI sharedInstance] setDryRun:NO]; //默认为NO，true代表不发送追踪信息
[[GAI sharedInstance] trackerWithTrackingId:@"UA-****"];//追踪ID
[[GAI sharedInstance] setTrackUncaughtExceptions:YES]; //上传崩溃统计
[[GAI sharedInstance].logger setLogLevel:kGAILogLevelVerbose]; //日志级别， Verbose能够将所有的日志输出并打印到Xcode的控制台窗口

发现个现象：
如果不发送一次打点或事件，则无法统计到当前用户，控制台会打印如下信息：
[GAIReachabilityChecker reachabilityFlagsChanged:] (GAIReachabilityChecker.m:161): Reachability flags update: 0X000002
[GAIBatchingDispatcher hitsForDispatch] (GAIBatchingDispatcher.m:369): No pending hits.

经过多方查阅，有个人同样的问题，总结出   在使用时，发送至少一次打点或事件，就可以统计到当前用户
[[GAI sharedInstance].defaultTracker send:[[[GAIDictionaryBuilder createScreenView] set:@"页面名称" forKey:kGAIScreenName] build]];