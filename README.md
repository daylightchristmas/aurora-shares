# aurora-shares — 极光圣诞树「纯享短链」数据仓库

本仓库只存放 Daylight Furniture 的极光圣诞树网页（<https://daylightchristmas.github.io/aurora-noel/>）在生成「纯享短链」时写入的祝福数据，每个文件对应一条短链：

- 路径：`s/<id>.json`，`id` 是 10 位随机字符（不公开列目录，也无法从其它链接推测）
- 内容：`{ v, c: { theme, l1, l2, to, font, size, color, bgm, lang }, p: [ "data:image/jpeg;base64,…" × 最多 6 ], t }`
  - `c`：主题、两行祝福、收礼对象、字体、字号、颜色、内置旋律 id、默认语言
  - `p`：压缩到约 420×420 的 JPEG 照片（data URL，供网页直接挂到树上与放大预览）
  - 不包含：上传的音频文件、摄像头画面、任何账号或令牌

## 如何让某条短链失效

- 在网页的分享弹层里点「删除这条云端短链」；或
- 直接在本仓库删除对应的 `s/<id>.json` 文件（或清空 `s/` 目录下的文件）。

删除后，GitHub 的 raw / jsDelivr 缓存一般会在几分钟内（jsDelivr 最长约 12 小时）过期；缓存过期前旧链接可能仍能打开。

## 注意

- 仓库是公开的：拿到某条短链 id 的人都能读到那份祝福（与短链本身的设计一致），请不要把 `s/` 目录用于存放不愿公开的内容。
- 写入需要只对本仓库有 **Contents: Read and write** 权限的 GitHub 令牌（fine-grained token），令牌只保存在业务自己的浏览器里，不在本仓库、不在网页代码中。
