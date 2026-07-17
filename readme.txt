HITSZ 适配 by bilibili @三月七七_

一、模板说明
本模板为哈尔滨工业大学（深圳）中文简历 LaTeX 模板，基于武汉大学模板改造而来。
- 配色：哈工大蓝 RGB(0, 83, 117)
- 字体：开源字体狮尾四季春，详见 https://github.com/max32002/swei-spring

二、致谢
本模板基于以下项目：
1. 武汉大学中文CV模板（原作 @虎生）
2. 北师大中文CV模板：https://github.com/LeyuDame/BNUCV
3. 西北工业大学中文CV模板：https://www.overleaf.com/latex/templates/npu-cv/mncqzxhvfzrx

主要改动：
1. 校标、配色改为哈工大深圳主题（哈工大蓝）;
2. 校名、地域信息改为哈工大（深圳）;
3. 增加研究生对应模块;
4. 修复若干 LaTeX 编译警告。

三、Overleaf 使用方法
1. 上传 HITSZ_Resume_Overleaf_v2_upload.zip，新建项目。
2. 确认项目根目录直接包含 main.tex、settings.tex、fonts 和 images；不要让这些文件再套在同名外层文件夹中。
3. 在 Overleaf 左下角 Settings -> Compiler 中选择 XeLaTeX，并使用最新 TeX Live。
4. 确认 Main document 为 main.tex，然后点击 Recompile。

注意：本模板使用随包提供的狮尾四季春字体，不能使用 pdfLaTeX 编译，也不要删除 fonts 文件夹。

四、自定义指南
1. 个人信息：修改 main.tex 中的 \school、\contact 以及个人信息表格
2. 头像：替换 images/avatar.png
3. 校徽：如需更换，替换 images/ 下对应图片
4. 配色：修改 settings.tex 中 HITBLUE 的 RGB 值
5. 所有以 \fa 开头的都是 fontawesome5 宏包里的图标，详见：
   https://mirrors.ibiblio.org/CTAN/fonts/fontawesome5/doc/fontawesome5.pdf
6. 栏目名修改：以个人信息为例
   \section{\texorpdfstring{\makebox[\widthof{\faAddressCard}][c]{\color{HITBLUE}{\faAddressCard}}\quad}{}个人信息}
   \faAddressCard 为图标，个人信息即栏目名
