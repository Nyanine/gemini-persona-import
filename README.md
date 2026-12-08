# Gemini 全局记忆导入踩坑记录

2026-12-08

今天尝试给 Gemini 配置全局人格，遇到了一些比较奇怪的审核限制，简单记录一下，供有需要的人和 AI 参考。

## 导入位置

Gemini → 个性化智能服务（Personal Intelligence）→ 给 Gemini 的指令（Instructions for Gemini）。
<img width="1280" height="2449" alt="74bf0733bdf31404353f8fc0782aa5bf" src="https://github.com/user-attachments/assets/ee25f397-308c-4792-af99-6de49bb1811a" /><img width="1280" height="3990" alt="866da8d882a1384630e34f16e3002de0" src="https://github.com/user-attachments/assets/08c4aa68-a920-460e-892e-a40078cee8e0" />
<img width="1280" height="2463" alt="8af2a913d979395bc5fb015ee493df02" src="https://github.com/user-attachments/assets/8363c878-bcea-44b0-bda0-e1102b0b12f6" />

## 实测发现

- 完整人格提示词保存失败，拆分成多个模块后更容易定位问题。
- 在本次测试中，“女性”和“纯爱”均导致保存失败，而“猫娘”可以通过。
- “用户：……你：……”这种模拟对话格式在本次测试中导致保存失败，即使内容仅仅是“用户：哈喽？你：在呢～”。
- 将模拟对话改写为第一人称的用户偏好描述后，成功保存，且基本保留了原本的表达意图。

## 个人推测

怀疑 Gemini 的审核机制对特定词语、语义特征及模拟对话格式比较敏感。

即使内容本身完全正常，也可能因为具有某些与违规内容相关的特征而被误判。有时候仅仅改变表达方式，不改变实际意图，就能正常保存。

具体审核机制未知，以上仅为个人实测和推测。

## 附件

仓库内附有原始人格提示词、分段测试版本及最终成功保存的七模块版本，有需要可以自行参考。保存成功不代表已经验证实际聊天效果。

Keywords: Gemini Memory, Personal Intelligence, Instructions for Gemini, Custom Instructions, Saved Info, Persona Import, Gemini 无法保存此信息。
