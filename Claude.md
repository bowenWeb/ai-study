# Claude CLI 使用指南

## 一、初始化

### /init
初始化当前项目上下文，让 Claude 了解当前代码仓库结构。

常用于：
- 新项目第一次使用 Claude
- 切换到新的代码仓库

---

### /memory
管理 Claude 的长期记忆。

作用：
- 保存用户偏好
- 保存项目规则
- 保存编码规范

示例：

/memory add 项目使用 Vue3 + TypeScript

---

## 二、文件操作模式

### shift + tab
切换文件操作模式。

### 模式说明

#### 默认模式
特点：
- Claude 在修改文件前会询问用户
- 安全模式
- 推荐新手使用
```
? for shortcuts
```

#### 自动模式
特点：
- 自动修改文件
- 不需要用户确认
- 开发效率更高
```
accept edits on
```

#### 规划模式
特点：
- 只讨论方案
- 不会修改任何文件
- 适合需求分析 / 架构设计
```
plan mode on 
````

## 三、编辑器快捷键
- shift + enter: 换行（不发送消息） 需要 Claude CLI 新版本支持
- ctrl + g: 打开编辑器模式
- /tasks ： 查看当前任务列表
- k: 关闭当前服务
- esc : 返回上一层界面


## 四、终端命令
! + command,eg：! npm install

## 五、会话管理
- claude -c : 直接恢复最近一次会话
- /rewind: 回滚到之前的对话状态
- /resume: 恢复之前的对话

## 六、上下文管理
- /compact : 压缩上下文
- /clear : 清空当前上下文

## 七、Hooks
- /hooks : 管理 Claude Hook