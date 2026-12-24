Rename-Item tools/patch_b.js build_b_patch.js -ErrorAction SilentlyContinue
"`nphotos-original/`n" | Add-Content .gitignore
@'
照片目录说明
------------
这里放的是【上线用】的压缩版照片：01.jpg … 08.jpg（长边 1600px，JPEG 质量 82，合计约 1.6 MB）。
原图（未压缩、带 EXIF 的大文件）在仓库根目录的 photos-original/，已被 .gitignore 排除，不会上传。

换成新照片时：
1) 把新原图丢进 photos-original/，命名 01.jpg … 08.jpg（png 也行）；
2) 运行：pwsh -File tools/compress_photos.ps1
3) 刷新页面即可，不用改代码。
