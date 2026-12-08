# 可复制的台账模板

只创建当前任务需要的表；CSV/JSON/Markdown 均可。ID 稳定，文献显示编号单列维护。

## 文献与筛选表

```text
source_id,doi,title,authors,year,version,zotero_key,pdf_path,identity_checked,screening_status,reason,fulltext_status
```

`screening_status`：core/background/pending/excluded。补充文件链接到同一 source_id，不冒充独立研究。

## 页级事实卡

```yaml
claim_id: C001
source_id: S001
location: {pdf_page: null, printed_page: null, figure: null, table: null}
quote: ""
sample: ""
preparation_and_activation: ""
metric: ""
original_value: null
original_unit: ""
mass_basis: ""
conditions: {temperature: null, pressure: null, time: null, cycles: null, retention_baseline: null}
evidence_type: measured # calculated / extrapolated / inferred / author_proposal
normalized_value: null
conversion: null
supported_claim: ""
not_supported: ""
verification_status: pending
manuscript_anchor: "section + opening words; not paragraph index alone"
```

## 论断证据矩阵

```text
manuscript_anchor,claim,claim_ids,comparison_group,conditions_comparable,evidence_strength,conflicts,revision,unresolved
```

## 面板来源与布局表

```text
review_figure,panel,source_id,source_figure,source_pdf_page,panel_purpose,original_path,crop_box,processed_path,transformation,data_method,license_or_permission,caption_conditions
```

`data_method`：原图裁剪/原始数据重绘/表格重绘/曲线数字化/自绘示意。`transformation` 记录裁剪、标号替换、单位换算和重排。最终图的布局配置另存画布、坐标、间距与缩放比例。

## 编号与修订表

```text
source_id,old_number,new_number,first_citation_anchor
```

```text
change_id,document_version,anchor,before,after,evidence_or_reason,format_touched,verification_done
```

## 简洁交付说明

```text
输入版本：
输出文件：
本次完成：
数据/图源检查范围：
格式检查范围（结构 / 渲染总览 / 正常尺寸逐页）：
未解决事项（具体缺口及所需证据）：
未核实声明（如仅摘要 / 仅书目 / 近似数字化）：
```
