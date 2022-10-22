```mermaid
graph TD
    Start([開啟網頁瀏覽器]) --> Nav[前往巴哈姆特首頁]
    Nav --> Page{目前頁面}
    Page -- 首頁 --> Main[到達首頁]
    Page -- 特別活動頁 --> Special[點擊回到首頁網址]
    Special --> Main
    Main --> AuthState{登入狀態}
    AuthState -- 未登入 --> ToLogin[點擊登入]
    AuthState -- 已登入 --> Finish([登入成功])
    ToLogin --> Login[到達登入頁]
    Login --> EnterCred[/輸入登入資訊/]
    EnterCred --> Auth{送出登入資訊}
    Auth -- 成功 --> Main
    Auth -- 失敗 --> EnterCred

```