# 答题网站改造实战复盘

- **项目仓库地址**：https://github.com/kimihamanbo/homework-cpp-http-quiz-web
- **完成分支**：feat-answer-card
- **作者姓名 / 学号**：喻楷轩/20264062

### 1. 我做了什么？
- **改动目标**：刷新网页答案不丢失

- **修改前后效果对比**：![这怎么展现啊](https://gitee.com/kimiha/kskbl/raw/master/image/77d75b3793755051f2b7e6576013a671.png)

  ![请输入文本](https://gitee.com/kimiha/kskbl/raw/master/image/20261213191542.png)


### 2. AI 做了什么？我做了什么？
- **我给 AI 的关键提示词**：

  > 给答题页加刷新不丢答案：把 questions、answers、currentIndex 存进 localStorage，键名 quiz-progress，在选项 change 和 goToQuestion 里各更新一次；页面加载先读存档，用现有 isValidQuiz 校验，过了就直接 showView('quiz') 再 renderQuestion()，不许再 fetch /api/quiz；每题存的选项要核对该题 options 还在不在，不在就把那题答案清成 null；交卷成功和点再来一组时清掉存档，只改 public/js/quiz.js，不要顺手重构

  另外先让它只出计划不动手：「先别改代码，告诉我现在切题和记答案分别在哪个函数，数据怎么进 state，你打算把这五条改在哪几处，等我确认」

- **AI 改了哪些文件**：只改了 `public/js/quiz.js`，新增三个函数——`saveProgress()` 把 questions、answers、currentIndex 写进 localStorage，`readProgress()` 读回来并用 `isValidQuiz` 加选项核对做校验，`clearProgress()` 清档；然后在选项 change 监听和 `goToQuestion()` 里各调一次 `saveProgress()`，在 `resetForNewRound()` 和 `submitQuiz()` 成功分支里各清一次档，最后把文件末尾的 `loadQuiz()` 改成先试 `readProgress()` 再决定走哪条路

- **我踩的坑 / 驳回的建议**：
  1. 一开始以为改完要停服务再 `run.bat` 一遍，其实静态文件每次请求都从磁盘读、响应头还带着 `Cache-Control: no-store`，刷新页面就能看到新代码

### 3. 我怎么验证它是对的？
- **用到的命令**：`git status` / `git diff` / `git add` / `git commit` / `git push`

- **测试步骤**：
  1. 正常答一轮并交卷，确认出分、逐题回顾和解析都正常
  2. 答到第 3 题时按 F5 强刷，应该还停在第 3 题，前两题的答案还在
  3. 在几个题号之间来回跳再刷新，答案和当前题号都该原样还原
  4. 全部答完交卷后再刷新，应该是干净的新一轮
  5. 点「再来一组」再刷新，同样是新一轮，不会掉回上一轮

- **我能讲清的关键代码**：
  - `readProgress()` 里 `state.answers = saved.questions.map(...)` 那句：每道题都拿存下来的答案去 `question.options` 里核一遍，不在就填 null，避免题库改动后答案和题目错配
  - `saveProgress()` 开头那句 return：正在提交或已经交卷就不许再写存档，免得交完卷又被写回旧进度
  - 文件末尾 `if (readProgress())` 那段：读得到就直接 `showView('quiz')` 加 `renderQuestion()`，读不到才走 `loadQuiz()` 重新请求题目

### 4. 收获
- **这次最难的一个点**：不是写 localStorage 那几行，是想清楚「存档到底要存什么」——题目是后端随机抽的，只存答案等于存了一堆对不上的东西，必须把 questions 一起存下来
- **重做一次我会怎么改**：先把 state 里每一样是谁在写、谁在读列清楚，再定清档的时机（交卷、再来一组），最后才动代码；测试步骤也先写好再动手，别改完才想怎么验
