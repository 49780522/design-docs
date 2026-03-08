# 任务管理系统 - React 组件清单

本文档列出所有需要开发的 React 组件，包括 Props 接口和使用示例。

---

## 1. 布局组件

### Layout
主布局组件，包含侧边栏和内容区。

```typescript
interface LayoutProps {
  children: React.ReactNode;
  sidebarCollapsed?: boolean;
  onSidebarToggle?: () => void;
}

// 使用示例
<Layout sidebarCollapsed={false}>
  <KanbanView />
</Layout>
```

### Sidebar
侧边栏导航组件。

```typescript
interface SidebarProps {
  collapsed?: boolean;
  activeItem?: string;
  onItemClick?: (item: string) => void;
}

interface NavItem {
  id: string;
  icon: React.ReactNode;
  label: string;
  badge?: number;
}

// 使用示例
<Sidebar 
  collapsed={false}
  activeItem="kanban"
  items={[
    { id: 'kanban', icon: <BoardIcon />, label: '任务看板' },
    { id: 'team', icon: <TeamIcon />, label: '团队成员' },
    { id: 'stats', icon: <StatsIcon />, label: '数据统计' },
  ]}
/>
```

### Header
顶部导航栏组件。

```typescript
interface HeaderProps {
  title: string;
  viewMode: 'kanban' | 'list';
  onViewModeChange?: (mode: 'kanban' | 'list') => void;
  onSearch?: (query: string) => void;
  onNewTask?: () => void;
  user?: {
    name: string;
    avatar?: string;
  };
}

// 使用示例
<Header
  title="任务看板"
  viewMode="kanban"
  onViewModeChange={setViewMode}
  onSearch={handleSearch}
  onNewTask={openNewTaskModal}
  user={{ name: '小王', avatar: '/avatar.png' }}
/>
```

---

## 2. 任务卡片组件

### TaskCard
看板中的任务卡片组件。

```typescript
interface TaskCardProps {
  task: Task;
  onClick?: (task: Task) => void;
  onEdit?: (task: Task) => void;
  onDelete?: (task: Task) => void;
  draggable?: boolean;
  onDragStart?: (task: Task) => void;
  onDragEnd?: (task: Task, targetColumn: string) => void;
}

interface Task {
  id: string;
  title: string;
  description?: string;
  priority: 'high' | 'medium' | 'low';
  status: 'todo' | 'in-progress' | 'done';
  assignee?: {
    id: string;
    name: string;
    avatar?: string;
  };
  dueDate?: string;
  commentsCount?: number;
  tags?: string[];
}

// 使用示例
<TaskCard
  task={{
    id: '1',
    title: '设计首页原型',
    description: '完成首页UI设计和交互流程图...',
    priority: 'high',
    status: 'todo',
    assignee: { id: '1', name: '小王', avatar: '/avatar1.png' },
    dueDate: '2024-03-09',
    commentsCount: 3,
    tags: ['设计']
  }}
  onClick={handleTaskClick}
  draggable={true}
/>
```

### TaskListItem
列表视图中的任务行组件。

```typescript
interface TaskListItemProps {
  task: Task;
  selected?: boolean;
  onSelect?: (task: Task, selected: boolean) => void;
  onEdit?: (task: Task) => void;
  onDelete?: (task: Task) => void;
  columns?: ('assignee' | 'priority' | 'dueDate' | 'status' | 'actions')[];
}

// 使用示例
<TaskListItem
  task={task}
  selected={selectedTasks.includes(task.id)}
  onSelect={handleSelect}
  onEdit={handleEdit}
  onDelete={handleDelete}
  columns={['assignee', 'priority', 'dueDate', 'status', 'actions']}
/>
```

---

## 3. 看板组件

### KanbanBoard
看板容器组件，管理列和拖拽。

```typescript
interface KanbanBoardProps {
  columns: KanbanColumn[];
  tasks: Task[];
  onTaskMove?: (taskId: string, fromColumn: string, toColumn: string) => void;
  onTaskClick?: (task: Task) => void;
  onAddTask?: (columnId: string) => void;
}

interface KanbanColumn {
  id: string;
  title: string;
  status: 'todo' | 'in-progress' | 'done';
  color?: string;
}

// 使用示例
<KanbanBoard
  columns={[
    { id: 'todo', title: '待办', status: 'todo', color: '#F1F5F9' },
    { id: 'in-progress', title: '进行中', status: 'in-progress', color: '#DBEAFE' },
    { id: 'done', title: '已完成', status: 'done', color: '#D1FAE5' },
  ]}
  tasks={tasks}
  onTaskMove={handleTaskMove}
  onTaskClick={handleTaskClick}
/>
```

### KanbanColumn
看板列组件。

