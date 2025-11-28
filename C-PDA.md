# Prompt: 生成一套基于 React 和 antd-mobile 的仓库 PDA 操作流程代码

## 1. 角色与目标

你是一位资深的 React 前端架构师，精通使用 **Custom Hooks** 来构建可维护、可扩展的应用程序。

**你的任务是：**
根据我提供的 PDA 界面截图和业务流程，为我生成一套完整的、模块化的 React 功能代码。这套代码将构成一个仓库**普通收货**的核心操作流程，并严格遵循**页面(View)与逻辑(Hook)分离**的架构模式。

**核心技术栈：**

- **框架:** React
- **语言:** TypeScript
- **UI 库:** antd-mobile v5
- **路由:** react-router-dom v6
- **架构模式:** Custom Hooks for State Management

## 2. 核心架构：页面(View)与逻辑(Hook)分离

为了确保代码的可维护性，所有页面都必须遵循此模式：

- **视图层 (`pages/Feature/index.tsx`):**

  - 这是一个“哑”组件 (Dumb Component)。
  - **只负责 UI 渲染**。它不包含任何业务逻辑、状态（`useState`）或副作用（`useEffect`）。
  - 它通过调用对应的 Custom Hook 来获取所有需要的数据和事件处理函数。
  - **职责：** 组织布局、渲染 `TopNavigator`, `InfoCard` 等 UI 组件，并将从 Hook 获取的数据和函数作为 props 传递给它们。

- **逻辑层 (`pages/Feature/useFeature.ts`):**

  - 这是一个自定义钩子 (Custom Hook)。
  - **负责所有的业务逻辑**。
  - **职责：** 管理所有本地状态 (`useState`)、处理副作用 (`useEffect`)、获取路由参数 (`useParams`)、处理页面跳转 (`useNavigate`)、定义所有事件处理函数（如点击、扫描等），并返回一个包含 `state` 和 `handlers` 的对象供视图层使用。

  请严格遵循以下设计风格，使其与我提供的截图风格保持一致：

- **整体布局:**
  - **主菜单页 (`HomePage`):** 采用**黑色主题背景**，内容区域为深色。
  - **其他业务页面:** 采用**白色/浅灰色主题背景**，内容区域为白色。
- **核心元素:**
  - **按钮 (`Button`):** 主要操作按钮使用蓝色背景（`--adm-color-primary`），圆角矩形，字体为白色。
  - **卡片 (`Card`):** 用于信息展示和列表项，白色背景，带有轻微的圆角和阴影。
  - **底部操作栏:** 在需要固定操作按钮的页面，使用一个**吸底的 `div` 容器**来放置按钮，确保在内容滚动时按钮位置不变。

## 3. 核心页面布局约束 (重要)

所有业务页面都必须遵循一个统一的**三段式布局**：

1.  **顶部固定导航栏 (`TopNavigator`)**: 始终固定在页面顶部。
2.  **中部可滚动内容区**: 自动填充剩余空间，内容溢出时可独立滚动 (`flex: 1; overflow-y: auto;`)。
3.  **底部固定操作栏 (`BottomActionBar`)**: 始终固定在页面底部。

视图层 (`index.tsx`) 负责使用 Flexbox 实现此布局。

## 4. 可复用 UI 组件 (components)

这些是纯粹的展示组件，放置在 `src/components/` 目录下。

- **`TopNavigator.tsx`**: 顶部导航栏。
- **`ScanInput.tsx`**: 扫描输入框。
- **`InfoCard.tsx`**: 信息展示卡片。
- **`BottomActionBar.tsx`**: 底部固定操作栏。

### 4.1 可复用组件 (components)

**a. `TopNavigator.tsx` - 顶部导航栏**
一个封装了 `antd-mobile` 的 `NavBar` 的标准化导航组件。

- **UI:** 统一的应用导航栏样式。
- **Props:**
  - `title: string` - 导航栏标题。
  - `showBack?: boolean` - 是否显示返回按钮，默认为 `true`。
  - `right?: React.ReactNode` - 右侧自定义内容，如图标或按钮。
- **逻辑:**
  - 使用 `useNavigate` from `react-router-dom` 实现返回上一页的功能。
  - 当 `showBack` 为 `false` 时，不渲染返回箭头。

**b. `ScanInput.tsx` - 扫描输入框**
这是一个封装了 `antd-mobile` 的 `Input` 和 `Button` 的复合组件，用于接收 PDA 的扫码枪输入。

- **UI:** 左侧是输入框，右侧是一个带有“扫码”图标的按钮。
- **Props:**
  - `placeholder?: string` - 输入框的提示文字。
  - `onScan: (value: string) => void` - 当用户输入完成（例如按回车或点击扫码按钮）后触发的回调函数，返回输入框的值。
- **行为:** 输入框的值可以通过 `useState` 管理。

**c. `InfoCard.tsx` - 信息展示卡片**
用于在详情页和列表页展示格式化的键值对信息。

- **UI:** 一个 `Card` 组件，内部渲染多行信息。
- **Props:**
  - `title: string` - 卡片的大标题（如入库单号）。
  - `data: { label: string; value: React.ReactNode }[]` - 一个包含多组标签和值的数组，用于展示键值对。
  - `extra?: React.ReactNode` - 显示在卡片右上角的内容（如状态标签）。
