# 巴哈姆特電玩資訊站首頁

彈出式的對話框：
`dialog` ID 應該是當頁已建立 `dialog` tag 次數。例如：該頁第一次建立 `dialog`，`id="dialogify_1"`，第三次為 `id="dialogify_3"`。

## 每日簽到

```html
<dialog id="dialogify_1" class="dialogify fixed popup-dailybox">
  <div class="dialogify__content popup-dailybox--width">
    <div>
      <div class="dialogify__body">
        <h3 class="popup-dailybox__title">每日簽到</h3>
        <div class="popup-dailybox__subtitle">
          <p>已連續簽到 <span class="singin-total-days"> 6 </span> 天。</p>
          <p class="popup-dailybox__badge">連續簽到 365 天，週年永久勳章等你哦<img src="https://i2.bahamut.com.tw/dailyBonus/sign-in_badge.gif"></p>
        </div>
        <ul>
          <!-- calendar and rewards -->
        </ul>
        <div class="popup-dailybox__bottom">
          <button class="popup-dailybox__btn" onclick="window.SigninAd.startAd();">領取雙倍巴幣</button>
          <p class="popup-dailybox__fulilink">替口袋的巴幣找家？<br>前往 <a href="https://fuli.gamer.com.tw/" target="_blank">勇者福利社</a></p>
        </div>
      </div>
    </div>
  </div>
  <a class="dialogify__close">
    <img src="data:image/svg+xml;base64,P...3ZnPg==">
  </a>
  <!-- nested divs -->
</dialog>
```

## 確認觀看廣告

```html
<dialog id="dialogify_{int}" class="dialogify fixed">
  <form method="dialog">
    <div class="dialogify__content dialogify__fixedwidth">
    <div>
      <div class="dialogify__body">
        <p>是否觀看廣告？</p>
      </div>
      <div class="btn-box text-right">
        <button type="button" class="btn btn-insert">取消</button>
        <button type="submit" class="btn btn-insert btn-primary" autofocus="">確定</button>
      </div>
    </div>
  </div>
  </form>
</dialog>
```

## Google 廣告 iframe

```html
<ins id="gpt_unit_/1017768/AD_mobileweb_signin_videorewarded_0" data-google-query-id="CO_RiOKQ__gCFdTKfAodqOQG9w">
  <div id="google_ads_iframe_/1017768/AD_mobileweb_signin_videorewarded_0__container__">
    <iframe
      src="https://9457a8412cd0bc0cc8c429806c47c2ce.safeframe.googlesyndication.com/safeframe/1-0-38/html/container.html"
      id="google_ads_iframe_/1017768/AD_mobileweb_signin_videorewarded_0"
      title="3rd party ad content"
      data-is-safeframe="true"
      sandbox="allow-forms allow-popups allow-popups-to-escape-sandbox allow-same-origin allow-scripts allow-top-navigation-by-user-activation"
      allow="autoplay"
      role="region"
      data-google-container-id="1"
      data-load-complete="true">
    </iframe>;
  </div>
</ins>
```
