# Vibium Automation Setup Guide

Simple step-by-step documentation for setting up and writing Vibium browser automation with Node.js and Python.

Official project:
https://github.com/VibiumDev/vibium

## What is Vibium?

Vibium is a browser automation tool for AI agents and developers. It can:

- open a browser
- visit websites
- find elements
- click buttons and links
- fill forms
- take screenshots

Vibium supports multiple ways to use it:

- CLI
- MCP server
- JavaScript / TypeScript library
- Python library

This guide focuses on the two easiest coding options:

1. Node.js
2. Python

## Before you start

Make sure you have:

- Node.js installed
- Python installed
- internet access for the first Vibium install

Check your versions:

```powershell
node -v
npm -v
python --version
pip --version
```

## Important note

When you install Vibium, it also installs the Vibium binary and downloads Chrome automatically.

You do not need to manually set up Selenium, ChromeDriver, or Playwright.

---

## Option 1: Use Vibium from Node.js

### Step 1: Create a Node.js project

If you do not already have a project folder:

```powershell
mkdir vibium-node-demo
cd vibium-node-demo
npm init -y
```

### Step 2: Install Vibium

```powershell
npm install vibium
```

### Step 3: Create a simple automation file

Create a file named `test.js`:

```js
const fs = require('fs')
const { browser } = require('vibium/sync')

const bro = browser.start()
const vibe = bro.page()

vibe.go('https://example.com')
console.log('Opened example.com')

const png = vibe.screenshot()
fs.writeFileSync('screenshot.png', png)
console.log('Saved screenshot.png')

const link = vibe.find('a')
console.log('Found link text:', link.text())
link.click()
console.log('Clicked first link')

bro.stop()
console.log('Done')
```

### Step 4: Run the script

```powershell
node test.js
```

### What this script does

1. Starts a Vibium browser
2. Opens `https://example.com`
3. Takes a screenshot
4. Finds the first link on the page
5. Clicks that link
6. Stops the browser

### Async Node.js example

If you prefer `async/await`, use this:

```js
const fs = require('fs/promises')
const { browser } = require('vibium')

async function main() {
  const bro = await browser.start()
  const vibe = await bro.page()

  await vibe.go('https://example.com')

  const png = await vibe.screenshot()
  await fs.writeFile('screenshot.png', png)

  const link = await vibe.find('a')
  await link.click()

  await bro.stop()
}

main().catch(err => {
  console.error(err)
  process.exit(1)
})
```

---

## Option 2: Use Vibium from Python

### Step 1: Create a Python project folder

```powershell
mkdir vibium-python-demo
cd vibium-python-demo
```

### Step 2: Create and activate a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### Step 3: Install Vibium

```powershell
pip install vibium
```

### Step 4: Create a simple automation file

Create a file named `test.py`:

```python
from vibium import browser

bro = browser.start()
vibe = bro.page()

vibe.go("https://example.com")
print("Opened example.com")

png = vibe.screenshot()
with open("screenshot.png", "wb") as f:
    f.write(png)
print("Saved screenshot.png")

link = vibe.find("a")
print("Found link text:", link.text())
link.click()
print("Clicked first link")

bro.stop()
print("Done")
```

### Step 5: Run the script

```powershell
python test.py
```

### Async Python example

If you prefer `asyncio`, use this:

```python
import asyncio
from vibium.async_api import browser


async def main():
    bro = await browser.start()
    vibe = await bro.page()

    await vibe.go("https://example.com")

    png = await vibe.screenshot()
    with open("screenshot.png", "wb") as f:
        f.write(png)

    link = await vibe.find("a")
    await link.click()

    await bro.stop()


asyncio.run(main())
```

---

## Common Vibium actions

These methods are the most useful when writing automation:

### Navigation

```js
vibe.go('https://example.com')
```

```python
vibe.go("https://example.com")
```

### Find an element

```js
const el = vibe.find('a')
```

```python
el = vibe.find("a")
```

### Click an element

```js
el.click()
```

```python
el.click()
```

### Read text

```js
console.log(el.text())
```

```python
print(el.text())
```

### Take a screenshot

```js
const png = vibe.screenshot()
```

```python
png = vibe.screenshot()
```

---

## Vibium CLI quick start

If you want to use Vibium directly from the terminal:

### Step 1: Install globally

```powershell
npm install -g vibium
```

### Step 2: Run commands

```powershell
vibium go https://example.com
vibium text
vibium screenshot -o page.png
vibium map
```

Useful CLI commands:

- `vibium go <url>`: open a page
- `vibium text`: get page text
- `vibium screenshot -o file.png`: save screenshot
- `vibium map`: label interactive elements
- `vibium click @e1`: click mapped element
- `vibium fill @e2 "hello@example.com"`: fill input

---

## Recommended beginner workflow

If you are new to Vibium, follow this order:

1. Install Vibium
2. Open a simple website like `https://example.com`
3. Take a screenshot
4. Find a link or button
5. Click it
6. Add form filling and waits later

This keeps debugging simple.

---

## Troubleshooting

### 1. `node` or `npm` is not recognized

Install Node.js and reopen your terminal.

### 2. `python` or `pip` is not recognized

Install Python and make sure it is added to PATH.

### 3. First run is slow

This is normal. Vibium may be downloading Chrome the first time.

### 4. Browser opens but script fails

Try with a very simple page first:

```text
https://example.com
```

Then add more steps one by one.

### 5. PowerShell blocks virtual environment activation

Run this in PowerShell:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

Then activate the environment again.

---

## Which option should you use?

Use Node.js if:

- your project is already JavaScript or TypeScript
- you want easy integration with existing frontend or backend JS code

Use Python if:

- your automation stack is already in Python
- you prefer Python scripts for data handling or testing

Both are valid. Vibium supports both well.

---

## Quick copy-paste setup

### Node.js

```powershell
mkdir vibium-node-demo
cd vibium-node-demo
npm init -y
npm install vibium
```

### Python

```powershell
mkdir vibium-python-demo
cd vibium-python-demo
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install vibium
```

---

## Source

- Vibium GitHub repository: https://github.com/VibiumDev/vibium
- Official README used for API and install examples: https://github.com/VibiumDev/vibium/blob/main/README.md