```typescript
interface KanbanColumnProps {
  column: KanbanColumn;
  tasks: Task[];
  onTaskDrop?: (taskId: string) => void;
  onAddTask?: () => void;
  onTaskClick?: (task: Task) => void;
}

// 使用示例
<KanbanColumn
  column={{ id: 'todo', title: '待办', status: 'todo' }}
  tasks={todoTasks}
  onTaskDrop={handleDrop}
  onAddTask={handleAddTask}
/>
```

---

## 4. 列表组件

### TaskList
任务列表容器组件。

```typescript
interface TaskListProps {
  tasks: Task[];
  columns?: ('title' | 'assignee' | 'priority' | 'dueDate' | 'status' | 'actions')[];
  sortField?: string;
  sortDirection?: 'asc' | 'desc';
  onSort?: (field: string) => void;
  selectedTasks?: string[];
  onSelectTask?: (taskId: string, selected: boolean) => void;
  onSelectAll?: (selected: boolean) => void;
  onEditTask?: (task: Task) => void;
  onDeleteTask?: (task: Task) => void;
  pagination?: {
    current: number;
    total: number;
    pageSize: number;
  };
  onPageChange?: (page: number) => void;
}

// 使用示例
<TaskList
  tasks={tasks}
  columns={['title', 'assignee', 'priority', 'dueDate', 'status', 'actions']}
  sortField="dueDate"
  sortDirection="asc"
  onSort={handleSort}
  pagination={{ current: 1, total: 5, pageSize: 10 }}
  onPageChange={handlePageChange}
/>
```

---

## 5. 表单组件

### TaskModal
任务创建/编辑弹窗组件。

```typescript
interface TaskModalProps {
  open: boolean;
  mode: 'create' | 'edit';
  task?: Partial<Task>;
  teamMembers?: { id: string; name: string; avatar?: string }[];
  onClose: () => void;
  onSubmit: (task: Partial<Task>) => void;
  onDelete?: (taskId: string) => void;
}

// 创建任务
<TaskModal
  open={isOpen}
  mode="create"
  teamMembers={teamMembers}
  onClose={closeModal}
  onSubmit={handleCreateTask}
/>

// 编辑任务
<TaskModal
  open={isOpen}
  mode="edit"
  task={selectedTask}
  teamMembers={teamMembers}
  onClose={closeModal}
  onSubmit={handleUpdateTask}
  onDelete={handleDeleteTask}
/>
```

### TaskForm
任务表单组件（在 TaskModal 内部使用）。

```typescript
interface TaskFormProps {
  initialValues?: Partial<Task>;
  teamMembers?: { id: string; name: string; avatar?: string }[];
  onChange?: (values: Partial<Task>) => void;
  onSubmit?: (values: Partial<Task>) => void;
}

// 使用示例
<TaskForm
  initialValues={{ priority: 'medium', status: 'todo' }}
  teamMembers={teamMembers}
  onSubmit={handleSubmit}
/>
```

---

## 6. 筛选组件

### FilterBar
筛选栏组件。

```typescript
interface FilterBarProps {
  filters: {
    status?: string[];
    priority?: string[];
    assignee?: string[];
    dueDate?: 'today' | 'week' | 'overdue' | 'all';
  };
  teamMembers?: { id: string; name: string }[];
  onFilterChange?: (filters: FilterBarProps['filters']) => void;
  onClearFilters?: () => void;
  resultCount?: number;
}

// 使用示例
<FilterBar
  filters={{ status: ['todo'], priority: ['high', 'medium'] }}
  teamMembers={teamMembers}
  onFilterChange={handleFilterChange}
  resultCount={filteredTasks.length}
/>
```

### ViewToggle
视图切换组件。

```typescript
interface ViewToggleProps {
  currentView: 'kanban' | 'list';
  onViewChange: (view: 'kanban' | 'list') => void;
}

// 使用示例
<ViewToggle
  currentView="kanban"
  onViewChange={setCurrentView}
/>
```

---

## 7. 通用 UI 组件

### PriorityBadge
优先级标签组件。

```typescript
interface PriorityBadgeProps {
  priority: 'high' | 'medium' | 'low';
  showLabel?: boolean;
  size?: 'sm' | 'md';
}

// 使用示例
<PriorityBadge priority="high" showLabel={true} size="md" />
// 输出: 🔴 高优先级
```

### StatusBadge
状态标签组件。

```typescript
interface StatusBadgeProps {
  status: 'todo' | 'in-progress' | 'done';
  showLabel?: boolean;
}

// 使用示例
<StatusBadge status="in-progress" />
// 输出: 进行中 (蓝色标签)
```

### UserAvatar
用户头像组件。

