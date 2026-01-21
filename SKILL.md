---
name: obsidian-diary-skill
description: Daily diary generator for Obsidian users. Automatically summarizes your AI conversation history into structured daily journal entries. Use when user asks to create daily summary, "生成日记", "写日记", or "/diary".
---

# 📝 Obsidian Daily Diary Generator

Automatically generate structured daily diary entries by summarizing your AI conversation history. Perfect for Obsidian users who want to track their daily work and achievements.

## Usage

```bash
# Generate today's diary
/diary

# Generate diary for a specific date (if conversation history is available)
/diary 2026-01-15
```

## Features

| Feature | Description |
|---------|-------------|
| **Smart Mode Selection** | Auto-detects if diary exists → creates new or appends |
| **Intelligent Categorization** | Groups tasks by theme (Knowledge, Docs, Daily, Learning, Content) |
| **Incremental Updates** | Multi-run support - adds new tasks without overwriting |
| **Time Period Markers** | Labels tasks with 凌晨/上午/下午/晚间 |
| **Highlight Extraction** | Auto-extracts top 5 achievements of the day |

## Two Operation Modes

| Mode | Trigger | Behavior |
|------|---------|----------|
| **Full Create** | Diary file doesn't exist | Creates complete new diary entry |
| **Incremental Update** | Diary file exists | Appends new tasks, preserves existing content |

## Workflow

### Step 0: Check Existing Diary

1. Check if `[DIARY_DIR]/YYYY-MM-DD.md` exists
2. **If exists**: 
   - Read existing content
   - Note existing task numbers (for sequential numbering)
   - Enter **Incremental Update Mode**
3. **If not exists**: 
   - Enter **Full Create Mode**

### Step 1: Gather Conversation History

1. Access today's conversation summaries (via `conversation_summaries`)
2. Filter conversations by today's date (based on `Created` timestamp)
3. **Incremental mode**: Only filter conversations after last diary update

### Step 2: Categorize Work Content

Organize tasks into categories (adjust based on actual content):

| Category | Emoji | Description |
|----------|-------|-------------|
| **Knowledge Architecture** | 🧠 | Architecture design, vision discussions, workflow optimization |
| **Documentation** | 📚 | README updates, doc reviews, skill installation |
| **Daily Tasks** | 🔧 | Todo checks, content search, card generation |
| **Learning & Exploration** | 💡 | New tool research, skill learning |
| **Content Creation** | ✍️ | Article writing, card production |

**Incremental Mode Special Handling**:
- Task numbers continue from existing (e.g., if 1-5 exist, new starts at 6)
- New tasks in same category append to that category block
- New categories added in appropriate position (before "Today's Highlights")

### Step 3: Generate/Update Diary File

**File location**: `[DIARY_DIR]/YYYY-MM-DD.md`

Default: `99_Archive/Diary/YYYY-MM-DD.md`

#### Full Create Mode Template

```markdown
# 📅 YYYY-MM-DD 日记

## [Category 1]

### 1. [Task Title] (Time Period)
- What was done
- Key outcomes

### 2. [Task Title] (Time Period)
- What was done

---

## [Category 2]

### 3. [Task Title] (Time Period)
- What was done

---

## 📊 今日亮点
- ✅ **Highlight 1**: Brief description
- ✅ **Highlight 2**: Brief description
- ✅ **Highlight 3**: Brief description

---

> One-line summary of today's theme or reflection
```

#### Incremental Update Mode

Merge new content into existing diary:

1. **Task Content**:
   - Append new tasks at end of corresponding category block
   - New tasks use sequential numbering and current time period marker

2. **Today's Highlights**:
   - Preserve original highlights
   - Append new highlights (merge, dedupe, max 5)

3. **One-line Summary**:
   - Replace old summary with new one (reflects full day)

**Incremental Example**:
```markdown
## ✍️ 内容创作

### 1. 发布文章 A (上午)      ← First run
- ...

### 2. 发布文章 B (上午)
- ...

### 5. 优化发布流程 (晚间)    ← Incremental append
- ...
```

### Step 4: Output Confirmation

After completion, report:
- Diary file path
- Number of new tasks added
- Mode used (Full Create / Incremental Update)
- Total accumulated tasks for the day
- Main work themes

## Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| `DIARY_DIR` | `99_Archive/Diary` | Directory for diary files |
| `TIMEZONE` | `UTC+8` | Local timezone |
| `MAX_HIGHLIGHTS` | `5` | Maximum highlights to keep |

## Example Output

**User Input**: `/diary`

**Output (Full Create)**:
```
📝 Daily Diary Generated!

Date: 2026-01-21
Mode: Full Create (新建模式)
Location: 99_Archive/Diary/2026-01-21.md
Tasks: 5 items

Categories:
- 🧠 知识库规划与架构: 2 tasks
- ✍️ 内容创作: 2 tasks
- 🔧 日常任务: 1 task

Highlights: 3 items extracted
Summary: "高效的一天，完成了内容创作与架构优化"
```

**Output (Incremental Update)**:
```
📝 Daily Diary Updated!

Date: 2026-01-21
Mode: Incremental Update (增量更新)
Location: 99_Archive/Diary/2026-01-21.md
New Tasks: +3 items
Total Tasks: 8 items

New Additions:
- ✍️ 内容创作: +2 tasks (#6, #7)
- 💡 学习探索: +1 task (#8) [新分类]

Updated Summary: "多产的一天，内容创作与学习探索双丰收"
```

## Time Period Mapping

| Time Range | Period Label |
|------------|--------------|
| 00:00 - 05:59 | 凌晨 |
| 06:00 - 11:59 | 上午 |
| 12:00 - 17:59 | 下午 |
| 18:00 - 23:59 | 晚间 |

## Notes

1. **Timezone**: Uses local time (default UTC+8)
2. **Conversation Filtering**: Only counts conversations from target day
3. **Highlight Extraction**: Extracts most important achievements (max 5)
4. **One-line Summary**: Concise theme summary of the day
5. **File Naming**: Strictly uses `YYYY-MM-DD.md` format for easy sorting
6. **Incremental Updates**: Multiple runs same day auto-append, never overwrite
7. **Task Numbering**: Sequential across entire day, never duplicate
8. **Period Markers**: Use 凌晨/上午/下午/晚间 to distinguish work periods

## Integration with Obsidian

This skill is designed for Obsidian vault users:

- Diary files are Markdown-native
- Links work with Obsidian's `[[wiki-link]]` syntax
- Categories can be customized to match your vault structure
- Pairs well with daily notes plugins

---

**Made with ❤️ for Obsidian + AI enthusiasts**
