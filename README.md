# HITSZ Resume Template

一份面向哈尔滨工业大学（深圳）学生的中文 LaTeX 简历模板，支持 XeLaTeX 与 Overleaf。

> 本项目是非官方模板，与哈尔滨工业大学（深圳）官方无隶属或背书关系。校名、校徽及相关视觉资产的权利归其各自权利人所有。

[![Open in Overleaf](https://img.shields.io/badge/Open%20in-Overleaf-47A141?logo=overleaf&logoColor=white)](https://www.overleaf.com/docs?snip_uri=https://github.com/yzy-151/HITSZ-Resume-Template/archive/refs/heads/main.zip)
[![XeLaTeX](https://img.shields.io/badge/compiler-XeLaTeX-008080)](https://www.overleaf.com/learn/latex/XeLaTeX)

## 特点

- 哈工大（深圳）主题页眉、页脚、校徽与水印
- 中文个人信息、教育、科研、项目和技能模块
- 使用 Font Awesome 5 图标
- 内置狮尾四季春中文字体，跨平台显示一致
- 已修复 `ctexart` 页眉导致 Font Awesome 图标名称被大写的问题

## Overleaf 使用

1. 点击上方 **Open in Overleaf**。
2. 在项目左下角打开 **Settings**。
3. 将 **Compiler** 设置为 `XeLaTeX`。
4. 将 **Main document** 设置为 `main.tex`。
5. 选择最新版 TeX Live，点击 **Recompile from scratch**。

如果直接下载源码，请确保 `main.tex`、`settings.tex`、`fonts/` 与 `images/` 位于同一项目根目录。

## 本地编译

```bash
xelatex main.tex
xelatex main.tex
```

## 自定义

- 个人信息与联系方式：修改 `main.tex`
- 头像：将 `main.tex` 中的“证件照”占位框替换为自己的 `\includegraphics` 路径
- 主题色：修改 `settings.tex` 中的 `HITBLUE`
- 字体：修改 `settings.tex` 中的 `\setCJKmainfont`

## 目录结构

```text
.
|-- main.tex
|-- settings.tex
|-- fonts/
|-- images/
`-- readme.txt
```

## 致谢与许可

模板基于以下社区项目改造：

- [BNUCV](https://github.com/LeyuDame/BNUCV)
- 武汉大学中文 CV 模板（原作署名见模板说明）
- [狮尾四季春字体](https://github.com/max32002/swei-spring)

`fonts/` 中的狮尾四季春字体遵循 [SIL Open Font License 1.1](https://github.com/max32002/swei-spring/blob/master/SIL_Open_Font_License_1.1.txt)。其他第三方素材及上游代码遵循各自权利人的许可与使用要求。

欢迎通过 Issue 提交编译问题或改进建议。
