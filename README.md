# 小满同桌（Android）

离线学习陪伴应用。角色外貌采用用户最初提供的参考图作为唯一标准，工程中的 `character.webp` 为原始图像文件。

## 功能
- 自定义任务：新增、编辑、删除、设置标题、分类和预计时长
- 完成任务领取星星奖励
- 5 / 25 / 50 分钟专注计时
- 学习统计、连续学习和成就记录
- 本地保存，离线使用
- 中国校园主题界面

## 构建
GitHub Actions 在推送到 `main` 或手动触发时构建 Debug APK，并上传 `app-debug.apk` 工件。

需要 JDK 17、Android SDK Platform 36、Build Tools 36.0.0 和 Gradle 9.6.0。

APK 输出路径：`app/build/outputs/apk/debug/app-debug.apk`
