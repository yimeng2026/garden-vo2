# 预注册（FCF 版）· G2 VO₂ 动态开关

> 本模板是 [garden-fcf](https://github.com/yimeng2026/garden-fcf)
> `falsifiable-claim-v1` schema 的 G2 线预填版：把本线主指标与零模型
> 预填为机器可读格式；提交前删除未用字段、写定占位门槛。

```json
{
 "claim_id": "G2-vo2-mechanism-triple",
 "statement": "VO₂ 器件阻变机制可由三项独立检验定性；三项不一致时输出混合机制",
 "main_metric": {
  "name": "三项检验指向一致性",
  "direction": "higher_better",
  "threshold": "三项全部一致方可定性"
 },
 "zero_model": {
  "type": "other",
  "definition": "空白伪器件（无 VO₂ 同版图）重复同一脉冲流程",
  "params": {
   "blank_device_n": 5
  }
 },
 "stop_conditions": [
  "三项检验矛盾且无法收敛",
  "自加热烧毁率超预注册上限"
 ],
 "research_phase": "Confirmatory",
 "verdict": "未运行",
 "evidence": [
  {
   "name": "占位（实测未开始）",
   "sha256": "0000000000000000000000000000000000000000000000000000000000000000"
  }
 ]
}
```

## 使用规则
1. 提交（commit）即锁定；判定只对照本 JSON。
2. Exploratory 阶段数据不得用于阶段门晋级或专利实施例。
3. 判 null 结果同步登记到 garden-null-registry（H9）。
