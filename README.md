# arietids.net 个人主页

钟智博（Arietids）的个人主页，Astro 静态站点，中文在 `/`，英文在 `/en/`。

主站展示已批准的个人资料与作品。博客是独立的 Astro 应用，位于 https://blog.arietids.net/，使用独立源码、构建、部署与内容发布流程。两站保持字体、配色、品牌和动效的一致性，通过普通链接互通。

## 运行

需要 Node 22.23.4 或更高版本。

```bash
npm ci                 # 按 package-lock.json 安装依赖
npm run dev:public     # 本地查看，只显示已公开内容（http://localhost:4321）
npm run dev            # 预览模式，待确认内容以虚线框标出
npm run check          # 类型检查与内容 lint
npm test               # 单元测试（公开范围检查、排版规则）
npm run build          # 生产构建到 dist/，运行公开范围检查与中文字体覆盖检查
npm run preview:public # 本地预览 dist/
npm run fonts          # 重新生成中文显示字体子集（新增汉字后运行，见下文）
```

端到端测试使用 Playwright，分两套：

```bash
npx playwright install chromium   # 首次运行；已有 Chromium 时可改用下一行的变量
PLAYWRIGHT_CHROMIUM_EXECUTABLE=/path/to/chromium npm run test:e2e     # 预览版（含待确认内容）
PLAYWRIGHT_CHROMIUM_EXECUTABLE=/path/to/chromium npm run test:public  # 实际部署的 dist/
```

`tests/public.spec.ts` 从 sitemap 遍历公开路由，检查报错、HTTP/网络失败和待确认标记；核验中文字体、首屏及两面头像的字节预算、暂停动效。另有窄屏论文图、翻转打印和主题/动效状态回归。`.github/workflows/ci.yml` 在推送与 PR 时运行类型检查、单元测试与两套端到端测试。Vercel 原生 Git 集成绑定 `Arietids_Net`：分支生成预览，`main` 构建生产版本；生产域名等待 GitHub `check` 检查通过后才切换，不在 GitHub Actions 中另建部署流程。

`tests/smoke.spec.ts` 覆盖首页各区块、主题切换、星图筛选、头像翻转、语言切换、移动端菜单和 axe 检查；`tests/visual.spec.ts` 覆盖 320/390 宽度下各路由的横向溢出、标语原文、分组筛选、详情页星图与引用、详情页和 404 在日夜两种主题下的 axe 检查。

## 内容与公开范围

- 个人资料写在 `src/content/*.yaml`，每条带 `visibility`（public / pending / private）。生产构建只包含已批准公开的内容。
- `visibility` 只控制网页产物，不隐藏公开仓库里的源码；内部材料和未获准公开的个人资料留在仓库之外。
- `npm run review` 列出待确认项，`npm run visibility -- public work:auralis facts:identity.name` 修改状态（`private`、`pending` 同理）。
- `scripts/check-public.mjs` 在构建后检查产物，阻止未批准内容、路由、头像和主题标签进入 `dist/`。比对前会去掉标签、零宽断行并统一横线，所以排版组件拆开的文字也能查出；含汉字的条目从 4 个字起即参与比对。
- 没有公开作品的研究主题不会以标签形式出现。星图上对应的恒星只显示天文名称（如 γ Ari）。

## 两站边界

- 主站：`https://arietids.net/`，中文 `/`、英文 `/en/`，只包含个人资料和作品。
- 博客：`https://blog.arietids.net/`，中文 `/`、英文 `/en/`，技术、学习、研究三个分类，文章在博客项目内管理。
- 每个站点有独立的依赖锁文件、Vercel 项目和生产发布。主站构建不读取博客源码，也不需要博客服务可用。
- 主站旧 `/blog/`、`/notes/`、`/rss.xml` 及其英文路径由 Vercel 永久跳转到博客站。主站的站点地图仅列出主站页面。
- 本地开发使用各自的根路径，无域名分流、反向代理或共享运行服务。主题和动效偏好由每个站点独立保存，首次访问跟随系统偏好。

## 视觉系统

主站保留原有星盘、流星、关于、论文、星图和联系区视觉。

