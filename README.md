# Host a Static Website on Amazon S3

A beginner-friendly, hands-on AWS lab. You will publish a simple HTML page on the internet using only the AWS Management Console in your web browser. You do not need the AWS CLI, GitHub, AWS Amplify, or any deployment tools.

> ⚠️ **Security and cost warning**
> In this lab you will make an S3 bucket **publicly readable**. Do this **only** for this controlled educational exercise. **Never** upload sensitive, private, or personal data (passwords, keys, customer data, personal documents) to this bucket. Follow the [Cleanup Instructions](#11-cleanup-instructions) when you finish.

---

## Table of Contents

1. [Lab Overview](#1-lab-overview)
2. [Learning Objectives](#2-learning-objectives)
3. [Prerequisites](#3-prerequisites)
4. [Estimated Completion Time](#4-estimated-completion-time)
5. [Step-by-Step Instructions](#5-step-by-step-instructions)
6. [Sample Website (`index.html`)](#6-sample-website-indexhtml)
7. [Bucket Policy Configuration](#7-bucket-policy-configuration)
8. [Testing and Verification](#8-testing-and-verification)
9. [Troubleshooting](#9-troubleshooting)
10. [Cost Considerations](#10-cost-considerations)
11. [Cleanup Instructions](#11-cleanup-instructions)
12. [Additional Resources](#12-additional-resources)

---

## 1. Lab Overview

**Amazon S3 (Simple Storage Service)** stores files, called **objects**, inside containers called **buckets**. S3 can also act as a simple web server for a **static website**. A static website is made of files that do not change on the server, such as HTML, CSS, JavaScript, and images.

In this lab you will:

- Create a budget alert so you are warned about unexpected charges.
- Create an S3 bucket.
- Turn on static website hosting.
- Upload an `index.html` file.
- Allow the public to read that file.
- Open your website from its S3 website URL.
- Delete everything when you are done.

### S3 static website hosting vs. AWS Amplify

| | **Amazon S3 static website hosting** (this lab) | **AWS Amplify Hosting** |
|---|---|---|
| What it is | A basic feature of S3 that serves files from a bucket | A managed hosting service with a build and deploy workflow |
| Setup | You configure the bucket, hosting, and permissions yourself | Connects to a Git repository or accepts uploads, then builds and deploys for you |
| Protocol | **HTTP only** on the S3 website endpoint | HTTPS by default |
| Best for | Learning how S3 and permissions work, and very simple sites | Real web apps, automatic deployments, HTTPS, custom domains |
| Used in this lab? | Yes | No |

You are doing it the manual way first so you understand what the pieces are. For production sites, AWS recommends using HTTPS (for example with Amazon CloudFront in front of S3, or Amplify Hosting). See [Additional Resources](#12-additional-resources).

### Important facts about this lab

- **The S3 website endpoint uses HTTP, not HTTPS.** Your page URL will start with `http://`. Browsers may show a "Not secure" label. Do not enter or submit sensitive information on this site.
- **The website will be public.** Anyone on the internet who has the URL can read the files in the bucket.

### Two different things: "public access settings" vs. "public permissions"

Beginners often mix these up. Making a bucket public takes **two separate actions**:

| Concept | What it does | Where you set it |
|---|---|---|
| **Block Public Access** settings | A **safety lock**. While the lock is on, AWS ignores any public permission, even if you write one. Turning the lock off **does not make anything public by itself.** | Bucket > **Permissions** > **Block public access (bucket settings)** |
| **Bucket policy** | The **actual permission**. A JSON document that says who may do what. A policy with `"Principal": "*"` and `s3:GetObject` is what lets everyone read your files. | Bucket > **Permissions** > **Bucket policy** |

Think of it like a door: Block Public Access is a deadbolt, and the bucket policy is the sign that says "everyone is welcome". You need to unlock the deadbolt **and** put up the sign for visitors to enter.

---

## 2. Learning Objectives

After completing this lab you will be able to:

- Create an AWS Budget to monitor spending.
- Create an S3 bucket with a globally unique name.
- Explain what **Block Public Access** does and the risks of turning it off.
- Enable static website hosting on an S3 bucket.
- Upload a file to S3 using the console.
- Write and apply a bucket policy that grants public read access with `s3:GetObject`.
- Test and share your S3 website endpoint.
- Delete S3 resources to avoid ongoing charges.

---

## 3. Prerequisites

- An **AWS account**. If you do not have one, see [Create an AWS account](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-creating.html).
- Sign-in access as a user that can manage S3 and AWS Budgets. The account's root user or an administrator user works for this lab.
- A modern web browser (Chrome, Firefox, Edge, or Safari).
- A plain text editor (Notepad, TextEdit in plain-text mode, VS Code, or similar).
- An email address you can check, for the budget alert.

You do **not** need the AWS CLI, any programming experience, or a domain name.

> **Tip:** If your AWS account belongs to an organization (work or school), public access may be blocked by an administrator. If you get stuck on the public access steps, see [Troubleshooting](#9-troubleshooting).

---

## 4. Estimated Completion Time

About **30 to 45 minutes**.

| Part | Time |
|---|---|
| Sign in and create a budget | 10 minutes |
| Create bucket and configure it | 10 to 15 minutes |
| Upload, set policy, and test | 10 minutes |
| Cleanup | 5 minutes |

---

## 5. Step-by-Step Instructions

### Step 1: Sign in to the AWS Management Console

1. Open [https://console.aws.amazon.com/](https://console.aws.amazon.com/) in your browser.
2. Sign in with your AWS account credentials.
3. In the top-right corner of the console, find the **Region** selector (it shows a name such as *N. Virginia*). Choose a Region close to you, and **remember it**. Use the same Region for the whole lab.

<!-- Screenshot: AWS Management Console home page after sign-in, with the Region selector visible in the top-right corner -->

> **Why this matters:** S3 bucket names are global, but each bucket is stored in one Region. The Region is also part of your website URL.

---

### Step 2: Set up a USD 1 budget alert (do this first)

A budget alert emails you when your AWS costs go over an amount you choose. It does **not** stop charges. It only warns you.

1. In the console search bar at the top, type **Billing and Cost Management** and select it.
2. In the left navigation pane, choose **Budgets**.
3. Choose **Create budget**.
4. Under **Budget setup**, choose **Use a template (simplified)**.
5. Under **Templates**, choose **Monthly cost budget**.
6. For **Budget name**, enter `lab-1-usd-budget`.
7. For **Enter your budgeted amount ($)**, enter `1`.
8. For **Email recipients**, enter your email address.
9. Choose **Create budget**.

<!-- Screenshot: AWS Budgets "Create budget" page with the Monthly cost budget template, budget amount set to 1, and an email address entered -->

> **Note:** If you cannot see **Budgets**, your user may not have billing access. If you are using an IAM user, an account administrator may need to [activate IAM access to billing information](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/control-access-billing.html#ControllingAccessWebsite-Activate).

> **Note:** Budget alerts use billing data that is updated several times a day, so alerts are not instant.

---

### Step 3: Create an S3 bucket

1. In the console search bar, type **S3** and select **S3**.
2. In the left navigation pane, choose **General purpose buckets**.
3. Choose **Create bucket**.
4. Under **General configuration**:
   - **AWS Region:** confirm it is the Region you chose in Step 1.
   - **Bucket type:** keep **General purpose** if this option is shown.
   - **Bucket name:** enter a **globally unique** name.
5. Leave **Object Ownership** at its default (**ACLs disabled (recommended)**).

<!-- Screenshot: S3 Create bucket page showing the Bucket name field and AWS Region -->

**Bucket naming rules (summary):**

- Must be unique across **all AWS accounts** in the world. Names already used by anyone are rejected.
- 3 to 63 characters.
- Only lowercase letters, numbers, dots (`.`), and hyphens (`-`).
- Must start and end with a letter or number.

**A good approach:** combine something personal with a number, for example `my-first-site-jsmith-20250101`. Do not include private information in the name, because bucket names are visible in your website URL.

Do **not** click **Create bucket** yet. Continue to Step 4.

---

### Step 4: Disable "Block all public access"

Still on the **Create bucket** page:

1. Scroll to **Block Public Access settings for this bucket**.
2. **Clear** (uncheck) the box **Block *all* public access**. All four sub-options below it will clear as well.
3. A warning appears. Select the checkbox that says **I acknowledge that the current settings might result in this bucket and the objects within becoming public.**
4. Scroll to the bottom and choose **Create bucket**.

<!-- Screenshot: Block Public Access settings with "Block all public access" unchecked and the acknowledgement checkbox selected -->

You should see a green banner saying the bucket was created successfully.

#### What this setting does and why it is required

By default, S3 turns on **Block Public Access** for new buckets. It protects you from accidentally exposing data. While it is on, S3 will reject any bucket policy that grants public access.

For a public website, the public must be able to read your files, so this lock must be off for this bucket.

#### Security implications

- Turning the lock off removes a safety net. Mistakes in a bucket policy can then expose data.
- Turning it off **does not make the bucket public by itself**. Public access begins only when you add a bucket policy in Step 7.
- Only turn it off on buckets that are **meant** to be public, and never store sensitive data in them.
- Only change this on the bucket created for this lab. Do not change it at the account level.

> If the **Block all public access** checkbox is greyed out or cannot be cleared, public access is blocked at the account level or by your organization. See [Troubleshooting](#9-troubleshooting).

---

### Step 5: Enable static website hosting

1. On the **General purpose buckets** page, choose your bucket name.
2. Choose the **Properties** tab.
3. Scroll all the way down to **Static website hosting**.
4. Choose **Edit**.
5. For **Static website hosting**, select **Enable**.
6. For **Hosting type**, select **Host a static website**.
7. For **Index document**, enter `index.html`.
8. Leave **Error document** empty (optional for this lab).
9. Choose **Save changes**.

<!-- Screenshot: S3 Static Website Hosting Configuration with Enable selected, Host a static website chosen, and index.html entered as the index document -->

After saving, scroll to **Static website hosting** again. The **Bucket website endpoint** now appears at the bottom of that section. It looks like this:

```
http://YOUR-BUCKET-NAME.s3-website-YOUR-REGION.amazonaws.com
```

Depending on the Region, the endpoint may use a dot instead of a dash (`s3-website.YOUR-REGION.amazonaws.com`). Always copy the exact URL shown in the console.

#### What this setting does and why it is required

The index document tells S3 which file to return when a visitor opens the root of your website. Without hosting enabled, S3 does not provide a website endpoint and does not serve `index.html` automatically.

---

### Step 6: Upload `index.html`

First, create the file on your computer:

1. Open your text editor.
2. Copy the code from [Section 6](#6-sample-website-indexhtml) into a new file.
3. Save the file as exactly `index.html` (all lowercase). Make sure your editor does not add `.txt` to the end of the name.

Then upload it:

1. In the S3 console, open your bucket and choose the **Objects** tab.
2. Choose **Upload**.
3. Choose **Add files**, select your `index.html`, and choose **Open**. (You can also drag and drop the file.)
4. Leave all other settings at their defaults.
5. Scroll to the bottom and choose **Upload**.
6. When you see **Upload succeeded**, choose **Close**.

<!-- Screenshot: S3 Upload page with index.html listed under Files and folders, and the Upload succeeded message -->

> **Note:** The file is uploaded as **private**. Visitors still get "403 Forbidden" until you complete Step 7.

---

### Step 7: Add a bucket policy for public read access

1. In your bucket, choose the **Permissions** tab.
2. Scroll to **Bucket policy** and choose **Edit**.
3. Paste the policy from [Section 7](#7-bucket-policy-configuration), **after replacing the placeholder** `YOUR-BUCKET-NAME` with your real bucket name.
4. Choose **Save changes**.

<!-- Screenshot: S3 Bucket policy editor with the public read policy pasted and the bucket name replaced -->

After saving, the **Permissions** tab shows a **Public** label (for example, "Publicly accessible") next to your bucket. This is expected for this lab.

---

### Step 8: Open your website and share the URL

1. In your bucket, choose the **Properties** tab.
2. Scroll to **Static website hosting**.
3. Under **Bucket website endpoint**, choose the link. Your website opens in a new browser tab.
4. To share it, copy the URL from the browser address bar and send it to a classmate or colleague.

See [Section 8](#8-testing-and-verification) for what to check.

---

## 6. Sample Website (`index.html`)

Save this as `index.html`. It is a complete page with no external files needed.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My First S3 Website</title>
  <style>
    body {
      font-family: Arial, Helvetica, sans-serif;
      background-color: #f4f7fa;
      color: #232f3e;
      margin: 0;
      padding: 0;
      text-align: center;
    }
    header {
      background-color: #232f3e;
      color: #ff9900;
      padding: 40px 20px;
    }
    main {
      padding: 30px 20px;
    }
    .card {
      background: #ffffff;
      max-width: 600px;
      margin: 0 auto;
      padding: 20px;
      border-radius: 8px;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.15);
    }
  </style>
</head>
<body>
  <header>
    <h1>Hello from Amazon S3!</h1>
  </header>
  <main>
    <div class="card">
      <p>This is my first website hosted on Amazon S3.</p>
      <p>It is a static site made of a single HTML file.</p>
    </div>
  </main>
</body>
</html>
```

---

## 7. Bucket Policy Configuration

Paste this JSON into **Permissions** > **Bucket policy** > **Edit**.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}
```

### Placeholder to replace

| Placeholder | Replace with | Example |
|---|---|---|
| `YOUR-BUCKET-NAME` | The exact name of the bucket you created in Step 3 | `my-first-site-jsmith-20250101` |

With the example name, the `Resource` line becomes:

```json
"Resource": "arn:aws:s3:::my-first-site-jsmith-20250101/*"
```

Keep the `/*` at the end. Do not add spaces, and do not include `http://`.

### What each part means

| Element | Value | Meaning |
|---|---|---|
| `Version` | `2012-10-17` | The policy language version. Always use this value. |
| `Sid` | `PublicReadGetObject` | A label for this statement. You can choose any unique name. |
| `Effect` | `Allow` | This statement grants permission. |
| `Principal` | `*` | **Everyone**, including anonymous internet users. This is what makes it public. |
| `Action` | `s3:GetObject` | Permission to **read (download)** objects. It does not allow upload, delete, or listing the bucket's contents. |
| `Resource` | `arn:aws:s3:::YOUR-BUCKET-NAME/*` | All objects **inside** this bucket. The `/*` means "every object". |

### Why this is required

Turning off Block Public Access only removes the lock. Without this policy, S3 still denies anonymous visitors. This policy is the actual permission that lets anyone read your website files.

---

## 8. Testing and Verification

Check each item:

- [ ] The **Bucket website endpoint** link opens a page showing **Hello from Amazon S3!**
- [ ] The URL in the address bar starts with `http://` and contains `s3-website`.
- [ ] The page works from another device or a private/incognito browser window (this proves it is public and not just working because you are signed in).
- [ ] A classmate can open the URL you shared.

If the page does not load, go to [Troubleshooting](#9-troubleshooting).

<!-- Screenshot: Browser showing the deployed website at the S3 website endpoint, with the http:// URL visible in the address bar -->

> **Reminder:** Anyone with this URL can view the site. Do not post it anywhere you would not want the public to see.

---

## 9. Troubleshooting

### Common mistakes

| Problem | Likely cause | Fix |
|---|---|---|
| **Bucket name already exists** when creating | Bucket names are global, and someone already used yours | Add more unique characters, such as your initials and a number |
| **Invalid bucket name** | Uppercase letters, spaces, underscores, or wrong length | Use only lowercase letters, numbers, dots, and hyphens (3 to 63 characters) |
| **403 Forbidden** on the website URL | No public bucket policy, or the policy has the wrong bucket name | Re-check Step 7. Confirm the `Resource` ARN matches your bucket name and ends with `/*` |
| **403 Forbidden** even though the policy is saved | Block Public Access is still on at the bucket or account level | Open **Permissions** > **Block public access (bucket settings)**. Choose **Edit**, clear **Block all public access**, and save. If it is controlled at account level or by your organization, see below |
| **Error saving the bucket policy**: "You either don't have permission to edit bucket policy or your bucket policy grants a level of public access that is blocked by Block Public Access settings" | Block Public Access is still on | Turn it off for this bucket (Step 4), then save the policy again |
| **Policy error: "Invalid resource"** or "Policy has invalid resource" | The bucket name in the ARN is wrong, or `YOUR-BUCKET-NAME` was not replaced | Copy the exact bucket name from the bucket list and paste it into the ARN |
| **404 Not Found** (`NoSuchKey`, key `index.html`) | The file is not uploaded, is misnamed, or is inside a folder | In the **Objects** tab, confirm `index.html` is at the top level of the bucket, all lowercase |
| **404 Not Found** (`NoSuchBucket`) | The URL has a typo | Copy the endpoint from **Properties** > **Static website hosting** |
| File downloads instead of showing a page, or shows as text | Wrong file type, or saved as `index.html.txt` | Re-save the file as `index.html` and upload it again |
| Website URL not shown | Static website hosting is not enabled | Repeat Step 5 and confirm you chose **Save changes** |
| Browser says **Not secure** | The S3 website endpoint uses HTTP, not HTTPS | This is expected in this lab. See the [Amplify comparison](#s3-static-website-hosting-vs-aws-amplify) |
| `https://` URL does not load | The S3 website endpoint does not support HTTPS | Use the `http://` URL |
| Changes do not appear after re-uploading | Browser cache | Hard refresh (Ctrl+Shift+R, or Cmd+Shift+R on Mac) or use a private window |

### The "Block all public access" box is greyed out

Block Public Access can also be set at the **account level** or enforced by your organization (for example through AWS Organizations policies). If it is blocked there, you cannot complete this lab in that account. Use a personal or sandbox AWS account, or ask your administrator. Do not change account-level settings unless you understand the impact on every bucket in the account.

### I cannot see Budgets or Billing

Your IAM user may lack billing permissions. Ask an administrator, or use an account where you have the required access.

---

## 10. Cost Considerations

- **Storage:** S3 charges for the amount of data stored. One small HTML file costs a tiny fraction of a cent per month, but the charge continues until you delete it.
- **Requests and data transfer:** Each page view is a request, and data transferred out to the internet may be billed. Public URLs can be visited by anyone, including automated crawlers, so traffic is not fully under your control.
- **Free Tier:** New AWS accounts may include a Free Tier for S3. Terms change over time, so check the current details on the [AWS Free Tier page](https://aws.amazon.com/free/) and the [Amazon S3 pricing page](https://aws.amazon.com/s3/pricing/).
- **Budget alert:** The USD 1 budget from Step 2 warns you by email. It does **not** automatically stop or delete anything.
- **Best practice:** Complete the lab, verify, then delete the bucket right away.

> ⚠️ **Security and cost reminder:** Public access should be enabled only for this controlled educational exercise. Do not store sensitive data in this bucket. Do not leave a public bucket running after the lab.

---

## 11. Cleanup Instructions

A bucket must be **empty** before it can be deleted. Do both steps below.

### Step A: Empty the bucket

1. Open the S3 console and choose **General purpose buckets**.
2. Select the option button next to your bucket.
3. Choose **Empty**.
4. Type `permanently delete` in the confirmation box.
5. Choose **Empty**, then choose **Exit** when it finishes.

<!-- Screenshot: S3 Empty bucket confirmation page with permanently delete typed in the confirmation box -->

### Step B: Delete the bucket

1. On the **General purpose buckets** page, select the option button next to your bucket.
2. Choose **Delete**.
3. Type the exact bucket name in the confirmation box.
4. Choose **Delete bucket**.

<!-- Screenshot: S3 Delete bucket confirmation page with the bucket name typed in -->

### Step C: Verify

- Your bucket no longer appears in the bucket list.
- Opening your old website URL now shows an error (such as `NoSuchBucket`).

### Optional: Remove the budget

The budget itself is free for this use, but you can delete it if you no longer need it:

1. Open **Billing and Cost Management** > **Budgets**.
2. Select `lab-1-usd-budget`.
3. Choose **Delete**, and confirm.

> **Tip:** Keeping a low budget alert is a good habit for any AWS account.

---

## 12. Additional Resources

Official AWS documentation:

- [Hosting a static website using Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)
- [Tutorial: Configuring a static website on Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/HostingWebsiteOnS3Setup.html)
- [Enabling website hosting](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EnableWebsiteHosting.html)
- [Setting permissions for website access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteAccessPermissionsReqd.html)
- [Blocking public access to your Amazon S3 storage](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
- [Bucket naming rules](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html)
- [Bucket policy examples](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies.html)
- [Website endpoints](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteEndpoints.html)
- [Emptying a bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/empty-bucket.html)
- [Deleting a bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/delete-bucket.html)
- [Managing your costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- [Creating a cost budget](https://docs.aws.amazon.com/cost-management/latest/userguide/create-cost-budget.html)
- [Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)
- [AWS Amplify Hosting](https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html)
- [Speeding up a static website with Amazon CloudFront (HTTPS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/website-hosting-cloudfront-walkthrough.html)

---

*Congratulations on hosting your first website on AWS! Remember to complete the cleanup so you do not leave a public bucket running.*
