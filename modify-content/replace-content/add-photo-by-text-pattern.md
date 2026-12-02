---
icon: image-landscape
---

# Add Photo by Text Pattern

Add one photo to a forwarded text-only message when it matches a pattern you set. The message text becomes the photo caption. Other task settings can still change the text.

For example, you can attach a promotional photo to each text message that mentions “Riyadh”. Messages that do not match continue through the task as usual. To swap a photo already attached to a message, use **Replace photo by caption**.

### Before you start

* Connect Telegram to AutoForward and check that your **Platinum** or **Trial Platinum** plan is active.
* Have a forwarding task ready to assign. The task must be running when you test. Saving the rule leaves the task’s running state and earlier messages as they are.
* Have one photo `file_id` that works with the task’s sending account or bot.

### 1. Get the photo `file_id`

1. Open [@FindMyIDs\_Bot](https://t.me/FindMyIDs_Bot) in Telegram and tap **Start** if needed.
2. Send or forward the image as a **Telegram Photo**. Choose Telegram’s regular photo option when attaching the image.
3. In **Photo info**, copy the full `file_id` value. Telegram also displays a separate `file_unique_id`. The rule takes one photo `file_id`.

If the task sends from a personal Telegram account, get the ID using the account connected to AutoForward. If the task uses **Bot Sender**, use a `file_id` that works with that bot. The ID returned by the utility bot may be incompatible with the bot that sends your messages.

### 2. Create and assign the rule

#### On the app or web

1. Open **Replace**, select **+**, then choose **Add Photo by Text Pattern** under **Replace Type**.
2. Enter a **Label**, such as `riyadh`.
3. In **Text pattern (Python regex)**, enter the word or pattern you want to match. For example, `(?i)\bRiyadh\b` matches the word “Riyadh” regardless of case.
4. Paste the ID into **Photo file\_id**.
5. Choose **Select Task**, select your forwarding task, and select **Create Replace**.

<figure><img src="../../.gitbook/assets/image (62).png" alt=""><figcaption></figcaption></figure>

#### On the Telegram control bot

Send the following command. Substitute the photo’s actual `file_id` for `PHOTO_FILE_ID`.

```
/replace add riyadh_add_photo (?i)\bRiyadh\b -> PHOTO_FILE_ID
```

The command creates an unassigned rule. Next, open **Replace**, select the rule and activate it for the forwarding task you want to use.

### 3. Check the result

With the example pattern, send two new text-only messages to the running task’s source chat.

* **“Updates from Riyadh”** should arrive once with one photo and the message text in its caption.
* **“Updates from Dubai”** should arrive once as text.

Use a test task configured to forward both messages so you can verify the effect of the Add Photo rule.

### Edit or stop applying the rule

* Open the rule under **Replace** and select **Edit Replace** to change the text pattern or photo ID.
* To stop applying the rule on one task, open the rule in that task’s **Replace** settings and select **DEACTIVATE**. For a rule applied to all tasks, select **Deactivate For All Tasks**.
* Select **Delete** to remove the rule.

### If a matching message still arrives as text

1. Confirm that the rule is assigned to the correct running task and that the original text matches the pattern.
2. Check that the `file_id` works with the task’s sending account or bot. Saving the rule confirms that the configuration was stored.
3. Check the caption length. The task may send the full text if the caption exceeds 1,024 UTF-16 units or Telegram rejects the photo and confirms the message was not posted.
4. After making changes, send a new text-only message to test again.
