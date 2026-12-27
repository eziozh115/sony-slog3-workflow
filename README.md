# Sony S-Log3 竖屏人物混剪工作流

把本文交给剪辑助手，附上原片、同名 XML 和能使用的配乐。要复刻特定风格，再附参考视频与肤色参考照。本文包含可运行的调色代码和一条 14.83 秒样片的剪辑记录。仓库不含任何人物素材、音乐或工程缓存。

## 给接手的 bot

> 先探测原片并核对相机设置。选正脸、转身、手臂入镜各一帧，先做技术还原，再做肤色和发色微调。输出同帧对照。按动作剪成 9∶16，人物尽量居中，特效跟动作，保持运动连续。保留原片，版本另存。报告实际用的软件、转换路径、无法验证的部分和成片位置。

| 目标 | 执行方式 |
| --- | --- |
| 复现本例调色 | 用下方 G24 代码和 FFmpeg，已经用于样片 |
| 试 Adobe 原生色彩 | 直接导入原始 Log，用 Premiere 色彩管理，单独出样比较 |
| 用 Resolve 处理 | 手动 DaVinci YRGB 下用 CST，或使用项目色彩管理，技术转换只做一次 |

## 1. 先确认输入

~~~sh
ffprobe -v error -select_streams v:0 -show_entries stream=codec_name,pix_fmt,width,height,r_frame_rate,avg_frame_rate,color_range,color_space,color_transfer,color_primaries -of json C0019.MP4
~~~

本例三条素材的相机设置为 **Sony S-Gamut3.Cine / S-Log3**，XML 中可见 s-gamut3-cine 和 s-log3-cine。素材为 10 bit 4∶2∶2 HEVC，解码使用 full 范围和 BT.709 YUV 矩阵。矩阵标签本身不能证明画面已还原。其他素材要重新核实 full 或 limited、色域、曲线和帧率，尤其要区分 S-Gamut3 与 S-Gamut3.Cine。

灰雾感先查范围解读、重复转换、监看和导出标签。用波形看黑衣褶皱与白衣纹理，RGB 分量图看中性物，矢量示波器看红色道具和肤色。白平衡影响色偏，单独调它无法保证黑白场正确。

## 2. 三条转换路径选一条

### Premiere 原生对照

1. 导入相机原片，在 Lumetri 颜色的设置中核对源剪辑色彩空间。自动识别有误时覆盖为 Sony S-Log3/S-Gamut3.Cine。检查输入 LUT 为空。
2. 建立单独序列，颜色设置选 **直接 709 (SDR)**，工作和输出均为 Rec.709。关闭旧转换 LUT 和创意效果。先导出未经二调的基准，再按镜头微调曝光和白平衡。
3. 用相同源时间码、构图、播放器和显示器比较。导出并重新导入检查。记录 Premiere 版本和实际识别的输入。只有通过 Adobe 引擎处理且核实设置的输出才标注 Adobe 原生。

