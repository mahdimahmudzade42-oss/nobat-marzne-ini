import time
from datetime import datetime
from playwright.sync_api import sync_playwright

URL = "https://YOUR_BORDERPASS_URL"

def in_time_window():
    h = datetime.now().hour
    return 9 <= h < 14

with sync_playwright() as p:
    browser = p.chromium.launch(headless=False)  # مهم: headless=False تا روی موبایل دیده بشه
    context = browser.new_context(viewport={"width": 360, "height": 740})  # اندازه موبایل

    page = context.new_page()
    page.goto(URL, timeout=60000)
    print("⏳ منتظر باز شدن نوبت...")

    while True:
        if not in_time_window():
            time.sleep(10)
            continue

        page.reload()
        page.wait_for_timeout(1500)

        slots = page.locator("text=دارای ظرفیت")
        if slots.count() > 0:
            print("🚨 نوبت باز شد — آماده دو نفر")

            # تب اول
            page1 = context.new_page()
            page1.goto(URL)
            page1.wait_for_timeout(1000)
            page1.locator("text=دارای ظرفیت").first.click()
            page1.mouse.wheel(0, 2000)
            page1.locator("text=تایید و ادامه").click()

            # تب دوم
            page2 = context.new_page()
            page2.goto(URL)
            page2.wait_for_timeout(1000)
            page2.locator("text=دارای ظرفیت").first.click()
            page2.mouse.wheel(0, 2000)
            page2.locator("text=تایید و ادامه").click()

            print("🧍‍♂️🧍‍♂️ دو تب آماده شد — الان خودت کد ملی و کپچا وارد کن")
            break

        time.sleep(3)

    input("برای خروج Enter بزن...")
