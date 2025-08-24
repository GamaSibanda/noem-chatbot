Step A — Create a repo + turn on GitHub Pages

Go to New repository and create one named noem-chatbot (public).

Click Add file → Create new file, name it index.html (paste the code from Step C below). Commit.

In the repo: Settings → Pages

Source: Deploy from a branch

Branch: main / / (root) → Save

After a minute, your site will be live at:
https://YOUR_GITHUB_USERNAME.github.io/noem-chatbot/
Your chatbot page is:
https://YOUR_GITHUB_USERNAME.github.io/noem-chatbot/index.html

You’ll iframe that URL into Xtensio.

Step B — (Optional but recommended) Create a “webhook-to-email” with Zapier

You said: “I want the bot to send me emails of users that it captures.”
Since browsers can’t send emails directly, we’ll post captured data to a webhook, and the webhook will email you.

Fastest path:

In Zapier, make a Zap:

Trigger: Webhooks by Zapier → Catch Hook → copy the Custom Webhook URL (looks like https://hooks.zapier.com/hooks/catch/...).

Action: Email by Zapier (or Gmail) → set To = your address, Subject = “New Bot Lead”, Body = include JSON fields (name/email/message/etc) from the webhook.

Turn the Zap ON.

Keep that webhook URL handy — you’ll paste it into the code below.

Prefer Make.com or your own serverless function? That works too — just replace the webhook URL.

Step C — Paste this into index.html (update the three TODOs)

Replace YOUR_NOEM_API_KEY_HERE with your Noem bot key.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Noem Chatbot (GitHub Pages)</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    html, body { height: 100%; margin: 0; }
    #bot-container { width: 100%; height: 100vh; }
    /* optional: keep the chat nice and flush in the iframe */
  </style>
</head>
<body>
  <div id="bot-container"></div>

  <!-- Noem ChatBot library -->
  <script src="https://app.noem.ai/js/ChatBot.js"></script>

  <script>
    /*************  TODO #1 — Your Noem API key  *************/
    const NOEM_API_KEY = "YOUR_NOEM_API_KEY_HERE";

    /*************  TODO #2 — Webhook to email you leads  *************/
    // Use a Zapier "Catch Hook" URL, Make.com webhook, or your own endpoint.
    const LEAD_WEBHOOK_URL = "YOUR_ZAPIER_OR_WEBHOOK_URL_HERE";

    // purely optional: some webhooks like receiving a 'to' email explicitly
    const OWNER_EMAIL = "you@example.com";

    /*************  User object (optional)  *************
     * If you know the visitor (e.g., logged-in customers), fill this.
     * If not, leave fields null and let the bot collect their info via its flow.
     * NOTE: If the bot needs to email the *user*, you must provide user.email here
     * or have the bot collect it in conversation.
     ****************************************************/
    const currentUser = {
      userId: null,           // e.g., "12345" or their email; null for anonymous
      displayName: "user",    // e.g., "Alex"
      profilePic: null,       // e.g., "https://example.com/avatar.png"
      email: null             // REQUIRED if you want the bot to email the user directly
      // You can add custom fields that your bot logic might read.
    };

    // Bot UI options
    const nbOptions = {
      inputMessagePlaceHolderText: "Type your message here...",
      disableCSS: false,
      disableFabButton: true // inline embed only (no floating FAB)
    };

    // Mount bot inline in #bot-container
    const bot = new ChatBot(
      NOEM_API_KEY,
      currentUser,
      "bot-container",
      nbOptions
    );

    /***************************************************************
     * Send captured leads to your webhook so you get EMAIL alerts.
     * This handler depends on the event name/payload your bot fires.
     * Common patterns are "lead_captured", "form_submitted", or
     * a custom event. If Noem uses a different event name, change it.
     ***************************************************************/
    bot.onEventTriggered = (event, data) => {
      console.log("[Noem Event]", event, data);

      // Adjust this condition to the actual event name your bot emits
      const looksLikeLead =
        (event && event.toLowerCase().includes("lead")) ||
        (data && (data.email || data.userEmail || data.contactEmail));

      if (looksLikeLead && LEAD_WEBHOOK_URL) {
        // Build a clean payload for your email Zap/endpoint
        const payload = {
          event,
          ownerEmail: OWNER_EMAIL,
          // Try common lead fields; keep what you have, drop what you don't
          name: data?.name || data?.fullName || data?.displayName || currentUser?.displayName || "",
          email: data?.email || data?.userEmail || "",
          phone: data?.phone || data?.phoneNumber || "",
          company: data?.company || "",
          message: data?.message || data?.notes || "",
          timestamp: new Date().toISOString(),
          // Include raw in case you want to map fields later in Zapier
          raw: data || {}
        };

        fetch(LEAD_WEBHOOK_URL, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(payload)
        }).then(() => {
          console.log("Lead forwarded to webhook");
        }).catch(err => {
          console.warn("Lead webhook failed:", err);
        });
      }
    };

    bot.init();
  </script>
