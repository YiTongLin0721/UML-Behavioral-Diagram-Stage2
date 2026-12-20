# O 組開發指令

只需複製自己負責的部分。可直接開啟 [O1](O1.md)、[O2](O2.md)、[O3](O3.md) 或回到 [共同入口](README.md)。

# O1 開發任務

GeneralOrdering、正式與實際 gate、配對、訊息連接、選取與重接

對應 ASSIGNMENT.md 第 36、39 列。先查 src/sequence/renderer/umlPrimitives.js、src/sequence/editor/svgEditor.js。依 FILE_OWNERSHIP.md 按需建立 src/sequence/features/ordering/、tests/afo/group-o/ordering/、fixtures/afo/ordering/。共用檔修改限必要接線並記錄。

以 src/sequence/types.ts 和 src/sequence/contracts/foundation.js 為準。沿用 meta.afo v1、newId、project、registerFeature、resolve、point、editFeature 及既有 storage。使用 fixtures/afo/uses.js 驗證，參照 tests/afo/integration/。驗收重點為插入訊息後排序仍連到原收發端，gate 可重接。真實 Parser、IUT 回寫及 IOD 主機整合仍待確認。無須原始 DOCX。

```powershell
$Member = 'O1'
$Repo = 'https://github.com/YiTongLin0721/UML-Behavioral-Diagram-Stage2.git'
$Foundation = 'edd4b701685170bb66b36834e399d19cd9af50f9'
$Branch = 'feature/o1-ordering-gates'
```

你是 AFO 的指定成員。自主完成以下所有步驟，不逐項等候確認。除必要權限、破壞性操作、會覆蓋工作、重大契約矛盾、無法隔離的回歸或無法替代的介面依賴，持續到交付。禁止動官方、main、別人分支、舊 Task 5 和 groupctl 設定。

1. 在獨立工作目錄使用 PowerShell、Node 22、Git。尚未有 clone 時執行 git clone $Repo $Member 並 Set-Location $Member。先讀 AGENTS.md 和 GROUPCTL.md。檢查 git status -sb、git remote -v、git branch -avv、git fetch origin。比對官方指定 Fork、WORK_ALLOCATION.md 中的成員及分支、git rev-parse origin/chore/afo-foundation 和指定完整 SHA。若標頭後續前進，查明指定 SHA 確為已發布版本。未知修改不得覆蓋。
2. 已有本機分支用 git switch $Branch。僅遠端已有時 git switch --track "origin/$Branch"。兩者皆無先確認 Foundation 發布狀態，在本機用 git switch --no-track -c $Branch $Foundation。用 git merge-base --is-ancestor $Foundation HEAD 確認退出碼 0，檢查遠端是否另有獨立工作。不得混入不同基準。執行 npm.cmd ci 和 INTEGRATION_GUIDE.md 基準檢查。
3. 讀 docs/afo 的 ASSIGNMENT、FOUNDATION_SETUP、WORK_ALLOCATION、BASELINE_INVENTORY、SHARED_CONTRACT、FILE_OWNERSHIP、INTEGRATION_GUIDE、ACCEPTANCE_MATRIX。以儲存庫中的 ASSIGNMENT.md 為共同作業依據，無須取得原始 DOCX。FOUNDATION_SETUP.md 第 2 節的原檔要求僅適用於首次建立 Foundation。逐列核對自己負責的程式與舊測試，保留可用實作。
4. 獨立完成結構、Native 生成、排版、繪製、選取、新增修改刪除、重接、保存、重開、重生及測試。分辨共用定義、單次使用和位置。重用 fixtures/afo/uses.js、既有 Parser、共用編輯器及 resolver。尚缺外部接口用契約資料獨立驗證並列 PENDING。禁止杜撰 Parser、另建 Inline SD、改凍結契約或用文字和座標取代模型。
5. 每項從無配置的 PA 與資料生成，直接編輯、保存重開再生，再手建等價資料比較。涵蓋負例、插入與刪除、巢狀、SVG 和舊範例。執行 INTEGRATION_GUIDE 全套命令。調查失敗，分開回報舊問題和新回歸，未跑的 UI 不可寫 PASS。
6. 在 docs/afo/reports/成員編號.md 寫一次驗收報告。逐列附生成、編輯、保存、再生、測試路徑、命令數量、可重現輸入、預期及實測、限制、共用檔整合順序。
7. 僅在指定個人分支，確認交付授權及沒有未處理的新回歸。git diff 檢視後逐一 git add 自己的明確檔名，git diff --cached --check 及 git diff --cached --stat，按 AGENTS.md 提交。僅推 git push -u origin "HEAD:refs/heads/$Branch"。無權限保留本機 commit 等待開通。遇 non-fast-forward 保留雙方，禁止 force。這項授權不適用 Foundation。
8. 最終一次回報成員、基準、分支、commit SHA、變更、測試、功能狀態、待整合依賴、報告位置和 git ls-remote origin "refs/heads/$Branch" 比對結果。未推送要明說。

