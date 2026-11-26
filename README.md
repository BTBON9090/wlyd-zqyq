# 万联易达 · 政企园区客户端

本仓库是采购客户与园区企业使用的 React、TypeScript、Vite 前端，包含首页、账号、企业服务、集采商城和个人中心。供货方在[供应商端](https://github.com/BTBON9090/gysd)办理入驻、发布商品和处理发货。运营审核由联调环境中的运营端承接。

## 本地运行和部署

要求 Node.js 22.12 或以上，推荐使用 `.nvmrc` 指定的 Node 24。

```bash
npm ci
npm run dev               # http://127.0.0.1:5174
npm run build:preview     # 验收原型，输出 dist-preview/
npm run preview:demo      # http://127.0.0.1:4174
npm run build             # 普通 API 版本，输出 dist/
npm run preview           # http://127.0.0.1:4173
```

项目使用 BrowserRouter。静态部署需将页面路径回退到 `index.html`，子目录部署应设置 `DEPLOY_BASE=/client/` 并配置对应回退规则。开发服务器可用 `API_PROXY_TARGET` 将 `/api` 转发至配套服务。部署细节见 [部署说明](docs/DEPLOYMENT.md)。

| 模式 | 启用方式 | 数据来源 |
| --- | --- | --- |
| 独立原型 | 默认 `npm run dev` 或 `npm run build:preview` | 加载验收面板及本地演示数据。商品、购物车、订单和账号状态由客户端自己管理。 |
| 共享演示 | 开发或预览时设置 `VITE_SHARED_API=1` | 集采商品与订单使用同源 `/api/shared`。通过 URL 的 `park` 参数选择园区并存于会话，缺省为 `park-lingang`。 |
| UAT 联调 | 构建时设置 `VITE_UAT_API=1` | 登录、园区、个人云端资料、集采商品和订单走同源 `/api/shared`。联调环境通常将客户端部署在 `/client/`，运营端部署在 `/operations/`。 |
| 普通 API | 默认 `npm run build`，或开发时设置 `VITE_DATA_MODE=api` | 使用 `VITE_API_BASE_URL`，默认 `/api`。集采商品及订单可读取，普通 API 的创建和订单操作等待相应交易接口接入。 |

供应商端独立原型也维护自己的浏览器数据。两端独立演示数据互不自动同步。UAT 使用外部共享服务和对应的账号、园区与交易数据，具体入口及配置见 [环境示例](.env.example)、[Vite 配置](vite.config.ts) 和 [UI 同步说明](docs/UI-SYNC.md)。

## 双端如何串通

以下 UAT 接口路径省略 `/api/shared` 前缀。请求和功能的实现入口位于供应商端及本仓库源码中，服务端、数据库和运营端由外部联调环境提供。

### 账号、主体与园区

1. 供应商从工作台选择集采供应商或企业服务商，填写并提交入驻资料，运营审核后使用相应供应商身份进入经营页面。供应商可申请加入园区，审核通过后在该园区供货。供应商切换主体时，请求携带当前 `X-Supplier-Id`。
2. 两端 UAT 使用 `/auth/session` 读取当前账号，通过共享服务的登录和退出接口维护会话。写请求携带会话返回的 `X-CSRF-Token`。客户端由 [UAT 会话](src/uat/UatSessionProvider.tsx) 和 [请求封装](src/uat/api.ts)管理。
3. 供应商点击「切换园区客户」或「查看园区客户端」后，必要时先通过 `POST /me/parks/:parkId/join` 让个人账号加入目标园区，再将 `currentParkId` 写入 `/me/state/preferences`，进入 `/client/?park=<园区ID>` 或配置的客户端地址。客户端 UAT 从服务端会话获取当前园区。
4. 客户端也可选择所在园区。切换时先处理未保存的云端资料，再加入园区、保存偏好并刷新会话。购物车按园区保存，商品及集采订单按当前园区请求。[园区切换](src/uat/BuyerDataControls.tsx) · [购物车](src/features/procurement/cart.ts)
5. 购物车、地址、偏好、入驻资料和个人资料通过 `/me/state/:key` 保存，写入携带 `value` 和 `version`。同一项写操作串行，发生 409 冲突时保留本次编辑，供用户选择处理。切换账号会清理旧会话的状态和缓存。[云端状态](src/uat/cloudState.ts)

### 商品从发布到展示

供应商在商品管理中填写 SKU、品牌、详情和各园区的税率、报价、起订量、递增量、库存与货期，提交园区上架审核。商品资料变更和调价保留待审核版本，生效版本用于在售展示，各园区的上下架状态独立。

客户端 `/procurement` 通过 `GET /products?parkId=<园区ID>` 读取公开目录。商品 `id` 用于关联购物车及订单行，`supplierId` 标识供货方，`parkId` 标识适用园区。公开模型包含生效价格、税率和数量限制，成本、毛利与待审资料由供应商侧管理。共享服务需按园区和上架状态过滤商品。[集采 Gateway](src/features/procurement/gateway.ts) · [公开商品模型](src/features/procurement/model.ts) · [集采数据说明](docs/集采商城交接.md)

### 采购、发货与签收

| 阶段 | 客户端 | 供应商端及共享服务 |
| --- | --- | --- |
| 选品结算 | 在商品详情或购物车选择商品。购物车按 `supplierId` 分组，确认页面一次结算一家供应商，并检查数量、库存、地址和云端同步状态。 | 商品数据关联供货主体和园区，服务端负责校验归属、价格及库存。 |
| 提交订单 | 通过 `POST /orders` 提交商品和收货信息。UAT 请求携带 `Idempotency-Key`，成功后进入个人中心集采订单，并刷新商品和订单。 | 供应商通过 `GET /supplier/orders?scope=current` 查看本主体订单，订单保留交易快照。 |
| 支付发货 | 客户通过 `GET /orders` 查询订单。UAT 使用 `simulatePayment` 动作模拟支付，也可取消待支付订单。 | 待发货时供应商通过 `POST /supplier/orders/:id/ship` 提交物流与各订单行的发货数量，支持分批发货。 |
| 客户签收 | 根据发货记录通过 `POST /orders/action` 提交签收动作。 | 两端通过订单 ID 和发货批次读取同一笔交易的状态。 |

前端实现见 [购物车分组](src/features/procurement/cartGroups.ts)、[确认采购页](src/features/procurement/CheckoutPage.tsx)、[订单接口](src/features/procurement/orders/gateway.ts) 和 [集采订单页](src/features/procurement/orders/ProcurementOrders.tsx)。普通 API 构建的订单写操作目前未接入，UAT 的支付动作属于模拟。

### 企业服务与经营模块

客户端 `/services`、服务详情及需求申请使用各模式的服务 Gateway。独立原型可使用样例完成申请，普通 API 模式使用 `/services` 和 `/service-requests` 等接口。UAT 服务目录使用界面示例，服务申请和供应商服务订单目前没有跨端交易接口。[服务 API](src/lib/api.ts)

供应商的服务、案例、服务订单、合同、售后、发票、钱包状态和评价在 UAT 继续保存在浏览器中，客户端部分个人中心经营内容也使用示例。UAT 集采、账号和园区使用共享接口，真实支付、结算、合同和履约等能力需要相应业务服务配合。[API 契约](docs/API_CONTRACT.md)

## 主要页面与代码

| 页面 | 路径 |
| --- | --- |
| 首页 | `/` |
| 企业入驻 | `/onboarding` |
| 企业服务、详情和申请 | `/services`、`/services/:serviceId`、`/services/:serviceId/order` |
| 集采商城、商品详情 | `/procurement`、`/procurement/:productId` |
| 购物车和确认采购 | `/procurement/cart`、`/procurement/checkout` |
| 个人中心和集采订单 | `/account`、`/account/orders/procurement` |

顶栏提供登录、注册和找回密码弹窗。页面与路由在 `src/app/` 和 `src/features/`，共享组件在 `src/components/`，常规 API 和模型在 `src/lib/`，UAT 会话与云端状态在 `src/uat/`，原型数据与验收工具在 `src/dev/`。

首页使用 V4 方案，运营内容默认读取 `public/content/homepage.json`，可通过 `VITE_HOMEPAGE_CONTENT_URL` 指向内容接口。品牌、园区名称、客服电话和备案信息等变量见 `.env.example`。主题变量在 `src/styles/tokens.css`，通用控件在 `src/styles/controls.css`，字体和图片分别位于 `public/fonts/` 与 `public/media/`。

独立原型的验收面板支持切换账号、校验项、主题和失败状态。演示验证码为 `123456`，演示邀请码为 `PARK2026`，不会实际发送短信。演示会话及申请使用浏览器会话存储，部分偏好和购物车使用本地存储。正式构建不包含验收面板，构建脚本会检查演示标记。

## 验证

```bash
npm run ui:check
node scripts/check-preview-adapters.mjs
node scripts/check-account-workflows.mjs
node scripts/check-procurement.mjs
node --test scripts/account-presentation.test.mjs scripts/test-cart-groups.mjs scripts/test-supplier-orders.mjs
npm run build
npm run build:preview
```

双端 UAT 验收可依次使用供应商、运营和采购账号，在同一园区完成商品提交与审核、客户下单与模拟支付、供应商分批发货、客户签收，并切换园区与供应商检查可见范围。两端原型的 UI 基线和历史验收结果见 [UI 同步说明](docs/UI-SYNC.md)。

设计与业务资料见 [设计系统](docs/DESIGN_SYSTEM.md)、[开发计划](docs/DEVELOPMENT_PLAN.md)、[集采商城交接](docs/集采商城交接.md) 和 [验收记录](docs/ACCEPTANCE.md)。
