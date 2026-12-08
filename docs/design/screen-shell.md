# 页面骨架与基础组件

所有菜单页面都用同一套骨架和组件。样式在 `src/styles/88-screen-shell-and-components.css`，放在样式表最后，靠层叠顺序取胜，不写 `!important`。颜色、字号、间距只用 [设计 Tokens](design-tokens.md) 里的变量。

## 页面骨架

```html
<div id="settings" class="scr">
  <div class="panel shell">
    <header class="shell-head">
      <div class="shell-title"><h2>设置</h2><p class="shell-sub">一句话说明这一页</p></div>
      <div class="shell-actions"><button class="ghost small" data-back type="button">返回</button></div>
    </header>
    <nav class="shell-tabs">可选：分页条</nav>
    <div class="shell-body">内容</div>
    <footer class="shell-foot">次要按钮在左，主按钮（.go）在最右</footer>
  </div>
</div>
```

| 部分 | 规则 |
| :--- | :--- |
| `.shell-head` | 标题左对齐，副标题用 `.shell-sub`；返回、关闭这类按钮放 `.shell-actions`。矮屏和手机竖屏收起副标题。 |
| `.shell-tabs` | 可选。横向放不下时横向滚动，不折成两行。 |
| `.shell-body` | 只有这一块会滚动，页眉和底栏一直在屏幕上。 |
| `.shell-foot` | 第一个按钮靠左，其余靠右；只有一个按钮时靠右。主按钮放最后，键盘 `Enter` 默认落在它上面。 |

键盘：骨架里的按钮都能用方向键走到，`Esc` 走页面原来的返回逻辑（`data-back` 或 `KBN_BACK` 里登记的按钮）。

## 已经迁移的页面

| 页面 | 版本 |
| :--- | :--- |
| `help` 说明 | 1.6.0 |
| `settings` 设置 | 1.6.0 |

其余页面在路线图第二、三阶段迁移。迁一页时：把标题和返回放进 `.shell-head`，把原来的 `.row` 按钮行放进 `.shell-foot`，内容放进 `.shell-body`，然后跑 `node tools/audits/ui-audit.mjs`、`node tools/audits/kb-flow-test.mjs` 和截图回归（见下文），有意的版面变化用 `--update` 重写基线。

## Page Frame

`src/styles/89-page-frame.css` 给顶栏下面的资料页定了统一的观感，不改页面结构，只管排版：

| 规则 | 做法 |
| :--- | :--- |
| 位置 | 面板贴着顶栏往下排，上下各留 `--page-gap`（宽屏 24px，窄屏 8px），不再悬在屏幕中间。 |
| 宽度 | `--page-w`：1240px，1680px 以上 1560px，2200px 以上 2000px。 |
| 高度 | 面板至少铺满顶栏下面的高度，主要内容区（排行表、回放列表、武库主体、天魔主体）吃掉剩下的空间，空状态在中间。 |
| 标题 | 标题和红色短线靠左，返回等操作按钮在标题行右边。 |
| 文字 | 说明文字不小于 13px，颜色用 `--page-dim`（比 `--dim` 亮一档）。 |

用上这套框架的页面：排行榜 `lb`、任务 `tasks`、回放 `replays`、武库 `armory`、天魔讨伐 `gboss`、江湖驿站 `community`（好友列表和聊天记录跟着页面高度伸缩）。

另外两类：

- 登录页 `acc` 没登录时是 520px 宽的窄卡片，输入框和登录、注册按钮占满卡片宽度。
- 结算 `end` 和暂停 `pause` 是对局里的浮层：内容居中，主按钮（再战、看回放、返回菜单）一排在上，战局墨卷、分享、战绩这些次要按钮小一号，在分隔线下面一排。

## 基础组件

| 组件 | 写法 | 说明 |
| :--- | :--- | :--- |
| 主按钮 | `.go`（小号加 `.small`） | 一页最多一个 |
| 次要按钮 | `.ghost`（小号加 `.small`） | |
| 危险操作 | `.ghost.ui-danger` | 删除、清空、退出账号 |
| 标签 | `.ui-tag`，强调加 `.is-gold` | 状态、分类、数量 |
| 卡片 | `.ui-card` | 面板里的一块 |
| 列表行 | `.ui-list-row` | 至少 44px 高，手指好点 |
| 空、读取中、出错 | `uiState(kind, text)` 生成的 `.ui-state` | 在 `src/game/05-ui/21-buttons-03-dialogs.js` |

## 顶栏

顶栏分五组：首页、开打、侠客、武库、我的。组按钮去这一组的主页面；鼠标悬停、键盘选中或在触屏上点一下组按钮时展开下拉，里面是组里的其他页面。旧的 `data-nav` 名字都还在下拉里，`navTo('netp')` 这类调用和外部链接照旧能用。当前页面在哪一组，那一组的按钮会亮（`.tn-has-sel`）。

## 截图回归

`tools/audits/ui-audit.mjs` 给每一页记一份版面指纹（主面板、骨架各块、顶栏分组和所有带 id 的可见元素的位置大小）。`tools/audits/screen-snapshot-audit.mjs` 把它和 `tools/audits/screen-snapshots.json` 比，CI 里在 1440×900 中英文和 390×844 中文三档上跑。带 id 的元素只查还在不在（它们的宽度跟着字体走，不同机器不一样）；主面板、骨架各块和顶栏分组还要查位置大小，内容来自服务器的页面（天魔、社区、排行等）除外。

```bash
node tools/audits/ui-audit.mjs ci-ui-1440 1440 900
node tools/audits/ui-audit.mjs ci-ui-1440-en 1440 900 --en
node tools/audits/ui-audit.mjs ci-ui-mobile 390 844
node tools/audits/screen-snapshot-audit.mjs ci-ui-1440 ci-ui-1440-en ci-ui-mobile
```

报错时先看同一个文件夹里那一页的截图。改动是有意的，就加 `--update` 重写基线，和改动一起提交。

## `!important` 的规矩

只有两种情况可以写 `!important`：隐藏类工具规则（`.hidden`、`[hidden]`、`body.offline .tn-online` 这类 `display: none`），和「减少动态效果」等无障碍覆盖。其余都靠选择器和样式表顺序解决。1.6.0 把全部样式里的 `!important` 从 368 处减到 122 处：每删一处都在三档屏幕、所有页面、悬停和键盘选中状态下逐个元素比对过计算后的样式，结果不变才删；另有 37 处所在的规则已经没有任何元素用到。剩下的大多是还没迁到新骨架的页面互相覆盖用的，迁页面时顺手去掉。`tools/checks/style-check.mjs` 卡着上限，新代码不要再加；删掉一些后把它里面的 `MAX_IMPORTANT` 调低。