取得上述四個變數後，於全新父目錄可用以下命令完成指定分支的初始設定。已有工作區則遵守前述保護規則。任一檢查失敗先診斷，不覆蓋現有工作。

```powershell
git clone --branch $Branch $Repo $Member
if ($LASTEXITCODE) { throw 'Clone failed' }
Set-Location $Member
git merge-base --is-ancestor $Foundation HEAD
if ($LASTEXITCODE) { throw 'Check Foundation SHA' }
npm.cmd ci
```

只推送 feature/o1-ordering-gates。交付目標為 group/o-sd，勿自行合併或變更存取設定。



# O2 開發任務

時間與期間觀察、約束、運算式、界限、單位與端點

對應 ASSIGNMENT.md 第 40、41、42、43 列。先查 src/sequence/layout/layoutEngine.js、src/sequence/renderer/sequenceSvgRenderer.js。依 FILE_OWNERSHIP.md 按需建立 src/sequence/features/timing/、tests/afo/group-o/timing/、fixtures/afo/timing/。共用檔修改限必要接線並記錄。

以 src/sequence/types.ts 和 src/sequence/contracts/foundation.js 為準。沿用 meta.afo v1、newId、project、registerFeature、resolve、point、editFeature 及既有 storage。使用 fixtures/afo/uses.js 驗證，參照 tests/afo/integration/。驗收重點為重排後保留起迄、單位、界限及附著。真實 Parser、IUT 回寫及 IOD 主機整合仍待確認。無須原始 DOCX。

```powershell
$Member = 'O2'
$Repo = 'https://github.com/YiTongLin0721/UML-Behavioral-Diagram-Stage2.git'
$Foundation = 'edd4b701685170bb66b36834e399d19cd9af50f9'
$Branch = 'feature/o2-time-duration'
```

你是 AFO 的指定成員。自主完成以下所有步驟，不逐項等候確認。除必要權限、破壞性操作、會覆蓋工作、重大契約矛盾、無法隔離的回歸或無法替代的介面依賴，持續到交付。禁止動官方、main、別人分支、舊 Task 5 和 groupctl 設定。