| 位置 | 文件 | 说明 |
| --- | --- | --- |
| 设计变量 | `src/styles/tokens.css` | 日夜两套色板、金色填充、"仪器面板"与卡片两级表面、星尘与经纬网颜色。新主题只需新增一组变量。 |
| 材质与动效 | `src/styles/tokens.css`、`src/styles/base.css` | 细线在高分屏使用 0.5 CSS px（`--hairline`）；三级投影（`--elev-1..3`，近处接触阴影加远处环境阴影）；页眉与菜单为半透明材质；支持 `corner-shape` 的浏览器用连续曲率圆角（`--corner`、`--r-*`）；动效用阻尼弹簧采样成的 `linear()` 曲线（`--spring`、`--spring-snappy`、`--spring-bouncy`），不支持时退回最接近的贝塞尔曲线。广色域屏幕的金色略饱和。 |
| 面板光泽 | `src/scripts/rimlight.ts` | 鼠标经过星图、论文图等面板时，边缘高光转向指针。高光使用遮罩下旋转的渐变层；旋转过渡可由合成线程处理，指针跟随仍有几何读取与样式更新开销。 |
| 全站底层 | `src/components/Cosmos.astro` | 构建时生成的星尘与经纬网，随滚动缓慢漂移（CSS scroll-driven，无脚本）。 |
| 首屏天空 | `src/scripts/sky.ts` | 夜间：星云带、流星（渐细拖尾、余迹、火流星）。日间：以星盘为中心的雷达扫描与回波。`anchor` 指定辐射点元素，`shield` 指定需要保持可读的文字区域。详情页和 404 复用同一脚本。 |
| 星盘头像 | `src/components/Portrait.astro` | 指针倾斜、边缘高光、翻面时可见金边、翻面后刻度环转动一格。 |
| 星图 | `src/lib/aries.ts`、`src/components/Atlas.astro` | 白羊座真实星表与等距圆锥投影；主题按 `themes.yaml` 的 `star` 字段对应到恒星；作品自动排在主题星的轨道上，避开其他恒星和标签。右侧主题列表即筛选器。 |
| 详情页星图 | `src/components/StarPlate.astro` | 从同一张星图裁出的局部，点亮当前作品。 |
| 排版 | `src/lib/typeset.ts`、`src/components/ui/Typeset.astro` | 标题按文字系统（汉字/拉丁）设置字重和字距；连字符复合词不断行；`——`、`: ` 后的副标题降为第二行；汉字标题在"的/及/与"等处给出断行点；日期范围显示为短横线。只影响显示，不改文字。 |
| 页面切换 | `src/scripts/transitions.ts`、`src/layouts/Base.astro` | 跨页 View Transitions：卡片标题过渡为详情页大标题，返回时还原。 |
| 页眉 | `src/components/SiteHeader.astro` | 语言、暂停、主题、菜单为同一组 36 px 圆形控件；当前栏目的标记随滚动沿导航滑动；首屏随页面滚动淡出（scroll-driven）。 |

主站与博客共用 `tokens.css`、`base.css`、主题与暂停开关、图标、天空脚本和面板光泽脚本，两边文件内容保持一致；修改其中之一时同步到另一个仓库。

新增内容不需要手工坐标：作品写进 `work.yaml` 后会自动出现在卡片网格、星图轨道和详情页。新增主题只需在 `themes.yaml` 里用 `star` 指明对应恒星（例如 `Botein · δ Ari`）；作品的 `themes` 和经历的 `work` 只能引用已存在的 id，写错会在构建时报错。

### 中文显示字体

Noto Serif SC 只保留标题、星图标签、移动菜单等展示文字用到的字形（目前约 59 KiB，中文页预加载）。正文使用系统无衬线字体。`npm run build` 检查展示字形是否齐全；缺字时会提示，浏览器会用系统宋体补足。新增展示文字或更改展示字体的适用范围时，同步检查 `scripts/fonts.mjs` 的采集规则，运行 `npm run fonts`（首次下载 25 MB 原字体到 `node_modules/.cache`），提交生成的 `src/assets/fonts/noto-serif-sc.subset.woff2` 和 `src/styles/noto-serif-sc.css`。

检查会读取 WOFF2 的实际字符映射，损坏字体或不实 CSS 覆盖声明会阻止构建。生成时只采集主站公开页面。字体许可随网站发布于 `/fonts/OFL.txt`。

## 性能说明

测量方法与数据见 `CHANGES.md`。要点：

1. 首屏天空分层绘制（`src/scripts/sky.ts`）：静态的星云、星尘和雷达刻度只在尺寸或主题变化时画一次；辐射点光晕和日间雷达扫描交给合成线程；每帧只重画星星、流星和回波。页眉下方的淡出由遮罩完成。离屏、后台标签页、暂停动效时全部停止。
2. 所有无限循环动画都用 transform/opacity 实现，可以在合成线程运行，所在区块离开视口时自动暂停（`[data-loops]`，见 `src/scripts/offscreen.ts`）。入场动画只向后填充（`backwards`）：结束后仍然生效的滤镜动画会把子元素的合成动画拖回主线程。
3. 卡片、按钮、标签和面板不再使用 `backdrop-filter`（背后的天空一直在动，模糊需要每帧重算），改用预先合成的半透明底色；只有页眉保留毛玻璃。
4. "暂停动效"统一由 `src/scripts/motion.ts` 判断，也覆盖主题切换的揭示动画和页面/筛选过渡。

仍待处理：
- 部署：`vercel.json` 设置了旧博客路径跳转、`/_astro/` 长期缓存和几项安全响应头。CSP 需要先为内联脚本生成 hash，并处理大量内联 `style` 属性，尚未启用。
- 内容：论文的英文摘要目前只有 "A survey paper."，会出现在 ScholarlyArticle 结构化数据里，建议本人补充。
