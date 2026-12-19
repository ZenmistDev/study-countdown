# 学习倒计时

一个始终置顶的 Windows 倒计时小窗。看网课、做题或演练报告时，可以把它拖到屏幕角落，切换成只显示剩余时间的迷你条。

**[下载 Windows 便携版 ZIP](https://github.com/langelisiliu/study-countdown/releases/latest/download/StudyCountdown-Windows.zip)** · [查看版本和校验值](https://github.com/langelisiliu/study-countdown/releases/latest)

适用于 Windows 10 / 11，需要 .NET Framework 4.8 或更高版本。免安装，无需管理员权限。

## 第一次使用

1. 下载并完整解压 `StudyCountdown-Windows.zip`，双击 `学习倒计时.exe`。
2. 点击时间数字，输入时长。比如一节课长 18 分 25 秒，就输入 `18:25`。
3. 按回车或点击播放键开始。鼠标移入窗口，点右上角的双箭头可切换到迷你模式。

| 输入 | 计时时长 |
| --- | --- |
| `15` | 15 分钟 |
| `18:25` | 18 分 25 秒 |
| `1:05:00` | 1 小时 5 分钟 |

支持 1 秒到 24 小时。编辑时按 `Esc` 可取消修改。

## 常用操作

| 操作 | 方法 |
| --- | --- |
| 暂停或继续 | 点击播放或暂停键，窗口激活时也可以按空格 |
| 移动小窗 | 拖动顶部标题，迷你模式下拖动数字 |
| 展开或收起 | 鼠标移入后点击双箭头，两种模式均置顶 |
| 重置 | 点击回转箭头，恢复本轮设定时长 |

到时小窗会变成浅杏色，并按 Windows 的声音设置提示一次。关闭窗口会结束本轮计时。

## 设置与下载说明

窗口位置、显示模式和上次设定的时长保存在程序同目录的 `窗口设置.txt`。关闭程序后移除此文件即可恢复默认设置。

本仓库提供使用说明和便携版下载。请在 Releases 中选择 `StudyCountdown-Windows.zip`。GitHub 自动生成的 Source code 压缩包只包含仓库文档。程序未做数字签名，Windows 可能提示发布者未知。
