# SRG 协议采用指南

[项目首页](../README.md#zh-cn) · [项目保护协议](SRG-1.0.md) · [平台投诉代办协议](StopAIReGame-Agency-1.0.md) · [AI 训练声明](#training) · [许可对照](#comparison) · [English](#english)

## 按需要选用

| 你的目的 | 选择 | 采用方式 |
| --- | --- | --- |
| 防止他人未经授权使用 AI 反编译、重制或修改你的项目 | [SRG 1.0 项目保护协议](SRG-1.0.md) | 在自己的项目中使用协议页的采用声明并附全文或版本链接，可只发行成品 |
| 已有开源许可，想明确 AI 训练意愿 | [独立 AI 训练声明](#training) | 按代码、数据和素材分开写，先核对已有许可 |
| 委托 StopAIReGame 跟进平台投诉 | [平台投诉代办协议 1.0](StopAIReGame-Agency-1.0.md) | **另行明确声明采用**，双方私下核验权限与期限，受托方确认接受后办理 |

三项可以分别选用。仅引用、托管或介绍协议不会使项目自动采用，也不会授予任何投诉代理权。本仓库提供可供权利人自行采用的文本。可以原样复制和随项目附带，改写时请更名并标明改动，以免与原版本混淆。

### 闭源游戏怎么用

1. 在正式发行页、安装程序或用户协议中写明项目、版本、开发商和适用范围，附上 [SRG 1.0 采用声明](SRG-1.0.md#notice)。在用户取得许可前突出提示限制，在需要时取得明确同意。采用预拟条款时，请留意[《民法典》第四百九十六条、第四百九十七条](https://www.zjsxfj.gov.cn/art/2025/1/17/art_1644015_58813542.html)对提示说明及条款效力的规定。
2. 单独列出第三方引擎、依赖和素材的许可证。使用 SRG 无需公开源码，已有的第三方义务仍须履行。
3. 给外部组织授权时，写清允许反编译、重制、修改中的哪些行为。允许使用 AI 时一并明示。仅授权维护不包含 AI 权限。

**常见判断**　开发商可以在有权处理的范围内使用 AI 修复代码。外包组织拿到修改许可但未获得 AI 许可时，只能在许可范围内采用非 AI 方式修改。其他人即便全程手工、无偿发布，也不会由此获得重制许可。StopAIReGame 的监测优先级和学习项目豁免只决定是否跟进线索，不改变权利人授予的权限。

<a name="training"></a>

## 开源项目如何约定 AI 训练

**是否允许训练由有权作出许可的开发者自行决定。** 项目可继续使用自己的开源许可证，无需采用 SRG 或委托代办，即可单独说明模型训练、继续训练和微调的条件。请将声明放在其适用的目录或发布页，明确覆盖的版本、文件和权利范围。下列文字三选一，可按实际情况调整。

**允许训练**

```text
开发者允许将本声明覆盖的内容用于 AI 模型训练、继续训练和微调。
使用者仍须遵守适用的许可证和第三方权利要求。
```

**事先授权**

```text
在依法需要开发者许可且尚未获许可的范围内，将本声明覆盖的内容用于
AI 模型训练、继续训练或微调，须事先取得开发者的明确授权。
```

**禁止训练**

```text
在开发者有权限制的范围内，禁止将本声明覆盖的内容用于 AI 模型训练、
继续训练或微调。本声明不撤销已有有效授权，不限制法定权利。
```

未选择时，SRG 不推定开发者许可或禁止训练。训练许可、开发时使用 AI 的许可、反编译或修改项目的许可彼此独立。

**已有开源许可时请先核对范围。** 后加的声明不能单方面收回已经有效授予的权限。如果原许可已经允许相应用途，开发者可表达不希望用于训练的意愿，但不能据此保证该限制对原许可使用者生效。对同一份内容同时提供宽松许可与限制性许可时，也要考虑使用者可依宽松许可行事。

如果代码开源而美术、音乐等素材另有权利归属，请分别标明。希望限制自有素材时，可只对这些素材采用 SRG 或训练声明。不要把 SRG 直接附加到受 GPL 等禁止额外限制的代码上，也不要将受到此类限制的整体版本标为符合 [OSI 开源定义](https://opensource.org/osd) 的开源版本。

<a name="comparison"></a>

## 与常见许可对照

**MITNC-1.0 和 MIT-NC 在这里指不同文本。** 前者指 the-shop 的 MIT + NO CLAUDE，后者选取一份限制商业用途的项目自定义文本。判断权限时应阅读对应版本全文。

| 文本 | 源码与分发 | 修改和 AI 使用 |
| --- | --- | --- |
| [MIT](https://opensource.org/license/mit) | 无普遍公开源码义务，分发时依条款保留版权和许可声明 | 广泛许可修改、分发和商用，正文没有专门的 AI 条款 |
| [MITNC-1.0](https://github.com/the-shop/mitnc/blob/main/versions/MITNC-1.0/LICENSE) | 未要求公开源码，转授和提供材料受排除条款约束 | 针对特定企业及其关联方和系统设限，独立使用者的工具选择另有规定 |
| [MIT-NC 非商用变体](https://github.com/UCLA-Trustworthy-AI-Lab/Synthony/blob/main/LICENSE.md) | 本表所引版本不要求公开源码，限制商业用途 | 在许可范围内允许非商业修改，未专门区分 AI 与人工修改 |
| [GPL 3.0](https://opensource.org/license/gpl-3.0) | 分发目标代码时须按第 6 节履行对应源码义务 | 允许修改及商用，第 7、10 节限制附加条件 |
| [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode.zh-hans) | 可依条件非商业分享原作。[CC 不建议用于软件](https://creativecommons.org/chooser/) | 允许为非商业目的制作改编版本，禁止分享改编版本 |
| [SRG 1.0](SRG-1.0.md) | 可闭源发行，不额外授予再发行或商用权 | 仅开发商和明确授权的组织可在权限内操作。组织使用 AI 须另获明确授权，训练单独约定 |

## 在中国地区办理平台投诉时

- **核实受托人。** 公开采用声明可记录权利人的授权意愿。采用书面委托时，应按[《民法典》第一百六十五条、第一百七十三条](https://www.zjsxfj.gov.cn/art/2025/1/17/art_1644015_58813542.html)核对实际代理人、事项、权限、期限、签章及终止情况。可使用[私下确认清单](StopAIReGame-Agency-1.0.md#confirmation)。
- **先查权利。** 确认哪些受保护内容被使用、对方是否另有许可，以及是否适用法定例外。参见[《著作权法》第二十四条、第二十六条、第二十九条](https://www.ncac.gov.cn/xxfb/flfg/flfg_532/202103/t20210309_50530.html)和[《计算机软件保护条例》第六条、第十六条、第十七条](https://enipc.court.gov.cn/zh-cn/news/view-407.html)。
- **先查证据。** 平台通知可能需要真实身份、具体链接和初步证据，也可能转送被投诉方。错误通知可能引发责任。参见[《民法典》第一千一百九十五条、第一千一百九十六条](https://www.zjsxfj.gov.cn/art/2025/1/17/art_1644015_58813542.html)及[《信息网络传播权保护条例》第十四至十七条、第二十四条](https://fgw.sh.gov.cn/ys-zscq-1.1.15/20241031/157d5c25deea43e68d9f213110d9b0a8.html)。

上述文本是通用范本。具体效力取决于权利归属、合同订立方式、适用法律与平台要求。正式使用前，建议由熟悉项目和相关地区法律的专业人士核对。

---

<a name="english"></a>

## Adoption guide

- **Prevent unauthorized AI-assisted decompilation, remakes and modifications.** The [SRG 1.0 Project Protection Agreement](SRG-1.0.md#english) can cover a closed-source release. Only the developer and expressly authorized organizations may decompile, remake or modify covered material. The developer may use AI. An authorized organization needs explicit AI permission as well.
- **AI training.** Developers can state their training policy independently, including for an open-source project. Specify the files, versions and rights covered. Existing licenses and statutory rights still apply. Where those rights already allow a use, a later notice may express a preference without imposing an enforceable ban. Restrictions on modifications are incompatible with the [Open Source Definition](https://opensource.org/osd).
- **Platform complaints.** Only separate, express adoption of the [StopAIReGame Platform Complaint Agency Agreement 1.0](StopAIReGame-Agency-1.0.md#english) grants authority. Verify the actual parties and scope privately before the agent accepts and acts. The appointment excludes litigation and other legal proceedings.

### Optional AI training notices

Choose one for material you have authority to license. Training permission is independent of permission to modify a project using AI. If no notice is chosen, SRG adds no training condition.

| Choice | Suggested notice |
| --- | --- |
| Allow | The developer permits training, continued training and fine-tuning on the covered material, subject to applicable licenses and third-party rights. |
| Require permission | Where the developer's permission is required and has not already been granted, obtain express permission before training, continued training or fine-tuning on the covered material. |
| Prohibit | To the extent the developer may lawfully restrict this use, training, continued training and fine-tuning on the covered material are prohibited. Existing grants and statutory rights remain intact. |

These templates may be copied verbatim and distributed with a project. Rename modified versions and identify changes. Publishing the templates here does not adopt them for this repository. Check the actual rights, applicable law and platform requirements before relying on them.
