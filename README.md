# asy5-angola-json

从 Excel 发票/箱单生成并校验 **ASY5（AGT Angola，安哥拉海关）** 进口申报单和舱单 JSON。

Gerar e validar JSON de declarações aduaneiras e manifestos do **ASY5 (AGT Angola)** a partir de faturas e listas de embalagem em Excel.

Generate and validate **ASY5 (AGT Angola)** customs declaration and manifest JSON from Excel invoices and packing lists.

> **项目状态 / Estado / Status：** 早期阶段。目前整理的是导入 ASY5 前必须通过的校验规则；自动校验脚本正在开发中。
> Fase inicial — regras de validação documentadas; script de validação em desenvolvimento.
> Early stage — validation rules documented; validator script in progress.

---

## 中文

### 解决什么问题

在 ASY5 里录入申报单时，货物项多、发票行多，手工录入容易出错，导入时系统会报各种错误。本项目的做法是：

1. 在 ASY5 里建好申报单表头，导出 JSON；
2. 根据发票和箱单，生成货物项、车辆/设备、集装箱信息；
3. 导入前按下面的规则逐条校验，避免被系统退回。

### 分工

| 由报关员在 ASY5 中手工完成 | 由本工具处理 |
|---|---|
| 程序代码（customsProcedure）、免税/特殊程序 | 货物项：税号、品名、金额、重量、件数、辅助单位 |
| 许可/批文号、随附单证上传 | 车辆/设备逐台信息（车架号、发动机号等） |
| 舱单引用、存放地点、银行、封条、申报人 | 集装箱 FULL 设置与货物项关联 |

### 导入前校验规则

以下规则来自 ASY5 实际返回的报错：

| # | 规则 | 不通过时的系统报错 |
|---|---|---|
| 1 | 税号必须存在于安哥拉税则，系统格式为 8 位税号 + `00` | `A Tarifa '…' não existe` |
| 2 | 有细分子目时必须用最末一级税号，不能用上级码 | — |
| 3 | 税则单位为 `U` 的税号必须填辅助单位，数量 = 该项件数合计 | `A unidade suplementar U é obrigatória` |
| 4 | 每项毛重 ≥ 净重；一箱多货时包装重量按净重比例分摊 | `O peso líquido … deve ser inferior ao peso bruto …` |
| 5 | 货物项金额合计 = 发票总额 | — |
| 6 | 成交地点各项统一，舱单引用不为空，件数和毛重与箱单一致 | — |
| 7 | 按包装代码汇总的毛重必须等于舱单提单毛重 | `waybill has … KGM of package code …` |
| 8 | 包装代码与舱单一致 | — |
| 9 | 提单号、航次号不能有首尾空格 | `Cannot find the waybill …` |
| 10 | 每个集装箱设为 FULL 并关联全部货物项 | — |
| 11 | 存放地点必须等于舱单提单的海关地点 | `A localização da mercadoria no título de transporte é diferente…` |
| 12 | FOB、运费、保险与发票逐分一致 | — |
| 13 | 同税号、同原产国、同程序的货物合并为一项 | — |

**特殊情况：** 集装箱装运车辆申报时，集装箱信息保持系统带出的原样，不设 FULL，只填货物项。

### 税则依据

税号、税率和计量单位以安哥拉 **Pauta Aduaneira 2024** 及 **OGE 2026** 调整为准。发票上的中国 HS 编码只能参考前 6 位，必须换成安哥拉税则中存在的最末一级 8 位税号。

本仓库不附带税则文件，请使用官方发布的版本。

### 计划

- [x] 整理导入前校验规则
- [ ] Python 校验脚本：输入 ASY5 导出的 JSON，输出问题清单
- [ ] Excel 发票/箱单 → 货物项生成
- [ ] 虚构示例数据（不含任何真实客户信息）
- [ ] 舱单核对

### 免责声明

本项目与 AGT（Administração Geral Tributária）无关，不是官方工具。生成的数据导入前请由报关员核对；归类和税号最终以海关认定为准。

---

## Português

### Que problema resolve

Na introdução de declarações no ASY5 com muitos artigos e linhas de fatura, os erros manuais são frequentes e o sistema rejeita a importação. Este projeto:

1. parte do JSON exportado do ASY5 com o cabeçalho já criado;
2. gera os artigos, veículos/equipamentos e contentores a partir da fatura e da lista de embalagem;
3. valida tudo antes da importação, com base nos erros reais devolvidos pelo ASY5 (ver tabela acima).

Principais verificações: código pautal existente e de último nível, unidade suplementar `U` obrigatória, peso bruto ≥ peso líquido, peso bruto igual ao do título de transporte, valores FOB/frete/seguro iguais à fatura, sem espaços no número do conhecimento, localização da mercadoria igual à do manifesto.

Este projeto não é oficial nem está associado à AGT. Os dados devem ser verificados por um despachante antes da importação.

---

## English

### What it does

Entering large declarations into ASY5 by hand is error-prone, and the system rejects imports for many small reasons. This project takes the JSON exported from ASY5, fills in items, vehicles and containers from Excel invoices and packing lists, and validates the result against rules derived from real ASY5 error messages (see the table above): valid last-level tariff codes, mandatory supplementary units, gross ≥ net weight, gross weight matching the waybill, invoice totals, no stray spaces in waybill numbers, and goods location matching the manifest.

Not an official AGT tool. Always have a licensed customs broker review the data before import.

---

## License

MIT