</body>
</html>
<iframe
  src="https://YOUR_GITHUB_USERNAME.github.io/noem-chatbot/index.html"
  width="100%"
  height="700"
  style="border:0; overflow:hidden;"
  loading="lazy"
  allow="clipboard-write; clipboard-read">
</iframe>
Awesome — since you’re already signed in to GitHub, here’s the quickest path to get your Noem bot live on **GitHub Pages** *and* email you whenever a lead/user is captured.

---

# Step A — Create a repo + turn on GitHub Pages

1. Go to **New repository** and create one named `noem-chatbot` (public).
2. Click **Add file → Create new file**, name it `index.html` (paste the code from Step C below). Commit.
3. In the repo: **Settings → Pages**

   * **Source**: `Deploy from a branch`
   * **Branch**: `main` / `/ (root)` → **Save**
4. After a minute, your site will be live at:
   `https://YOUR_GITHUB_USERNAME.github.io/noem-chatbot/`
   Your chatbot page is:
   `https://YOUR_GITHUB_USERNAME.github.io/noem-chatbot/index.html`

You’ll iframe that URL into Xtensio.

---

# Step B — (Optional but recommended) Create a “webhook-to-email” with Zapier

You said: “I want the bot to send me emails of users that it captures.”
Since browsers can’t send emails directly, we’ll post captured data to a webhook, and the webhook will email you.

Fastest path:

1. In Zapier, make a **Zap**:

   * **Trigger**: *Webhooks by Zapier* → **Catch Hook** → copy the **Custom Webhook URL** (looks like `https://hooks.zapier.com/hooks/catch/...`).
2. **Action**: *Email by Zapier* (or Gmail) → set **To** = your address, Subject = “New Bot Lead”, Body = include JSON fields (name/email/message/etc) from the webhook.
3. Turn the Zap **ON**.
4. Keep that webhook URL handy — you’ll paste it into the code below.

> Prefer Make.com or your own serverless function? That works too — just replace the webhook URL.

---

# Step C — Paste this into `index.html` (update the three TODOs)

* Replace `YOUR_NOEM_API_KEY_HERE` with your Noem bot key.
* Replace `YOUR_ZAPIER_OR_WEBHOOK_URL_HERE` with your webhook URL (from Step B).
* Optionally set `OWNER_EMAIL` (for your own reference or if your webhook wants it).

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Noem Chatbot (GitHub Pages)</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    html, body { height: 100%; margin: 0; }
    #bot-container { width: 100%; height: 100vh; }
    /* optional: keep the chat nice and flush in the iframe */
  </style>
