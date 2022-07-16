# 在 `iframe` 中載入的 Google 廣告

## 滿版廣告影片 Full iframe video

```html
<div class="ad-video" id="google-rewarded-video">
  <img src="https://www.gstatic.com/dfp/native/volume_on.png">
  <img src="https://googleads.g.doubleclick.net/pagead/images/gmob/close-circle-30x30.png">
  
  <div class="videoAdUi">
    <div class="rewardedAdUiAttributionContainer">
      <div class="rewardedAdUiAttribution">
        獎勵將於 5 秒後發放
      </div>
    </div>
  </div>
```

## 影片盒子 Video box

```html
<div id="mys-wrapper" class="mys-wrapper">
  <div id="mys-content">
    <div id="reward_close_button_widget">
      <div id="count_down_container">
        <div id="count_down">0 秒後可獲獎勵</div>
      </div>
      <div id="close_button">
        <div id="close_button_icon"></div>
      </div>
    </div>
  </div>
</div>
```