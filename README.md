<script>
document.addEventListener("DOMContentLoaded", function () {

  // عنوان صفحه
  document.title = "ایمان خوانساری | وکیل دادگستری";

  // عنوان شبکه‌های اجتماعی
  document.querySelectorAll(
    'meta[property="og:title"], meta[name="twitter:title"]'
  ).forEach(function (item) {
    item.content = "ایمان خوانساری | وکیل دادگستری";
  });

  // عنوان زیر نام
  const title = document.querySelector(".title");

  if (title) {
    title.textContent = "وکیل دادگستری";
  }

  // عنوان پایین صفحه
  const footer = document.querySelector("footer");

  if (footer) {
    footer.innerHTML = `
      <span class="gold-text">ایمان خوانساری</span>
      —
      <span style="color:var(--slate); font-weight:600;">
        وکیل دادگستری
      </span>
    `;
  }

  // آدرس جدید دفتر
  document.querySelectorAll(".link-row").forEach(function (row) {

    const platform = row.querySelector(".platform");
    const handle = row.querySelector(".handle");

    if (
      platform &&
      handle &&
      platform.textContent.includes("آدرس دفتر")
    ) {

      handle.style.direction = "rtl";
      handle.style.textAlign = "right";
      handle.style.unicodeBidi = "normal";
      handle.style.lineHeight = "2";
      handle.style.marginTop = "5px";

      handle.innerHTML = `
        اهواز: خیابان سلمان فارسی (نادری شرقی)،
        نبش خیابان فرهنگ (شهید حق بین)،
        جنب داروخانه دکتر سیاهپوش،
        مجتمع چهار طبقه، طبقه دوم، واحد ۳
      `;
    }
  });

});
</script>