[Adobe 输入色彩空间说明](https://helpx.adobe.com/sg/premiere/desktop/correct-color/set-up-color-management/color-management-options.html) · [序列色彩管理](https://helpx.adobe.com/cn/premiere/desktop/correct-color/set-up-color-management/configuring-sequence-color-management.html)

#### Premiere 2027 实测记录

本例为保持剪辑一致，先按镜头表取出 17 段素材，裁切并用 csex 逐片匹配曝光和白平衡，保留 S-Log3，写为 10 位 ProRes 422 HQ 视频范围。合并的 488 帧中间片在 Premiere 中被识别为 Rec.709，所以必须手动覆盖输入。已核对源剪辑显示 Sony S-Log3/S-Gamut3.Cine 至 Rec.709，输入 LUT 为无，序列为直接 Rec.709 (SDR)。导出时匹配源尺寸和帧率，防止横屏预设产生黑边。

导出的技术还原中间片按原帧数拆回 17 段，套用同一剪辑表。对照版在还原后使用 greenlight.cube 保持肤色、浅绿调整一致。白背景在这批镜头里偏暗，因此另做明快版。需要复现时，在下方 generate.py 生成的文件旁运行以下代码，使用 adfinish.cube **替代** greenlight.cube。曲线只适用于此例，请按新片波形重定黑白场。

~~~python
import numpy as np
v=np.loadtxt('greenlight.cube',skiprows=1)*255
y=v@np.array([.2126,.7152,.0722])
d=v-y[:,None]
l=np.interp(y,[0,22,40,65,90,120,155,185,205,218,232,255],[1,5,17,46,83,129,178,219,240,247,251,255])
s=np.minimum(1.16,np.minimum((255-l)/np.maximum(d.max(1),.01),l/np.maximum(-d.min(1),.01)))
out=l[:,None]+d*s[:,None]
np.savetxt('adfinish.cube',(out/255).clip(0,1),fmt='%.7f',header='LUT_3D_SIZE 65',comments='')
~~~

### Resolve 对照

未自动管理的 DaVinci YRGB 项目中，先校曝光和白平衡，再用 Color Space Transform。输入 Sony S-Gamut3.Cine 和 Sony S-Log3，输出 Rec.709 和 Gamma 2.4。可先试 DaVinci 色调映射和 Saturation Compression，再看红色、高光和暗部。已做自动转换的项目避免重复套用。此路径和 Premiere 均不加下方 csex、cs24 或 Sony 709(800%)、s709 还原 LUT。

### G24 样片实测路径

把本节下方代码保存为 generate.py，在空目录用安装了 NumPy 的 Python 3 执行 `python generate.py`。生成 3 张逐片曝光与白平衡表、1 张自定义色彩转换表和 1 张二调表。此实现包含黑位、通道增益、高光和色域压缩，不能当成 Resolve CST 或 Adobe 原生算法的精确复刻。

| 文件 | 本例参数与用途 |
| --- | --- |
| csex19 / 20 / 21.cube | 分别对应 C0019、C0020、C0021。线性光下按各通道中性参考值校正。19 的目标码值为 657，另两条为 618 |
| cs24.cube | S-Log3 解码，D65 下转换到 Rec.709，压缩高光及超色域颜色，按 Gamma 2.4 编码 |
| greenlight.cube | 一次完成肤色微提、减黄和浅绿色增饱和。保护中性色、深暗部和高光。不要再叠加旧美白表 |

换素材时先重新取样。代码里的 base 是本例中性区域的 10 位 RGB 码值，目标值取决于亮度。没有可靠参考时跳过 lut1d，先看转换结果。绿色系数 0.21 只作用在选区，样片五帧绿色像素饱和度相对增加约 19%。这是按颜色筛选，黄绿背景、木色及暖色道具也可能被选中，必要时叠加跟踪蒙版。

```python
import numpy as np
def lin(z):return np.where(z<171,(z-95)*.01125/76,.19*10**((z-420)/261.5)-.01)
def log(z):return np.where(z<.01125,95+76*z/.01125,420+261.5*np.log10(np.maximum(z+.01,.00001)/.19))
def matrix(xy):
 a=np.array([[x,y,1-x-y] for x,y in xy]).T
 return a*np.linalg.solve(a,np.array([.3127,.329,.3583])/.329)
m=np.linalg.solve(matrix([(.64,.33),(.3,.6),(.15,.06)]),matrix([(.766,.275),(.225,.8),(.089,-.087)]))
def convert(x):
 rgb=(lin(x)@m.T-.009)*[1.007,.983,1.011]
 y=(rgb@np.array([.2126,.7152,.0722]))[...,None].clip(1e-7)
 display=y**1.2
 l=.72+.28*(1-np.exp(-np.maximum(display-.72,0)/.28))
 l=np.minimum(l,display)
 d=(rgb-y)*l/y
 p=np.maximum(d.max(-1,keepdims=True)/(1.000001-l),-d.min(-1,keepdims=True)/l)
 d/=np.where(p>.86,p/(1-.14*np.exp(-np.maximum(p-.86,0)/.14)),1)
 return (l+d).clip(0,1)**(1/2.4)
b,g,r=np.mgrid[0:1023:81j,0:1023:81j,0:1023:81j].reshape(3,-1)
np.savetxt('cs24.cube',convert(np.stack([r,g,b],1)),fmt='%.8f',header='LUT_3D_SIZE 81',comments='')
for i,base in [(19,[611,612,615]),(20,[586,585,584]),(21,[477,478,481])]:
 a=log(lin(np.linspace(0,1023,4096)[:,None])*lin(657 if i==19 else 618)/lin(np.array(base))).clip(0,1023)/1023
 np.savetxt('csex%d.cube'%i,a,fmt='%.8f',header='LUT_1D_SIZE 4096',comments='')

def smooth(x):
 t=x.clip(0,1)
 return t*t*(3-2*t)
b,g,r=np.mgrid[0:255:65j,0:255:65j,0:255:65j].reshape(3,-1)
y=.2126*r+.7152*g+.0722*b
mask=smooth((r-g-1)/16)*smooth((g-b+15)/19)*smooth((115-r+g)/60)*smooth((142-r+b)/58)*smooth((y-68)/76)*smooth((248-y)/43)
warm=smooth((g-b-5)/35)
out=np.stack([r+mask*7,g+mask*9,b+mask*(11+warm*6)],axis=1)
green=smooth((g-r+0.28*(g-b)+3)/10)*smooth((g-b-4)/14)*smooth((y-34)/60)*smooth((252-y)/23)
out+=green[:,None]*(out-y[:,None])*.21
np.savetxt('greenlight.cube',(out/255).clip(0,1),fmt='%.7f',header='LUT_3D_SIZE 65',comments='')
```

在同目录试转本例一个镜头。以下示例沿用已确认的素材范围和裁切，执行前确保输出文件名可用。第一步保留 10 位中间片，第二步做二调。实际成片还在两步间做了重构图和剪辑，在二调后加特效和音乐。

~~~sh
ffmpeg -n -ss 4.3 -i C0019.MP4 -map 0:v:0 -an -vf "setpts=N/(30*TB),crop=1216:2160:1232:0,scale=1080:1920:in_range=full:in_color_matrix=bt709,format=gbrp16le,lut1d=csex19.cube,lut3d=cs24.cube:interp=tetrahedral,scale=iw:ih:out_color_matrix=bt709:out_range=tv,format=yuv444p10le,setsar=1" -r 30 -frames:v 35 -c:v libx264 -preset veryfast -crf 12 -colorspace bt709 -color_primaries bt709 -color_trc bt709 base.mp4
ffmpeg -n -i base.mp4 -vf "scale=iw:ih:in_color_matrix=bt709:in_range=tv,format=gbrp16le,lut3d=greenlight.cube:interp=tetrahedral,scale=iw:ih:out_color_matrix=bt709:out_range=tv,format=yuv420p" -c:v libx264 -crf 15 -color_range tv -colorspace bt709 -color_primaries bt709 -color_trc bt709 -movflags +faststart preview.mp4
~~~

## 3. 剪辑和特效

- 横屏先保留完整高度，横向裁到接近 9∶16。用眼睛中点和躯干中心共同引导画面，平滑左右移动。挥手和道具动作要留空间。遇到闭眼、口型尴尬或失焦，优先换连续片段。
- 先看完整动作，再选切点。用有活力且有权使用的音乐，按重拍安排景别变化，小拍留给动作。只在确实有对应照片、姿态和透视接近时短暂停帧匹配。样片结尾三格画面保持运动。
- 在最终裁切上逐帧做人物分割，检查发梢、猫耳、指缝和背包。将蒙版膨胀后减去原蒙版形成外描边，时间平滑时补偿人物运动。贴图绑定手腕、道具或头部轨迹，随动作缩放、旋转、淡出，避免盖住眼睛。瞄准时用放射线，挥手时用运动尾迹，歪头时用短促爱心。不要每拍重复同一组素材。
- 可先用低分辨率代理确认节奏，最后回原片导出。样片精确贴图、人物蒙版、跟踪点及音乐需要另行提供或重建。

<details>
<summary>样片镜头表与剪辑顺序，供机器人解析</summary>

每行依次为镜头号、源片尾号、起始秒、原片横向中心像素、输出帧数、取帧步长。步长 2 表示从第 0 帧起隔一帧取一帧。取后按 30 fps 重排，换素材须重算速度。

~~~text
01 19 4.3 1840 35 1
02 21 23.6 1650 30 1
03 20 32.6 2360 30 1
04 21 139 1710 30 2
05 21 190 1740 22 1
06 20 82 2290 15 1
07 19 11.8 1720 36 2
08 21 320 1740 36 1
09 21 370 1740 30 2
10 21 460 1590 30 1
11 20 40 2560 22 1
12 21 240 1670 15 1
13 21 290 1760 15 1
14 21 550 1900 30 2
15 21 520 1760 45 1
16 21 400 1740 54 2
17 21 354 1688 13 1
~~~

下表依次为镜头号、镜头内开始帧、初剪累计结束帧、可选推近标志。所有帧从 0 开始，结束帧不包含在内。先按表构造 402 帧，再同时剔除原索引区间 [96,110)、[310,321)、[361,370)。剩余 368 帧。追加镜头 1、2、3 同时播放的三格画面 30 帧，再接镜头 16 的 [7,54) 共 47 帧，合计 445 帧。

~~~text
15 6 35
1 0 58
2 3 73
3 0 96
1 7 110
13 0 122
12 0 134
5 5 143
4 8 164
17 0 177
7 0 198
8 0 219
2 6 242
10 0 264
14 0 275
15 28 288
2 0 298 1
3 14 310 1
1 10 321 1
13 4 332 1
5 0 345 1
1 17 361 1
16 12 370 1
8 20 385
3 10 402 1
~~~

</details>

## 4. 交付检查

导出 1080×1920、30 fps、H.264、yuv420p、Rec.709、视频范围，配 AAC 音轨。样片 445 帧，约 14.83 秒。逐切点检查曝光跳变、脸和手臂色差、红色溢出、描边漂移以及卡顿。能正常播放时以 1 倍速带声音看完。只能抽帧时写明抽帧范围。交付 MP4、同帧对照和参数记录。每次只改一个变量，保留上一版。
