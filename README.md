# SameDisc · 续刻

一款为 Apple Silicon Mac 设计的光盘续刻工具。想给一张还可以追加的数据盘添几份文件时，不必把旧文件重新刻一遍。SameDisc 会把新旧文件放进同一份目录，刻录后再读回校验。

**最新版本 · Swift R19**　｜　macOS 13 及以上　｜　[申请试用](https://github.com/placenameday/SameDisc-Trial/issues/new?template=trial.yml)　·　[English](#english)

## 把九份文件移进一个新目录

在终端里用空格选中九份文件，按 `M` 选择目标，再按 `Tab` 新建 `Archive` 文件夹并移入。核对时，同一目标的移动合并成一行。想逐个检查，可以按 `L` 展开完整路径。

```text
Move ─────────────────────────── 9 items → Archive/ (new)

I Details   L List all changes   F [ ] Finalize disc
  E Edit      ▶ Esc Cancel ◀      B Burn
```

按 `E` 可以返回修改。确认页默认选中取消。选中 `Burn` 后核对本次刻录信息，按回车才会开始刻录。

## 一张盘，多次更新

- **追加文件**　把文件或文件夹拖进终端。再次添加同一文件夹时，按内容识别变化。同名文件可以更新、保留两份或跳过。
- **整理目录**　支持改名、批量移动和移除。移动前检查重名和目录冲突，刻录前可以整批撤销。
- **找回旧版**　比较不同区段的目录，从指定区段恢复文件，核对文件校验值。移除只影响新目录，旧区段仍占空间。
- **选择是否封盘**　默认保持光盘开放。需要封盘时，按 `F` 勾选 `Finalize disc`，再选择 `Burn & Finalize`。封盘后无法再追加。

R19 把读盘状态、等待时间和操作提示集中在窗口中央。没有接光驱时，也能用文件演示练习选取、整理和核对。

## 申请试用

[填写试用申请](https://github.com/placenameday/SameDisc-Trial/issues/new?template=trial.yml)需要登录 GitHub。选择 Mac 类型和想体验的功能即可，盘型选填。**申请会公开显示 GitHub 用户名和所选答案。** 请勿填写邮箱、电话、设备序列号或真实文件名，也不要上传截图、日志或光盘内容。

申请提交后可在对应的 Issue 查看后续回复。试用由维护者人工安排，提交申请不会自动获得下载权限。本仓库仅用于产品介绍和试用申请，暂不提供源码或公开安装包。

**试用范围**　R19 已通过离线测试。CD-R、DVD-R 和单层 DVD+R 的实际表现取决于光驱、盘片及已有区段格式。封盘功能尚未通过实盘验证。建议先使用文件演示，实盘试用请使用不含重要数据的专用测试盘。

## English

**SameDisc for macOS · Swift R19** is the latest native version for Apple Silicon Macs running macOS 13 or later. Add files to an open data disc, organize folders, compare sessions, recover earlier files and verify the recorded data. A file-based demo works without a drive.

[Request a trial](https://github.com/placenameday/SameDisc-Trial/issues/new?template=trial.yml) with your GitHub account. Your username and answers will be public. Please omit personal details, filenames, screenshots and logs. Requests are reviewed manually. Source code and downloads are private.

R19 has passed file-based tests. Disc finalization has not been verified on physical media. Start with the demo and use only dedicated test discs.
