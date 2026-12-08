# 班车证 App（WebView 打包工程）

## 打包 APK（云端构建，无需本地装任何工具）

1. 注册/登录 GitHub，新建一个仓库（如 `bus-pass`），设为 Public
2. 把本文件夹全部内容上传到仓库（网页端点 "uploading an existing file" 或直接拖拽整个文件夹）
3. 上传后约 3-5 分钟，进入仓库的 Actions 页面，看到 "Build APK" 运行完成
4. 点进该次运行记录，页面底部 Artifacts 里下载 `bus-pass-apk.zip`，解压得到 `app-debug.apk`
5. 传到 OPPO Find X8s+ 安装（需允许"安装未知来源应用"）

## 有电脑的话（可选，更快）
安装 Android Studio → Open 本工程 → Build > Build Bundle(s)/APK(s) > Build APK(s)
