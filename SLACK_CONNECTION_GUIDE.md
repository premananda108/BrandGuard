# Guide: Connecting Slack to n8n

This guide will help you set up the integration between Slack and n8n, allowing you to send messages and automate other tasks.

## Step 1: Create and Configure a Slack App

1.  **Create a new Slack App:**
    *   Go to [https://api.slack.com/apps](https://api.slack.com/apps).
    *   Click **Create New App** and select **From scratch**.
    *   Enter a name for your app (e.g., "n8n Bot") and select your Slack workspace.
    *   Click **Create App**.

2.  **Add Required Scopes:**
    *   After creating the app, select **OAuth & Permissions** from the left-hand menu.
    *   Scroll down to the **Scopes** section.
    *   Under the **Bot Token Scopes** subsection, click **Add an OAuth Scope**.
    *   Find and add the `chat:write` scope. This allows your bot to send messages.
    *   If needed, you can add other scopes (e.g., `channels:read` to read the list of channels).

3.  **Install the App to Your Workspace:**
    *   Scroll up on the **OAuth & Permissions** page.
    *   Click the **Install to Workspace** button.
    *   Confirm the installation by clicking **Allow**.
    *   **Important:** If you added scopes after the initial installation, you will need to click **Reinstall to Workspace** for the new scopes to apply.

4.  **Copy Your Bot Token:**
    *   After installation (or re-installation), the **Bot User OAuth Token** will appear on the same page. It should start with `xoxb-`.
    *   Copy this token. You will need it in n8n.

## Step 2: Create Credentials in n8n

1.  **Open n8n** and navigate to the **Credentials** section.
2.  Click **Add credential**.
3.  Search for and select **Slack**.
4.  In the **Authentication Method** field, select **Access Token**.
5.  In the **Access Token** field, paste the **Bot User OAuth Token** that you copied from the Slack settings.
6.  Click **Save** to store the credentials.

Done! You can now use the Slack node in your workflows by selecting the credentials you just created.

## Working with Private Channels

If you want to send messages to a private channel (one with a lock icon 🔒), you need to perform an additional step. By default, bots cannot see or post in private channels, which will result in a `channel_not_found` error.

To fix this, you must manually add your bot to the channel through its integration settings.

### How to Add a Bot to a Private Channel

1.  Open your private channel in Slack.
2.  Click the channel name at the top to open the details view.
3.  Navigate to the **Integrations** tab.
4.  Click **Add an App**.
5.  Find your bot in the list and add it.

Once the bot is a member of the private channel, n8n will be able to send messages to it successfully.