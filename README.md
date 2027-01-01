<script>
document.addEventListener("DOMContentLoaded", function () {

  // نمایش آرم مرکز وکلا
  const letterhead = document.querySelector(".letterhead");

  if (letterhead) {

    let seal = letterhead.querySelector(".seal");

    if (!seal) {
      seal = document.createElement("div");
      seal.className = "seal";
      letterhead.prepend(seal);
    }

    let logo = seal.querySelector("img");

    if (!logo) {
      logo = document.createElement("img");
      seal.appendChild(logo);
    }

    // حفظ آرم اصلی در صورت وجود
    if (
      !logo.getAttribute("src") ||
      logo.getAttribute("src") === "logo.png"
    ) {
      logo.src = "آرم مرکز وکلا.webp";
    }

    logo.alt = "آرم مرکز وکلا";

    Object.assign(seal.style, {
      width: "120px",
      height: "120px",
      margin: "0 auto 22px",
      borderRadius: "50%",
      padding: "3px",
      background: "linear-gradient(135deg,#B8873B,#FDF0C8,#D9AF5C,#8A7148)",
      display: "flex",
      alignItems: "center",
      justifyContent: "center",
      position: "relative"
    });

    Object.assign(logo.style, {
      width: "100%",
      height: "100%",
      objectFit: "contain",
      borderRadius: "50%",
      backgroundColor: "#ffffff",
      position: "relative",
      zIndex: "3",
      display: "block"
    });

  }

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
    title.style.fontWeight = "600";
    title.style.color = "var(--slate)";

  }

  // عنوان پایین صفحه
  const footer = document.querySelector("footer");

  if (footer) {

    footer.innerHTML = `
      <span class="gold-text">
        ایمان خوانساری
      </span>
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
      handle.style.fontSize = "12.5px";
      handle.style.fontFamily = "'Vazirmatn', sans-serif";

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
