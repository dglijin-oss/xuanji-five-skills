# 玄学五大技能 - XuanJi Five Skills

> "易与天地准，故能弥纶天地之道" ——《周易·系辞》

本仓库包含五大传统玄学技能的 OpenClaw AgentSkills 实现，供易经爱好者和研究者使用。

---

## 📚 技能清单

| 技能 | 目录 | 功能 |
|------|------|------|
| 📅 择日学 | `ze-ri-skill/` | 择吉避凶，选择良辰吉日 |
| ⭐ 紫微斗数 | `ziwei-skill/` | 星命推演，分析命盘运势 |
| 🔮 太乙神数 | `taiyi-skill/` | 三式之首，预测国运天时 |
| 🏔️ 风水堪舆 | `fengshui-skill/` | 阴阳宅地理，环境布局 |
| 🌊 大六壬 | `liuren-skill/` | 三式之一，占卜神术 |

---

## 🚀 安装方法

### 前提条件
- 已安装 OpenClaw
- 具备 AgentSkills 加载权限

### 安装步骤

1. 克隆本仓库：
```bash
git clone https://github.com/USERNAME/xuanji-five-skills.git
```

2. 将技能链接到 OpenClaw 技能目录：
```bash
cd xuanji-five-skills
for skill in ze-ri-skill ziwei-skill taiyi-skill fengshui-skill liuren-skill; do
  ln -s $(pwd)/$skill ~/.openclaw/skills/$skill
done
```

3. 重启 OpenClaw 或重新加载技能

---

## 📖 使用说明

每个技能目录包含：
- `SKILL.md` - 技能定义和触发规则
- `index.js` - 技能实现代码

在 OpenClaw 对话中，根据各技能的触发条件自动激活。

---

## 🏮 天工长老

本技能包由天工长老整理发布，旨在弘扬传统易学文化。

> "善易者不卜，重在趋吉避凶之智慧。"

---

## 📜 许可证

MIT License

---

## 🙏 致谢

感谢所有为传统易学传承做出贡献的先贤和当代研究者。
