# 横屏视频制作补充

只在目标是横屏版本时使用。

画布规则：

- 画布固定为 `1920x1080`
- 原始竖屏视频作为底层视频保留原音频

画面规则：

- 无配图段：人物正常露脸
- 配图段：图片可全屏覆盖人物画面，只保留原音频和字幕继续走
- 如果需要更强的节奏变化，可在配图段内部插入短暂露脸窗，形成“呼吸感”

配图规则：

- 配图先统一处理为 `1920x1080` 画布
- 保持原图比例
- 允许黑边
- 黑边应均匀分布

本次验证通过的工程产物约定：

- 全屏图片清单：`work/cutcli/images-fullscreen.json`
- 呼吸感图片清单：`work/cutcli/images-breathing.json`
- 呼吸感窗口说明：`work/cutcli/images-breathing.meta.json`
- 横屏定版图目录：`assets/final-horizontal/<项目名>/`
- 剪映草稿：`JianyingPro/User Data/Projects/com.lveditor.draft/<草稿名>`

