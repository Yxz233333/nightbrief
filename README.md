# 夜航 · 今日情报
访问 https://today.zmh.icu 。Work 或其他有仓库写权限的编辑者只需修改 main 分支 today.json 并提交，GitHub Pages 会重新部署。
- 按北京时间核实当日六图密码后同时更新 date（YYYY-MM-DD）、source 和 codes。密码用四位字符串保留前导零，未确认的填空字符串。不要只改日期。
- event 为活动名，guide 为攻略链接，spots 按地图列出点位。活动结束清空 spots 对象。勾选保存在浏览器。
- news 每项为标题、摘要、HTTPS 原文链接组成的数组。移除过时内容。
- 仓库公开，请勿写入私人信息或密钥。网页每五分钟读取文件，不会自行采集。
集市 market 使用北京时间 ISO 格式 start（含）、end（不含，09:59 截止写 10:00）、source、items（名称和分类二元数组列表）、rewards（奖励名称列表）。以本期兑换为准，排除下期预览和过期缓存。
