# 持仓看板维护
标准 React + TypeScript（Vinext），源码无专属界面编辑器依赖，其他 AI 可以直接修改。
- app/page.tsx: 界面、导入导出、编辑。
- app/globals.css: 响应式设计。
- lib/holdings.ts: 用户提供的 33 项原始持仓，备用价格；未使用后三列。原表市值与四舍五入价格可能略有差异，统一以数量×价格×汇率重新计算。
- app/api/portfolio/route.ts: D1 云端持仓保存，JSON 数据，GET/PUT。
- app/api/quotes/route.ts: 腾讯财经报价代理（GBK解码），ExchangeRate-API 每日参考汇率。
- db/schema.ts 与 drizzle/: 数据库及迁移。

每60秒刷新。免费行情接口无服务保障，可能延迟或不可用。报价时间使用上游原始字段，页面明确区分基础快照和已获取数据。组合涨跌为各标的最近交易日价格变动按当前汇率换算，不含汇兑收益；行情不完整时金额仅覆盖可用标的，组合比例不显示。非交易日使用上游最后报价。汇率按每日源更新，失败时使用明确标注的基础汇率。没有虚构实时数据。

导出 JSON 可重新导入，CSV 用于表格分析。云端记录跨设备，首次保存前从原始数据初始化。私人站点由 Sites 外层访问控制保护，请保留私有权限。

npm run dev / npm run build；发布使用 Sites source workflow。源码由 Sites Git 仓库保存，可供后续 AI 下载继续维护。
