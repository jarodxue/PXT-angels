# PXT-angels

PXT / MakeCode 扩展与插件集合，面向 micro:bit 项目开发。

## 用途

存放基于 Microsoft PXT（Programming Experience Toolkit）的 MakeCode 扩展。
每个扩展以独立目录组织，包含 `pxt.json` + `main.ts` + `README.md`，可直接通过
MakeCode 编辑器的"扩展 → 导入 URL"加载。

## 目录结构

```
PXT-angels/
├── README.md      # 本文件
└── pxt.json       # 根级 PXT 扩展配置（micro:bit target）
```

> 后续新增扩展时，按子目录组织，每个子目录有自己的 `pxt.json`。

## 开发环境

- MakeCode for micro:bit：https://makecode.microbit.org
- 本地开发参考：https://github.com/microsoft/pxt-microbit
- 扩展开发文档：https://makecode.microbit.org/extensions/build-your-own

## 相关项目

配合「云台（直驱有滑环）项目」使用，承载项目专属的 MakeCode 插件。

## License

MIT
