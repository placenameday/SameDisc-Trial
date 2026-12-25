# SameDisc · 在 Mac 上续刻光盘

**Windows 上刻过的光盘，换到 Mac 上接着刻。再回到 Windows，还能继续追加。**

SameDisc 是一款在 Mac 终端里使用的光盘续刻工具。把新文件拖进窗口，核对后刻录。新旧文件会出现在同一份目录里，原来的文件不用重刻。

**[申请试用](https://github.com/placenameday/SameDisc-Trial/issues/new?template=trial.yml)**　·　[English](README.en.md)　·　Swift R19　·　Apple Silicon Mac　·　macOS 13+

![SameDisc 文件演示。光盘里已有 8 个文件，新加入的 Day 03.jpg 和 Day 04.jpg 标为绿色的 + Add。](assets/edit.png)

## 从 Windows 到 Mac，再回到 Windows

假设你在 Windows 上把旅行前两天的照片刻进了一张 CD-R。回家后，第三天和第四天的照片还在 Mac 上。这张盘还没封盘，剩余空间也够，就可以接着用。

### 在 Mac 上加两张照片

用 SameDisc 打开光盘，把两张照片从 Finder 拖进终端。上图中，绿色的 `+ Add` 标出了这次新增的文件。按 `Tab` 可以只看改动，按回车核对文件名和预计占用的空间。

![核对页列出两张新增照片，预计需要 33.3 MiB。Finalize disc 未勾选。](assets/review.png)

**下次还想续刻？** 保留默认设置，让 `Finalize disc`（封盘）保持未勾选。核对无误后选择 `Burn`，再按回车开始刻录。写完后，SameDisc 会读回校验。

### 两次刻录，一份目录

在 Mac 上重新打开这张盘，顶部显示 `2 sessions · 10 files`。四天的照片已经排在一起。

![在 Mac 上重新打开演示盘，顶部显示 2 次刻录、10 个文件，Day 01.jpg 到 Day 04.jpg 在同一目录。](assets/result.png)

*图中是 SameDisc 的文件演示。同一张演示盘从 8 个文件变成 10 个。演示时用 `Apply` 保存到本地，无需光驱。*

**换回 Windows**，用资源管理器打开光盘，同样能看到这四天的照片。下次有新照片，可以用 Nero 继续追加，也可以把盘带回 Mac。

## 已经刻过的资料，也能整理

- **更新文件夹**　再拖入同一个文件夹，按内容找出变化。同名文件可以更新、保留两份或跳过。
- **批量整理**　用空格多选，按 `M` 移动。按 `A` 导入已有文件夹，按 `B` 在盘上新建目录。
- **找回旧版**　比较两次刻录的目录，从指定区段恢复文件，核对文件内容。

## 常见问题

**在 Windows 上第一次刻录，该选哪种方式？**

用资源管理器刻录 CD-R 时，选择「使用 CD/DVD 播放器」。用 Nero 时，创建多区段数据光盘。记得不要封盘。

**需要什么设备？**

一台运行 macOS 13 或更高版本的 Apple Silicon Mac，以及能写入相应盘型的光驱。支持 CD-R、DVD-R 和单层 DVD+R。已有数据的光盘需要格式受支持、尚未封盘，并有足够的可写空间。

**移除文件会腾出空间吗？**

不会。移除后，文件不再出现在最新目录里，之前写入的数据仍在盘上。

## 申请试用

[填写试用申请](https://github.com/placenameday/SameDisc-Trial/issues/new?template=trial.yml)　登录 GitHub，选一下 Mac 类型和想体验的功能。盘型选填，没有光驱也可以申请文件演示。

申请会生成一条**公开的 GitHub Issue**。用户名和所选答案对所有人可见。请勿提交联系方式、设备序列号、真实文件名、截图、日志或光盘内容。维护者会在原申请里回复。试用由人工安排，源码和安装包暂不公开。

## English

[Read the English guide](README.en.md) · [Request a trial](https://github.com/placenameday/SameDisc-Trial/issues/new?template=trial.yml)
