工具：image_gen.imagegen，referenced_image_paths 为原始底图绝对路径；prompt 为 t1-round1-prompt.txt 原文。
返回文件：<IMAGEGEN_OUTPUT>/01a259c3-3b6d-7d93-9098-9622773b3c38/exec-9869a109-668e-47ee-bf6a-2b4adebeef3d.png
已打开实际 PNG：1536×1024，3:2。目标砖面位置正确，灰色屋面保留。中央屋面四角、左侧高体量、右侧独立群与后排主要轮廓基本保留；未新增开口。
未通过：左侧大立面及多个非目标灰面出现渐变/明暗变化，背景出现不均匀纹理，违反平涂锁定。原样保存 t1-round1-failed.png。
修订：详见 t1-round2-prompt.txt，强调二维局部贴图与所有非目标区域平涂。使用同一原图重试。
