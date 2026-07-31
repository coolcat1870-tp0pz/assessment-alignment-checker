# 评估对齐检查器

English primary — [README.md](./README.md)

## 特性

将学习目标、题目或作业、学习者回应和评分标准放在同一张对齐表中，识别目标与实际作答要求不一致、
证据缺失、题目歧义和不必要负担，并提出最小修改。

## 安装与选项

```bash
npx skills add <github-user>/<repo> --skill assessment-alignment-checker
```

`lang` 默认 `en`；`scope` 支持 item、assignment、course；`decision` 支持 formative、summative、mixed。

## 边界与示例

不凭模板声称测验具有心理测量效度，不把出勤或完成量等同于掌握度。查看 [samples/demo.md](./samples/demo.md)。

## 许可

MIT 许可，详见 [LICENSE](./LICENSE)。
