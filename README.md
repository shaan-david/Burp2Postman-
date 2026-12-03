# Burp2Postman-
A Burp Suite extension that exports captured HTTP requests into Postman collections. Simplifies API testing by converting requests into reusable collections, enabling seamless integration, organized workflows, and efficient security testing.

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=venom&height=220&color=0:120A24,40:4C1D95,100:C084FC&text=Burp2Postman&fontColor=FFFFFF&fontSize=55&fontAlignY=43&desc=BURP%20SUITE%20%7C%20POSTMAN%20COLLECTION%20EXPORTER&descSize=14&descAlignY=65&animation=fadeIn"/>

### ⚡ Export Burp Suite HTTP Requests to Postman Collections

![Java](https://img.shields.io/badge/Java-17%2B-purple?style=for-the-badge&logo=openjdk)
![Burp Suite](https://img.shields.io/badge/Burp%20Suite-Extension-A855F7?style=for-the-badge)
![Postman](https://img.shields.io/badge/Postman-API%20Testing-FF6C37?style=for-the-badge&logo=postman)
![License](https://img.shields.io/badge/License-MIT-9333EA?style=for-the-badge)

**Capture. Export. Import. Test.**

</div>

---

# 📌 About Burp2Postman

Burp2Postman is a Burp Suite extension designed to simplify API testing workflows by exporting captured HTTP requests from Burp Suite into Postman-compatible collection files.

Security researchers and penetration testers frequently capture HTTP requests using Burp Suite while performing web application and API security assessments.

Manually recreating these requests in Postman can be time-consuming.

Burp2Postman aims to simplify this process by converting captured HTTP requests into reusable Postman collections.

### 🎯 Main Objective

- Reduce manual API request recreation.
- Export captured HTTP requests.
- Convert requests into Postman-compatible JSON collections.
- Make API testing workflows easier.
- Reuse captured requests in Postman.
- Improve collaboration between security testing and API development workflows.

---

# ⚡ Features

| Feature | Description |
|---|---|
| HTTP Request Export | Export captured HTTP requests |
| Postman Collection | Generate Postman-compatible JSON |
| Request Conversion | Convert Burp requests into collection items |
| API Testing | Reuse requests in Postman |
| Security Workflow | Simplify API security testing |
| Collection Management | Organize exported API requests |

*The exact supported features depend on the implemented extension version.*

---

# 🛠️ Requirements

Before installing Burp2Postman, make sure you have:

- Burp Suite Community or Professional.
- Java Runtime compatible with your extension.
- Postman.
- Burp2Postman JAR file.

For development:

- Java Development Kit (JDK).
- Apache Maven.
- Git.

---

# 📥 Installation

## Method 1: Download from GitHub

**Step 1: Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/Burp2Postman.git
```

**Step 2: Navigate to the project**

```bash
cd Burp2Postman
```

**Step 3: Build the extension**

```bash
mvn clean package -DskipTests
```

**Step 4: Locate the generated JAR**

```bash
ls -lh target/
```

The expected JAR file:

```text
target/burp2postman-1.0.0.jar
```

---

## Method 2: Install the Extension in Burp Suite

Follow these steps to load Burp2Postman into Burp Suite.

**Step 1: Open Burp Suite**

Launch Burp Suite on your system.

**Step 2: Navigate to Extensions**

Go to:

```text
Extensions → Installed
```

**Step 3: Click Add**

Click the `Add` button.

**Step 4: Select the extension type**

Choose:

```text
Extension Type: Java
```

**Step 5: Select the JAR file**

Browse to your downloaded or compiled extension:

```text
burp2postman-1.0.0.jar
```

**Step 6: Load the extension**

Click `Next` to load the extension.

**Step 7: Verify installation**

Check:

```text
Extensions → Installed
```

You should see Burp2Postman listed among the installed extensions.

Check the Output and Errors tabs if the extension fails to load.

---

# 🚀 How to Use Burp2Postman

## Step 1: Start Burp Suite

Open Burp Suite and ensure Burp2Postman is loaded successfully.

## Step 2: Capture HTTP Requests

Use Burp Suite to capture HTTP requests.

For example:

```http
GET /api/users HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: application/json
Authorization: Bearer YOUR_TOKEN
```

You can capture requests through:

- Proxy HTTP history.
- Target Site Map.
- Repeater.
- Other Burp tools that expose HTTP requests.

## Step 3: Select Requests

Identify the HTTP requests you want to export.

Select the relevant requests according to your extension's supported export workflow.

## Step 4: Export to Postman

Use the export functionality provided by Burp2Postman.

Depending on the implemented interface, this may be available through:

- A custom Burp Suite extension tab.
- A right-click context menu.
- An export button.

Choose the export option and save the generated Postman collection JSON file.

*The exact menu label and export location should be updated to match your extension's actual interface.*

## Step 5: Locate the Exported File

Your exported file should be a JSON collection.

Example:

```text
Burp2Postman/
    exports/
        postman_collection.json
```

The actual filename and output location depend on the extension configuration.

---

# 📦 Import Collection into Postman

Once you have exported your requests, follow these steps.

**Step 1:** Open Postman.

**Step 2:** Select your workspace.

**Step 3:** Click `Import`.

**Step 4:** Select `Files`.

**Step 5:** Browse and select your exported JSON collection.

Example:

```text
postman_collection.json
```

**Step 6:** Click `Import`.

Your collection should now appear in the Postman sidebar.

---

# 🧪 Testing Exported Requests

After importing the collection:

1. Open the imported collection.
2. Select an individual API request.
3. Review its HTTP method.
4. Check the request URL.
5. Verify headers.
6. Review the request body, if applicable.
7. Configure authentication where required.
8. Send the request to your authorized test environment.

Example:

```http
GET https://example.com/api/users
```

Check the response status, headers and response body.

---

# 🔧 Development and Build

If you want to modify the extension or contribute to development:

**Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/Burp2Postman.git
```

**Navigate to the project**

```bash
cd Burp2Postman
```

**Compile the project**

```bash
mvn clean package -DskipTests
```

**Check generated artifacts**

```bash
find target/ -name "*.jar"
```

Load the newly generated JAR into Burp Suite to test your changes.

---

# 🐛 Troubleshooting

| Problem | Possible Solution |
|---|---|
| Extension fails to load | Check Java compatibility |
| JAR file not found | Verify the target directory |
| Missing dependencies | Check Maven packaging configuration |
| Export fails | Review Burp extension Output and Errors |
| Collection import fails | Verify exported JSON structure |
| Requests missing headers | Review request conversion logic |
| Authentication fails | Check tokens, cookies and credentials |

### Debugging

In Burp Suite, navigate to:

```text
Extensions → Installed → Burp2Postman
```

Review:

- Details
- Output
- Errors

These sections can help identify extension loading and runtime problems.

---

# 🔐 Security Considerations

HTTP requests may contain sensitive information, including:

- Authentication tokens.
- Session cookies.
- API keys.
- Personal information.
- Authorization headers.

Before sharing exported collections:

- Remove sensitive authentication information.
- Avoid committing real credentials to GitHub.
- Use environment variables for reusable secrets.
- Store exported collections securely.
- Test only against authorized applications.

---

# 👨‍💻 Author

**Shaan Abraham**

Cybersecurity Researcher | Bug Bounty Hunter | Security Tool Developer

GitHub: [@shaan-david](https://github.com/shaan-david)

---

# ⚠️ Disclaimer

Burp2Postman is intended for educational purposes, authorized security testing, and legitimate API development workflows.

Users are responsible for ensuring that exported HTTP requests and subsequent testing activities comply with applicable authorization and data-handling requirements.

---

<div align="center">

### ⚡ CAPTURE → EXPORT → IMPORT → TEST

**Simplifying API Testing with Burp Suite and Postman.**

⭐ If you find Burp2Postman useful, consider starring this repository!

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:120A24,50:7C3AED,100:C084FC&height=110&section=footer"/>

</div>