1. 在獨立工作目錄使用 PowerShell、Node 22、Git。尚未有 clone 時執行 git clone $Repo $Member 並 Set-Location $Member。先讀 AGENTS.md 和 GROUPCTL.md。檢查 git status -sb、git remote -v、git branch -avv、git fetch origin。比對官方指定 Fork、WORK_ALLOCATION.md 中的成員及分支、git rev-parse origin/chore/afo-foundation 和指定完整 SHA。若標頭後續前進，查明指定 SHA 確為已發布版本。未知修改不得覆蓋。
2. 已有本機分支用 git switch $Branch。僅遠端已有時 git switch --track "origin/$Branch"。兩者皆無先確認 Foundation 發布狀態，在本機用 git switch --no-track -c $Branch $Foundation。用 git merge-base --is-ancestor $Foundation HEAD 確認退出碼 0，檢查遠端是否另有獨立工作。不得混入不同基準。執行 npm.cmd ci 和 INTEGRATION_GUIDE.md 基準檢查。
3. 讀 docs/afo 的 ASSIGNMENT、FOUNDATION_SETUP、WORK_ALLOCATION、BASELINE_INVENTORY、SHARED_CONTRACT、FILE_OWNERSHIP、INTEGRATION_GUIDE、ACCEPTANCE_MATRIX。以儲存庫中的 ASSIGNMENT.md 為共同作業依據，無須取得原始 DOCX。FOUNDATION_SETUP.md 第 2 節的原檔要求僅適用於首次建立 Foundation。逐列核對自己負責的程式與舊測試，保留可用實作。
4. 獨立完成結構、Native 生成、排版、繪製、選取、新增修改刪除、重接、保存、重開、重生及測試。分辨共用定義、單次使用和位置。重用 fixtures/afo/uses.js、既有 Parser、共用編輯器及 resolver。尚缺外部接口用契約資料獨立驗證並列 PENDING。禁止杜撰 Parser、另建 Inline SD、改凍結契約或用文字和座標取代模型。
5. 每項從無配置的 PA 與資料生成，直接編輯、保存重開再生，再手建等價資料比較。涵蓋負例、插入與刪除、巢狀、SVG 和舊範例。執行 INTEGRATION_GUIDE 全套命令。調查失敗，分開回報舊問題和新回歸，未跑的 UI 不可寫 PASS。
6. 在 docs/afo/reports/成員編號.md 寫一次驗收報告。逐列附生成、編輯、保存、再生、測試路徑、命令數量、可重現輸入、預期及實測、限制、共用檔整合順序。
7. 僅在指定個人分支，確認交付授權及沒有未處理的新回歸。git diff 檢視後逐一 git add 自己的明確檔名，git diff --cached --check 及 git diff --cached --stat，按 AGENTS.md 提交。僅推 git push -u origin "HEAD:refs/heads/$Branch"。無權限保留本機 commit 等待開通。遇 non-fast-forward 保留雙方，禁止 force。這項授權不適用 Foundation。
8. 最終一次回報成員、基準、分支、commit SHA、變更、測試、功能狀態、待整合依賴、報告位置和 git ls-remote origin "refs/heads/$Branch" 比對結果。未推送要明說。

取得上述四個變數後，於全新父目錄可用以下命令完成指定分支的初始設定。已有工作區則遵守前述保護規則。任一檢查失敗先診斷，不覆蓋現有工作。

```powershell
git clone --branch $Branch $Repo $Member
if ($LASTEXITCODE) { throw 'Clone failed' }
Set-Location $Member
git merge-base --is-ancestor $Foundation HEAD
if ($LASTEXITCODE) { throw 'Check Foundation SHA' }
npm.cmd ci
```

只推送 feature/o2-time-duration。交付目標為 group/o-sd，勿自行合併或變更存取設定。



# O3 開發任務

StateInvariant、Continuation、約束、註解與附著 CRUD

對應 ASSIGNMENT.md 第 37、38、44、45 列。先查 src/sequence/editor/editorState.js、src/sequence/renderer/umlPrimitives.js。依 FILE_OWNERSHIP.md 按需建立 src/sequence/features/annotations/、tests/afo/group-o/annotations/、fixtures/afo/annotations/。共用檔修改限必要接線並記錄。

以 src/sequence/types.ts 和 src/sequence/contracts/foundation.js 為準。沿用 meta.afo v1、newId、project、registerFeature、resolve、point、editFeature 及既有 storage。使用 fixtures/afo/uses.js 驗證，參照 tests/afo/integration/。驗收重點為展開 ref 後附著仍正確，刪除時處理相依關係。真實 Parser、IUT 回寫及 IOD 主機整合仍待確認。無須原始 DOCX。

```powershell
$Member = 'O3'
$Repo = 'https://github.com/YiTongLin0721/UML-Behavioral-Diagram-Stage2.git'
$Foundation = 'edd4b701685170bb66b36834e399d19cd9af50f9'
$Branch = 'feature/o3-invariants-constraints'
```

