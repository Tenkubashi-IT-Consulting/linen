+++
title = "聯絡"
description = "有任何專案想法或合作邀約，歡迎填寫表單與我們聯繫。"
template = "page.html"
+++

有任何專案想法或合作邀約，歡迎填寫以下表單。我們通常在兩個工作天內回覆。

<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST" class="contact-form" novalidate>
  <input type="hidden" name="_language" value="zh">

  <div class="form-row">
    <div class="form-field">
      <label for="name">姓名 <span aria-hidden="true">*</span></label>
      <input id="name" type="text" name="name" autocomplete="name" required placeholder="王小明">
    </div>
    <div class="form-field">
      <label for="email">電子郵件 <span aria-hidden="true">*</span></label>
      <input id="email" type="email" name="email" autocomplete="email" required placeholder="hello@example.com">
    </div>
  </div>

  <div class="form-field">
    <label for="subject">主旨</label>
    <input id="subject" type="text" name="subject" placeholder="專案合作洽詢">
  </div>

  <div class="form-field">
    <label for="message">訊息 <span aria-hidden="true">*</span></label>
    <textarea id="message" name="message" rows="6" required placeholder="請簡短描述您的專案或需求⋯"></textarea>
  </div>

  <input type="text" name="_gotcha" style="display:none" tabindex="-1" aria-hidden="true">

  <button type="submit" class="btn btn-primary">送出訊息</button>
</form>
