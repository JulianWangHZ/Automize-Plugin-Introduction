# Automize Plugin - E2E Locator Guide

A comprehensive guide to using Automize Chrome extension for efficient E2E test locator identification and web automation script development.

[中文版本](README.zh.md) | [English Version](README.md)

## What is Automize?

[Automize](https://chromewebstore.google.com/detail/automize-testingscraping/iebfoaldapgggcpjialmbnhcendcnkpi) is a Chrome extension that streamlines web automation script development through intelligent element selection and multi-format code generation. Designed for both end-to-end testing and web scraping workflows, Automize eliminates the manual effort required for crafting reliable locators, enabling developers to rapidly identify and validate element selectors.

## Key Features

- **Intelligent Element Selection**: Automatically generates robust selectors using advanced algorithms that analyze DOM structure
- **Multi-Language Export**: Export automation scripts to Playwright (JavaScript/Python), Puppeteer, Cypress, Selenium, vanilla JavaScript, CSS, or XPath
- **Iframe Support**: Native handling of iframe contexts with automatic detection and selector generation
- **Selector Validation**: Real-time verification that alerts when selectors fail to match intended elements
- **Built-in Test Runner**: Execute recorded actions directly within the browser to validate workflows before code export

## Installation

### Step 1: Install from Chrome Web Store

1. Visit the [Automize Chrome Web Store page](https://chromewebstore.google.com/detail/automize-testingscraping/iebfoaldapgggcpjialmbnhcendcnkpi)
2. Click **"Add to Chrome"**
3. Confirm the installation by clicking **"Add extension"** in the popup dialog

### Step 2: Access Automize

After installation, Automize is integrated into Chrome DevTools. You can access it by:

1. Opening any webpage
2. Press `F12` or right-click and select **"Inspect"** to open DevTools
3. Look for the **"Automize"** tab in the DevTools panel

## Demo

Watch a demonstration of Automize in action:

[![Automize Demo](https://github.com/user-attachments/assets/712efa94-612c-48e1-8ef9-c4c9b70a10ae)](https://github.com/user-attachments/assets/712efa94-612c-48e1-8ef9-c4c9b70a10ae)

## How to Use Automize for E2E Locator Identification

### Basic Workflow

1. **Open Your Target Webpage**
   - Navigate to the website you want to automate or test
   - Open Chrome DevTools (F12)

2. **Enable Automize**
   - Click on the **"Automize"** tab in DevTools
   - The extension will be ready to capture your interactions

3. **Select Elements**
   - Click on any element on the webpage
   - Automize automatically generates a robust selector based on DOM analysis
   - Review the suggested selector displayed in the DevTools panel
   - Refine the selector as needed using Automize's interactive interface

4. **Validate Selectors**
   - Automize validates selectors in real-time
   - You'll be alerted if a selector doesn't match the intended element
   - Preview how the selector matches elements on the page

5. **Export Your Code**
   - Choose your preferred framework/language from the export options
   - Copy the generated code directly to your project

### Advanced Features

#### Working with Iframes

Automize automatically detects and works with iframes:
- Click elements within iframes
- Automize will generate appropriate selectors
- Export includes iframe context handling code

#### Test Runner

1. Record your interactions in Automize
2. Use the built-in test runner to replay actions
3. Validate everything works before exporting
4. Export validated scripts to your framework of choice

## Supported Frameworks and Languages

Automize supports exporting to:

- **Playwright** (JavaScript & Python)
- **Puppeteer**
- **Cypress**
- **Selenium**
- **Vanilla JavaScript**
- **CSS Selectors**
- **XPath**

## Use Cases

### E2E Testing
- Accelerate test script development by generating reliable locators programmatically
- Validate selector accuracy prior to test implementation to reduce debugging time

### Web Scraping
- Identify and validate selectors for data extraction pipelines
- Navigate complex DOM structures including dynamically loaded content
- Handle iframe contexts and nested element hierarchies automatically

### Development Productivity
- Eliminate manual selector crafting through automated generation and validation
- Ensure selector maintainability by leveraging stable DOM attributes
- Receive immediate feedback on selector validity to iterate quickly during development

## Best Practices

1. **Verify Selectors**: Leverage Automize's validation feature to ensure selector accuracy before exporting code
2. **Test Before Export**: Utilize the built-in test runner to validate workflows and catch issues early in development
3. **Handle Dynamic Content**: Choose selectors that target stable attributes (data-testid, aria-labels) over frequently changing class names
4. **Selector Stability**: Prioritize selectors that remain valid across page state changes and avoid brittle DOM-dependent selectors

## Additional Resources

- **Official Website**: [automize.dev](https://automize.dev/#features)
- **Chrome Web Store**: [Download Automize](https://chromewebstore.google.com/detail/automize-testingscraping/iebfoaldapgggcpjialmbnhcendcnkpi)
- **Support**: help@automize.dev

## Contributing

Contributions to improve this documentation are welcome. Please consider:
- Submitting issues with questions, suggestions, or corrections
- Sharing use cases and practical examples
- Proposing improvements to the documentation structure or content

## License

This documentation is provided for educational and reference purposes. Automize is a proprietary tool distributed through the Chrome Web Store.

---

**System Requirements**: Automize requires Google Chrome browser with DevTools access. Ensure your browser is updated to the latest version for optimal functionality.

