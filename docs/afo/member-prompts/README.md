# AFO 開發指令

[共同儲存庫](https://github.com/YiTongLin0721/UML-Behavioral-Diagram-Stage2) · [Foundation edd4b701685170bb66b36834e399d19cd9af50f9](https://github.com/YiTongLin0721/UML-Behavioral-Diagram-Stage2/commit/edd4b701685170bb66b36834e399d19cd9af50f9)

## 如何開始

1. 點選自己的成員編號，使用 GitHub 的 Raw 檢視複製整份個人指令給 AI Agent。組別文件供查閱三人的分工，每位成員只執行自己的部分。
2. 新工作區按個人指令選一種 Clone 方式即可。已有工作區先保留未提交的修改，確認 origin、基準和下表的 feature 分支。此文件分支只供閱讀。
3. 依 [作業要求](../ASSIGNMENT.md)、[共用契約](../SHARED_CONTRACT.md) 和 [檔案所有權](../FILE_OWNERSHIP.md) 實作。依 [驗收矩陣](../ACCEPTANCE_MATRIX.md) 附上證據，只推送個人分支。無寫入權限可先保留本機提交。

## 組別指令

[A 組 · 核心訊息與片段](Group-A.md) ｜ [F 組 · 互動與階層](Group-F.md) ｜ [O 組 · 進階表示法](Group-O.md)

## 個人指令

|成員|功能|指定開發分支|
|---|---|---|
|[A1](A1.md)|參與者、角色、物件與型別、全部訊息種類及端點。F1 提供簽章，F3 提供事件。|feature/a1-lifelines-messages|
|[A2](A2.md)|alt opt par loop break critical neg assert ignore consider、屬性與分支 guard|feature/a2-fragment-operators|
|[A3](A3.md)|strict seq、迴圈界限、順序、分隔、巢狀、空與純 ref 分支、coregion|feature/a3-sequencing-coregion|
|[F1](F1.md)|sd 名稱、形式參數、訊息標籤與 guard、簽章、引數與結果、共用編輯器|feature/f1-interaction-definition|
|[F2](F2.md)|ref 目標、分支內 ref、每次映射與回傳、展開收合導覽|feature/f2-reference-hierarchy|
|[F3](F3.md)|獨立收發事件、執行區間與起訖、巢狀與重疊 activation|feature/f3-occurrence-execution|
|[O1](O1.md)|GeneralOrdering、正式與實際 gate、配對、訊息連接、選取與重接|feature/o1-ordering-gates|
|[O2](O2.md)|時間與期間觀察、約束、運算式、界限、單位與端點|feature/o2-time-duration|
|[O3](O3.md)|StateInvariant、Continuation、約束、註解與附著 CRUD|feature/o3-invariants-constraints|

[群組公告](Announcement.md)
