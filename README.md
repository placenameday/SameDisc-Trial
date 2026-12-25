# SameDisc · 在 Mac 上续刻光盘

**Windows 上刻过的光盘，换到 Mac 上接着刻。再回到 Windows，还能继续追加。**

SameDisc 是一款 Mac 光盘续刻工具。只要数据光盘仍可追加、格式受支持，就可以直接添加新文件，不用把旧文件再刻一遍。刻完后，新旧文件会一起出现在最新目录里。

**最新版本 · Swift R19**　｜　Apple Silicon Mac · macOS 13 及以上　｜　[申请试用](https://github.com/placenameday/SameDisc-Trial/issues/new?template=trial.yml)　·　[English](#english)

## 一张光盘，在 Windows 和 Mac 之间接着用

1. **在 Windows 上刻录**　用资源管理器或 Nero 把第一批资料刻进光盘，保留继续追加的选项。
2. **在 Mac 上续刻**　用 SameDisc 打开这张盘，添上新资料，核对目录后刻录。SameDisc 会读回校验，默认不封盘。
3. **回到 Windows**　在资源管理器里查看两次刻录的全部资料。下次有新文件，用 Nero 继续追加，或带回 Mac 再刻。

## 整理光盘里的文件

- **追加文件**　把文件或文件夹拖进终端。再次添加同一文件夹时，按内容识别变化。同名文件可以更新、保留两份或跳过。
- **整理目录**　支持改名、批量移动和移除。移动前检查重名和目录冲突，刻录前可以整批撤销。
- **找回旧版**　比较不同区段的目录，从指定区段恢复文件，核对文件校验值。移除只影响新目录，旧区段仍占空间。
- **选择是否封盘**　默认保持光盘开放。需要封盘时，按 `F` 勾选 `Finalize disc`，再选择 `Burn & Finalize`。封盘后无法再追加。

SameDisc 支持 CD-R、DVD-R 和单层 DVD+R。没有接光驱时，也可以用文件演示体验续刻流程。

## 把九份文件移进一个新目录

在终端里用空格选中九份文件，按 `M` 选择目标，再按 `Tab` 新建 `Archive` 文件夹并移入。核对时，同一目标的移动合并成一行。想逐个检查，可以按 `L` 展开完整路径。

```text
Move ─────────────────────────── 9 items → Archive/ (new)

I Details   L List all changes   F [ ] Finalize disc
  E Edit      ▶ Esc Cancel ◀      B Burn
```

按 `E` 可以返回修改。确认页默认选中取消。选中 `Burn` 后核对本次刻录信息，按回车才会开始刻录。

## 申请试用

[填写试用申请](https://github.com/placenameday/SameDisc-Trial/issues/new?template=trial.yml)需要登录 GitHub。选择 Mac 类型和想体验的功能即可，盘型选填。**申请会公开显示 GitHub 用户名和所选答案。** 请勿填写邮箱、电话、设备序列号或真实文件名，也不要上传截图、日志或光盘内容。

申请提交后可在对应的 Issue 查看后续回复。试用由维护者人工安排，提交申请不会自动获得下载权限。本仓库仅用于产品介绍和试用申请，暂不提供源码或公开安装包。

## English

### Start a disc on Windows, add files on your Mac, then keep going on Windows

SameDisc lets you append files to a data disc on your Mac without burning the old files again. It works with supported disc formats that are still open for writing.

Start a disc in Windows File Explorer or Nero and leave it open. On your Mac, use SameDisc to add files and review the updated directory. SameDisc verifies the write and leaves the disc open by default. Back on Windows, you can see both sets of files in File Explorer and add more with Nero.

**Swift R19** runs on Apple Silicon Macs with macOS 13 or later. It supports CD-R, DVD-R and single-layer DVD+R. You can also try the file-based demo without a drive.

[Request a trial](https://github.com/placenameday/SameDisc-Trial/issues/new?template=trial.yml) with your GitHub account. Your username and answers will be public. Please omit personal details, filenames, screenshots and logs. Requests are reviewed manually. Source code and downloads are private.
