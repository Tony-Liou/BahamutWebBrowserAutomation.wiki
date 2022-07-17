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
  <div class="videoAdUiCtaLayer" style="display: none;"></div>
  <div class="rewardDialogueWrapper " style="display: none;">
    <div class="rewardConfirmationDialogue">
      <div class="rewardConfirmationTitle">要略過影片嗎？</div>
      <div class="rewardConfirmationMessage">您將無法獲得獎勵。</div>
      <div class="rewardConfirmationButtons">
        <div class="rewardCloseButton">略過</div>
        <div class="rewardResumebutton">繼續</div>
      </div>
    </div>
  </div>
  <div class="rewardedAdUiBottomBar">
    <div class="rewardedAdUiProgressBar" dir="ltr">
      <div class="rewardedAdUiPoint"></div>
      <div class="rewardedAdUiProgress"></div>
    </div>
  </div>
  <div class="rewardDialogueWrapper " style="">
    <div class="rewardConfirmationDialogue">
      <div class="rewardConfirmationTitle">影片將有聲播放。</div>
      <div class="rewardConfirmationMessage">確定要繼續嗎？</div>
      <div class="rewardConfirmationButtons">
        <div class="rewardCloseButton">取消</div>
        <div class="rewardResumebutton">繼續</div>
      </div>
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