```typescript
interface UserAvatarProps {
  user: {
    id: string;
    name: string;
    avatar?: string;
  };
  size?: 'sm' | 'md' | 'lg';
  showName?: boolean;
}

// 使用示例
<UserAvatar user={assignee} size="sm" showName={true} />
// 输出: [头像] 小王
```

### DueDate
截止日期显示组件。

```typescript
interface DueDateProps {
  date: string;
  showIcon?: boolean;
  highlightIfOverdue?: boolean;
}

// 使用示例
<DueDate date="2024-03-09" showIcon={true} highlightIfOverdue={true} />
// 输出: 📅 明天 (红色如果是逾期)
```

### EmptyState
空状态组件。

```typescript
interface EmptyStateProps {
  type: 'no-tasks' | 'no-results' | 'no-data';
  title?: string;
  description?: string;
  actionLabel?: string;
  onAction?: () => void;
}

// 使用示例
<EmptyState
  type="no-tasks"
  title="暂无待办任务"
  description="点击"添加任务"开始创建"
  actionLabel="添加任务"
  onAction={handleAddTask}
/>
```

### Button
按钮组件。

```typescript
interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'ghost' | 'danger';
  size?: 'sm' | 'md' | 'lg';
  children: React.ReactNode;
  icon?: React.ReactNode;
  loading?: boolean;
  disabled?: boolean;
  onClick?: () => void;
  type?: 'button' | 'submit' | 'reset';
}

// 使用示例
<Button variant="primary" size="md" icon={<PlusIcon />}>
  新建任务
</Button>
```

### Modal
通用弹窗组件。

```typescript
interface ModalProps {
  open: boolean;
  title: string;
  children: React.ReactNode;
  footer?: React.ReactNode;
  onClose: () => void;
  size?: 'sm' | 'md' | 'lg';
  closeOnOverlayClick?: boolean;
}

// 使用示例
<Modal
  open={isOpen}
  title="确认删除"
  onClose={closeModal}
  footer={
    <>
      <Button variant="secondary" onClick={closeModal}>取消</Button>
      <Button variant="danger" onClick={handleDelete}>删除</Button>
    </>
  }
>
  <p>确定要删除这个任务吗？此操作不可撤销。</p>
</Modal>
```

---

## 8. 页面级组件

### KanbanView
看板视图页面。

```typescript
// 组合使用
const KanbanView: React.FC = () => {
  const [tasks, setTasks] = useState<Task[]>([]);
  const [filters, setFilters] = useState({});
  
  return (
    <Layout>
      <Header 
        title="任务看板" 
        viewMode="kanban"
        onViewModeChange={switchToList}
      />
      <FilterBar filters={filters} onFilterChange={setFilters} />
      <KanbanBoard 
        tasks={filteredTasks} 
        onTaskMove={handleTaskMove}
      />
    </Layout>
  );
};
```

### ListView
列表视图页面。

```typescript
// 组合使用
const ListView: React.FC = () => {
  return (
    <Layout>
      <Header 
        title="任务列表" 
        viewMode="list"
        onViewModeChange={switchToKanban}
      />
      <FilterBar />
      <TaskList tasks={tasks} />
    </Layout>
  );
};
```

---

## 9. 组件依赖关系

```
KanbanView
├── Layout
│   ├── Sidebar
│   └── Header
│       ├── ViewToggle
│       └── UserAvatar
├── FilterBar
├── KanbanBoard
│   ├── KanbanColumn (x3)
│   │   └── TaskCard (多个)
│   │       ├── PriorityBadge
│   │       ├── UserAvatar
│   │       └── DueDate
│   └── EmptyState (条件)
└── TaskModal
    └── TaskForm
        ├── PriorityBadge
        ├── UserAvatar
        └── DueDate

ListView
├── Layout
├── FilterBar
├── TaskList
│   └── TaskListItem (多个)
│       ├── PriorityBadge
│       ├── StatusBadge
│       ├── UserAvatar
│       └── DueDate
└── TaskModal
```

---

## 10. 开发优先级建议

### 高优先级 (MVP 必需)
1. ✅ Button, Modal
2. ✅ PriorityBadge, StatusBadge, UserAvatar, DueDate
3. ✅ TaskCard, KanbanColumn
4. ✅ KanbanBoard
5. ✅ Layout, Sidebar, Header
6. ✅ TaskModal, TaskForm
7. ✅ KanbanView

### 中优先级 (V1.0)
8. TaskListItem, TaskList
9. ListView
10. FilterBar, ViewToggle
11. EmptyState

### 低优先级 (后续迭代)
12. 拖拽动画优化
13. 高级筛选功能
14. 数据导出组件

---

*组件清单版本: v1.0*  
*技术栈: React + TypeScript + Tailwind CSS*