</head>
<body>
  <div id="bot-container"></div>

  <!-- Noem ChatBot library -->
  <script src="https://app.noem.ai/js/ChatBot.js"></script>

  <script>
    /*************  TODO #1 — Your Noem API key  *************/
    const NOEM_API_KEY = "YOUR_NOEM_API_KEY_HERE";

    /*************  TODO #2 — Webhook to email you leads  *************/
    // Use a Zapier "Catch Hook" URL, Make.com webhook, or your own endpoint.
    const LEAD_WEBHOOK_URL = "YOUR_ZAPIER_OR_WEBHOOK_URL_HERE";

    // purely optional: some webhooks like receiving a 'to' email explicitly
    const OWNER_EMAIL = "you@example.com";

    /*************  User object (optional)  *************
     * If you know the visitor (e.g., logged-in customers), fill this.
     * If not, leave fields null and let the bot collect their info via its flow.
     * NOTE: If the bot needs to email the *user*, you must provide user.email here
     * or have the bot collect it in conversation.
     ****************************************************/
    const currentUser = {
      userId: null,           // e.g., "12345" or their email; null for anonymous
      displayName: "user",    // e.g., "Alex"
      profilePic: null,       // e.g., "https://example.com/avatar.png"
      email: null             // REQUIRED if you want the bot to email the user directly
      // You can add custom fields that your bot logic might read.
    };

    // Bot UI options
    const nbOptions = {
      inputMessagePlaceHolderText: "Type your message here...",
      disableCSS: false,
      disableFabButton: true // inline embed only (no floating FAB)
    };

    // Mount bot inline in #bot-container
    const bot = new ChatBot(
      NOEM_API_KEY,
      currentUser,
      "bot-container",
      nbOptions
    );

    /***************************************************************
     * Send captured leads to your webhook so you get EMAIL alerts.
     * This handler depends on the event name/payload your bot fires.
     * Common patterns are "lead_captured", "form_submitted", or
     * a custom event. If Noem uses a different event name, change it.
     ***************************************************************/
    bot.onEventTriggered = (event, data) => {
      console.log("[Noem Event]", event, data);

      // Adjust this condition to the actual event name your bot emits
      const looksLikeLead =
        (event && event.toLowerCase().includes("lead")) ||
        (data && (data.email || data.userEmail || data.contactEmail));

      if (looksLikeLead && LEAD_WEBHOOK_URL) {
        // Build a clean payload for your email Zap/endpoint
        const payload = {
          event,
          ownerEmail: OWNER_EMAIL,
          // Try common lead fields; keep what you have, drop what you don't
          name: data?.name || data?.fullName || data?.displayName || currentUser?.displayName || "",
          email: data?.email || data?.userEmail || "",
          phone: data?.phone || data?.phoneNumber || "",
          company: data?.company || "",
          message: data?.message || data?.notes || "",
          timestamp: new Date().toISOString(),
          // Include raw in case you want to map fields later in Zapier
          raw: data || {}
        };

        fetch(LEAD_WEBHOOK_URL, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(payload)
        }).then(() => {
          console.log("Lead forwarded to webhook");
        }).catch(err => {
          console.warn("Lead webhook failed:", err);
        });
      }
    };

    bot.init();
  </script>
</body>
</html>
```

---

# Step D — Embed in Xtensio

In your Xtensio **Embed** module, paste:

```html
<iframe
  src="https://YOUR_GITHUB_USERNAME.github.io/noem-chatbot/index.html"
  width="100%"
  height="700"
  style="border:0; overflow:hidden;"
  loading="lazy"
  allow="clipboard-write; clipboard-read">
</iframe>
```

---

## Notes on “sending emails of users it captures”

* **If you want the bot to email *the user*** (e.g., send them a transcript or follow-up), make sure the user’s email is known: either set `currentUser.email` *or* have your bot’s flow collect it.
* **If you want the bot to email *you*** whenever it captures a user/lead, use the **webhook** approach above (Step B + code hook). The browser posts lead data to your webhook; the webhook sends you an email.

If you tell me which event name Noem emits for lead capture (e.g., exactly `lead_captured` vs `form_submitted`), I’ll tailor the `onEventTriggered` condition for you so it catches precisely the right signal.
Great question — and I’m glad you asked before pasting 👍

**if your GitHub repo is public, your API key will be visible to anyone** who views the source code. Since the chatbot runs entirely in the browser, the key is sent to every visitor anyway — so technically, anyone can see it in **View Source** or the **Network tab** of their browser, even if you don’t host it on GitHub.

👉 In other words:

* If the key is only meant for **client-side use** (like embedding the bot widget), then Noem designed it to be public-facing. That’s safe enough, because it just identifies your bot, not full account access.
* If the key is meant to be **kept secret**, you’d need a backend proxy to protect it — but from what you showed, Noem intends for you to paste it in websites directly.

---

### Options:

1. **Public repo** → your API key is visible to everyone.
   (But it already would be visible to any site visitor anyway.)
2. **Private repo** → only you see the code, but the live GitHub Pages site won’t work (GitHub Pages requires public visibility).
3. **Safer hosting** → if you want to keep the repo private *and* serve pages, you’d need another host (e.g., Netlify, Vercel, or your own server).

---

✅ My recommendation:

* Treat the Noem API key as a **public embed key** (like a Google Maps API key).
* Keep your repo public so GitHub Pages works.
* If you’re worried, double-check with Noem support that your bot key is safe for embedding (but 99% of chatbot vendors design it this way).

---

Do you want me to show you how to **lock the repo public but hide the API key in a GitHub Secret + GitHub Action** that injects it at build time? Or would you prefer the simpler “just paste the key in, it’s fine because it’s public anyway” approach?


Replace YOUR_ZAPIER_OR_WEBHOOK_URL_HERE with your webhook URL (from Step B).

Optionally set OWNER_EMAIL (for your own reference or if your webhook wants it).