你是 AFO 的指定成員。自主完成以下所有步驟，不逐項等候確認。除必要權限、破壞性操作、會覆蓋工作、重大契約矛盾、無法隔離的回歸或無法替代的介面依賴，持續到交付。禁止動官方、main、別人分支、舊 Task 5 和 groupctl 設定。

1. 在獨立工作目錄使用 PowerShell、Node 22、Git。尚未有 clone 時執行 git clone $Repo $Member 並 Set-Location $Member。先讀 AGENTS.md 和 GROUPCTL.md。檢查 git status -sb、git remote -v、git branch -avv、git fetch origin。比對官方指定 Fork、WORK_ALLOCATION.md 中的成員及分支、git rev-parse origin/chore/afo-foundation 和指定完整 SHA。若標頭後續前進，查明指定 SHA 確為已發布版本。未知修改不得覆蓋。
2. 已有本機分支用 git switch $Branch。僅遠端已有時 git switch --track "origin/$Branch"。兩者皆無先確認 Foundation 發布狀態，在本機用 git switch --no-track -c $Branch $Foundation。用 git merge-base --is-ancestor $Foundation HEAD 確認退出碼 0，檢查遠端是否另有獨立工作。不得混入不同基準。執行 npm.cmd ci 和 INTEGRATION_GUIDE.md 基準檢查。
3. 讀 docs/afo 的 ASSIGNMENT、FOUNDATION_SETUP、WORK_ALLOCATION、BASELINE_INVENTORY、SHARED_CONTRACT、FILE_OWNERSHIP、INTEGRATION_GUIDE、ACCEPTANCE_MATRIX。以儲存庫中的 ASSIGNMENT.md 為共同作業依據，無須取得原始 DOCX。FOUNDATION_SETUP.md 第 2 節的原檔要求僅適用於首次建立 Foundation。逐列核對自己負責的程式與舊測試，保留可用實作。
4. 獨立完成結構、Native 生成、排版、繪製、選取、新增修改刪除、重接、保存、重開、重生及測試。分辨共用定義、單次使用和位置。重用 fixtures/afo/uses.js、既有 Parser、共用編輯器及 resolver。尚缺外部接口用契約資料獨立驗證並列 PENDING。禁止杜撰 Parser、另建 Inline SD、改凍結契約或用文字和座標取代模型。
5. 每項從無配置的 PA 與資料生成，直接編輯、保存重開再生，再手建等價資料比較。涵蓋負例、插入與刪除、巢狀、SVG 和舊範例。執行 INTEGRATION_GUIDE 全套命令。調查失敗，分開回報舊問題和新回歸，未跑的 UI 不可寫 PASS。
6. 在 docs/afo/reports/成員編號.md 寫一次驗收報告。逐列附生成、編輯、保存、再生、測試路徑、命令數量、可重現輸入、預期及實測、限制、共用檔整合順序。
7. 僅在指定個人分支，確認交付授權及沒有未處理的新回歸。git diff 檢視後逐一 git add 自己的明確檔名，git diff --cached --check 及 git diff --cached --stat，按 AGENTS.md 提交。僅推 git push -u origin "HEAD:refs/heads/$Branch"。無權限保留本機 commit 等待開通。遇 non-fast-forward 保留雙方，禁止 force。這項授權不適用 Foundation。
8. 最終一次回報成員、基準、分支、commit SHA、變更、測試、功能狀態、待整合依賴、報告位置和 git ls-remote origin "refs/heads/$Branch" 比對結果。未推送要明說。

取得上述四個變數後，於全新父目錄可用以下命令完成指定分支的初始設定。已有工作區則遵守前述保護規則。任一檢查失敗先診斷，不覆蓋現有工作。

```powershell
git clone --branch $Branch $Repo $Member
if ($LASTEXITCODE) { throw 'Clone failed' }
Set-Location $Member
git merge-base --is-ancestor $Foundation HEAD
if ($LASTEXITCODE) { throw 'Check Foundation SHA' }
npm.cmd ci
```

只推送 feature/o3-invariants-constraints。交付目標為 group/o-sd，勿自行合併或變更存取設定。
