# Deployment Guide: SowfiHost (cPanel)

Follow these steps to host your **Skenetic Billing** project on SowfiHost.

## 1. Prepare Your Files
Before uploading, run the following commands on your local machine:
```bash
npm run build
```
This will create a `dist` folder. All your files are now ready.

## 2. Upload Files to SowfiHost
1.  Log in to your **SowfiHost cPanel**.
2.  Open **File Manager** and navigate to your domain's directory (usually `public_html` or a separate folder).
3.  Upload all files **EXCEPT** `node_modules`.
    *   *Tip: Zip all files locally, upload the zip, and extract it on the server.*

## 3. Setup Node.js App
1.  In cPanel, search for **"Setup Node.js App"**.
2.  Click **"Create Application"**.
3.  Set the following:
    *   **Node.js version**: Choose **20.x** or higher.
    *   **Application mode**: **Production**.
    *   **Application root**: The directory where you uploaded the files.
    *   **Application URL**: Your domain (e.g., `billing.yourdomain.com`).
    *   **Application startup file**: `server/server.ts`
        *   *Note: If cPanel does not support starting with `.ts` files, you may need to use `dist-server/server.js` after running the build.*

## 4. Environment Variables
In the Node.js App setup page, add these **Environment variables**:

| Variable | Value |
| :--- | :--- |
| `NODE_ENV` | `production` |
| `PORT` | `3000` (or leave empty if cPanel handles it) |
| `DATABASE_HOST` | `gateway01.ap-southeast-1.prod.aws.tidbcloud.com` |
| `DATABASE_PORT` | `4000` |
| `DATABASE_USER` | `9vHhFHR8RyeQK35.root` |
| `DATABASE_PASSWORD` | `KPxCHzVRiLQm8Akd` |
| `DATABASE_NAME` | `test` |
| `JWT_SECRET` | `your-secret-key-here` |

## 5. Install Dependencies
1.  After creating the app, click the **"Run npm install"** button in the Node.js App interface.
2.  Wait for it to finish.

## 6. Start the App
1.  Click **"Restart"** or **"Start Application"**.
2.  Visit your URL!

---

### Troubleshooting
-   **Dist folder not found**: Ensure you uploaded the `dist` folder created by `npm run build`.
-   **MySQL Connection**: Ensure your TiDB Cloud allows connections from your hosting IP (or set it to `0.0.0.0/0` temporarily in TiDB dashboard to test).
-   **Permission Denied**: Ensure `invoices/` and `uploads/` folders are writable (usually 755 permission).