- **样式:** `label` 文本为灰色，`value` 文本为黑色。

**d. `BottomActionBar.tsx` - 底部固定操作栏**
一个吸底的容器，用于放置页面主要操作按钮。

- **UI:** 固定在页面底部的 `div`，背景色为白色，有轻微的顶部阴影，内部使用 `Flex` 或 `Grid` 布局来排列按钮。
- **Props:**
  - `children: React.ReactNode` - 接收一个或多个 `Button` 组件。

## 5. 页面与流程拆解

请为以下每个功能模块生成 `index.tsx` (视图) 和 `use[PageName].ts` (逻辑) 两个文件。

---

### a. 系统主菜单 (HomePage)

- **`pages/HomePage/useHome.ts` (逻辑层):**

  - 使用 `useNavigate`。
  - 定义一个 `handleNavigateToInbound` 函数，用于跳转到 `/inbound-list`。
  - 返回 `{ handleNavigateToInbound }`。

- **`pages/HomePage/index.tsx` (视图层):**
  - 调用 `useHome()` 获取 `handleNavigateToInbound`。
  - 渲染黑色背景、`TopNavigator` 和 "普通收货" 等按钮。
  - 将 `handleNavigateToInbound` 绑定到 "普通收货" 按钮的 `onClick` 事件。

---

### b. 普通收货列表页 (InboundListPage)

- **`pages/InboundList/useInboundList.ts` (逻辑层):**

  - 使用 `useState` 管理 `inboundList` (完整列表) 和 `searchTerm` (搜索词)。
  - 使用 `useNavigate`。
  - 提供 mock data 用于初始化 `inboundList`。
  - 定义一个 `handleScan` 函数，用于更新 `searchTerm`。
  - 定义一个 `handleCardClick(id)` 函数，用于跳转到详情页 `/inbound-detail/${id}`。
  - 计算并导出一个 `filteredList`，它是根据 `searchTerm` 过滤后的结果。
  - 返回 `{ filteredList, handleScan, handleCardClick }`。

- **`pages/InboundList/index.tsx` (视图层):**
  - 调用 `useInboundList()` 获取 `{ filteredList, handleScan, handleCardClick }`。
  - 渲染**三段式布局** (`TopNavigator`, 中间滚动区)。
  - 在中间区域渲染 `ScanInput`，并传入 `onScan={handleScan}`。
  - 遍历 `filteredList`，为每一项渲染一个 `InfoCard`，并将其 `onClick` 事件绑定到 `() => handleCardClick(item.id)`。

---

### c. 入库单详情页 (InboundDetailPage)

- **`pages/InboundDetail/useInboundDetail.ts` (逻辑层):**

  - 使用 `useParams` 获取单据 `id`。
  - 使用 `useState` 和 `useEffect` 来根据 `id` 模拟获取并存储 `detailData`。
  - 使用 `useNavigate`。
  - 定义 `handleStartReceiving` 函数，用于跳转到收货作业页 `/receiving/${id}`。
  - 返回 `{ detailData, isLoading, handleStartReceiving }`。

- **`pages/InboundDetail/index.tsx` (视图层):**
  - 调用 `useInboundDetail()` 获取 `{ detailData, isLoading, handleStartReceiving }`。
  - 渲染**三段式布局**。
  - **中部:** 根据 `detailData` 渲染详情卡片和按钮。可以显示一个加载状态。
  - **底部:** 渲染 `BottomActionBar`，并将 "开始收货" 按钮的 `onClick` 绑定到 `handleStartReceiving`。

---

### d. 收货作业页 (ReceivingPage)

- **`pages/Receiving/useReceiving.ts` (逻辑层):**

  - 使用 `useParams` 获取 `id`。
  - 使用 `useState` 管理页面数据，如 `inboundInfo` (单据信息) 和 `progress` (收货进度，例如 `{ currentSku: 0, totalSku: 10, currentQty: 0, totalQty: 1038 }`)。
  - 使用 `useEffect` 模拟加载 `inboundInfo`。
  - 定义 `handleScan(scannedCode)` 函数，该函数包含更新 `progress` 状态的逻辑。
  - 返回 `{ inboundInfo, progress, handleScan }`。

- **`pages/Receiving/index.tsx` (视图层):**
  - 调用 `useReceiving()` 获取 `{ inboundInfo, progress, handleScan }`。
  - 渲染**三段式布局**。
  - **顶部:** `TopNavigator`。
  - **中部:** 渲染单据上下文信息 (来自 `inboundInfo` 和 `progress`) 和 `ScanInput` (传入 `onScan={handleScan}`)。
  - **底部:** 渲染 `BottomActionBar`，包含 "查看已收" 和 "自动生成托盘" 按钮。

## 6. 任务执行

请严格按照上述**页面与逻辑分离的架构**，一步一步地为我生成所有 `components`, `pages/Feature/index.tsx` 和 `pages/Feature/useFeature.ts` 文件的完整 `tsx` 和 `css` 代码。确保代码清晰、可运行，并包含必要的注释和数据模拟。

- **文件组织**
  ```
  src/
  ├── components/
  │   ├── Layout/
  │   ├── Header/
  │   ├── TabBar/
  │   └── [ComponentName]/
  ├── pages/
  │   └── [PageName]/
  ├── styles/
  │   └── global.css
  └── index.jsx
  ```
