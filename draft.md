# Code Review 三大關注面向

## 一、格式檢查（工具自動處理，lint 就搞定了）

- 排版格式(.editorconfig)
- C# 命名規則
- Unity
  - SerializeField 與 public field 的使用慣例
  - 存取修飾符是否明確標示（避免省略 private）
- 錯別字檢查（變數名、類別名、註解、字串中的拼字錯誤）

## 二、邏輯品質（一般 AI 可以做，AI 有幫助）

- 目前 Coroutine 是否能平替成 UniTask
- 效能評估
- 狀態清理(生命週期)

## 三、專案知識（需要客製化導入，AI 最能發揮處）

- 共用元件的正確使用方式（UI 元件、物件池、Manager 單例的呼叫慣例）

------------------------

## Other

- 有了研一 (去年末~今年初) unity client code review 產學
  - subagent, context 取捨(diff)
  - unity 知識注入 (我發現 unity 生命週期已經不用特別描述)
- 其實現在是爛透牽扯太多，有些是被迫只能爛寫
  - 共用隔離 -> asmdef
  - 角色系統/多國 -> addressables  
