```
const playwright = require('playwright');
const fs = require('fs');

async function sleepFor(seconds = 5) {
  await new Promise((r) => setTimeout(r, seconds * 1000));
}

async function saveCookies() {
  // Create a browser instance.
  const browser = await playwright.chromium.launch({headless: false});

  // Create a new page.
  const context = await browser.newContext();
  const page = await context.newPage();

  await page.goto("https://www.instagram.com/");
  await page.getByLabel("Phone number, username, or email").click();
  await page.getByLabel("Phone number, username, or email").click();


  await page.getByLabel("Phone number, username, or email").fill("USERNAME");


  await page.getByLabel("Phone number, username, or email").press("Tab");


  await page.getByLabel("Password").fill("PASSWORD");


  await page.getByRole("button", { name: "Log in", exact: true }).click();

  await sleepFor(7);

  // Get all the cookies.
  // const cookies = await page.cookies();
  let cookies = await context.cookies('https://www.instagram.com');

  // Save the cookies to a file.
  fs.writeFileSync('cookies.json', JSON.stringify(cookies));

  // Close the browser.
  await browser.close();
}

saveCookies();
```

1. npm install playwright
2. npx playwright install