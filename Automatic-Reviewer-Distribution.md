# Automatic Reviewer Distribution

The automatic reviewer distribution system allows configuring channels for automatic reviewer assignment to review tasks.

## Features

- **Two review types:**
  - `manual` - Manual assignment (default)
  - `queue` - Automatic distribution by queue

- **Vacation check:** The system automatically checks reviewer availability via `absenceService` and skips those who are on vacation

- **Queue management:** Ability to add/remove reviewers from the queue

- **Web UI:** Full-featured web interface for managing review settings

---

## Configuration Methods

You can configure review settings using two methods:

1. **Web Interface (UI)** - Recommended for visual management
2. **Bot Commands** - For quick configuration via chat

---

## Web Interface (UI)

### Accessing Settings

#### Method 1: Through Home Page
1. Open the application home page
2. Find the **"Review Settings"** card
3. Click on the card to navigate to settings

#### Method 2: Direct Link
Open the settings page at:
```
/review/settings?channel_id=CHANNEL_ID
```

**How to find Channel ID?**
- Channel ID can be found in the Mattermost channel URL (after `/channels/`)

### Basic Settings

#### Enabling Automatic Distribution

1. On the review settings page, find the **"Automatic Distribution Status"** toggle
2. Enable the toggle (switch to "Enabled" position)
3. Select **review type**:
   - **Manual Assignment** - Reviewers are assigned manually when creating a task
   - **Automatic Queue Distribution** - Reviewers are distributed automatically according to the queue
4. Click the **"Save Settings"** button

#### Disabling Automatic Distribution

1. On the settings page, click the **"Disable"** button
2. Confirm the action in the dialog window
3. Automatic distribution will be disabled for the channel

### Managing Reviewer Queue

> **Important:** Queue management is only available when review type is **"Automatic Queue Distribution"**

#### Adding a Reviewer

1. In the **"Reviewer Queue"** section, click the **"Add"** button
2. In the opened modal window:
   - Wait for the channel users list to load
   - Type the username or select from the dropdown list
   - Click **"Add"**
3. The reviewer will be added to the end of the queue

#### Removing a Reviewer

1. In the queue table, find the desired reviewer
2. Click the trash icon (🗑️) button in the "Actions" column
3. Confirm deletion in the dialog window
4. The reviewer will be removed from the queue

#### Changing Reviewer Order

1. In the queue table, find the row with the desired reviewer
2. Click and drag the row to the desired position
3. The order will be saved automatically

> **Tip:** Numbers in the first column update automatically when order changes

#### Clearing the Queue

1. In the **"Reviewer Queue"** section, click the **"Clear"** button
2. Confirm the action in the dialog window
3. All reviewers will be removed from the queue

### Creating Review Task via UI

#### Accessing the Page

1. On the home page, find the **"Translate to Review"** card
2. Click on the card to navigate to the creation form

#### Filling the Form

**1. Task Key (Jira)**
- Enter the task key from Jira (e.g., `CASEM-123`, `REN-456`)
- This field is required

**2. Channel Selection**
- Select a channel from the dropdown list
- If only one channel is available, it will be selected automatically
- This field is required

**3. Content Type**
Choose one of the options:
- **Pull Request** - To send a Merge Request link
- **Message** - To send custom text

**4. Content (depending on type)**

**If "Pull Request" is selected:**
- Enter the Merge Request URL in GitLab
- Example: `https://gitlab.example.com/project/-/merge_requests/123`

**If "Message" is selected:**
- Enter the message text that will be sent to the channel

**5. Reviewers (optional)**
- Select one or multiple reviewers from the channel participants list
- If reviewers are not selected, they will be assigned automatically according to channel settings

#### Sending the Task

1. Click the **"Send"** button
2. The system will perform the following actions:
   - Change the task status in Jira to "IN REVIEW"
   - Create a Merge Request in GitLab (if "Pull Request" type is specified)
   - Send a message to the selected channel mentioning the author and reviewers

#### Message Preview

Before sending, you can preview how the message will look:
1. Fill out the form
2. Click the **"Preview"** button
3. The message text that will be sent will be displayed in a modal window

---

## Bot Commands

### Main Commands

- `!review-settings enable [manual|queue]` - Enable automatic distribution
- `!review-settings disable` - Disable automatic distribution  
- `!review-settings status` - Show current channel settings

### Reviewer Queue Management

- `!review-settings add @username` - Add user to reviewer queue
- `!review-settings remove <id>` - Remove reviewer from queue by ID
- `!review-settings list` - Show reviewer queue
- `!review-settings clear` - Clear reviewer queue
- `!review-settings help` - Show help

---

## Usage Examples

### 1. Enable Automatic Queue Distribution

**Via UI:**
1. Open `/review/settings?channel_id=YOUR_CHANNEL_ID`
2. Enable the toggle switch
3. Select "Automatic Queue Distribution"
4. Click "Save Settings"

**Via Command:**
```
!review-settings enable queue
```

### 2. Add Reviewers to Queue

**Via UI:**
1. Click "Add" button in the Reviewer Queue section
2. Select users from the dropdown list
3. Click "Add" for each reviewer

**Via Command:**
```
!review-settings add @john.doe
!review-settings add @jane.smith
!review-settings add @bob.wilson
```

### 3. Check Status

**Via UI:**
- Status is displayed on the settings page

**Via Command:**
```
!review-settings status
```

Result:
```
📋 Review settings for channel:
• Status: ✅ Enabled
• Type: by queue
• Reviewers in queue: 3
• Reviewer list:
  1. @john.doe ✅
  2. @jane.smith 🚫 (on vacation)
  3. @bob.wilson ✅
```

### 4. Change Reviewer Order

**Via UI:**
1. Drag and drop rows in the queue table
2. Order is saved automatically

**Via Command:**
- Order management is only available through UI

---

## Review Types

### Manual Assignment

**How it works:**
- When creating a review task, reviewers are assigned manually
- You can select reviewers in the task creation form
- The reviewer queue is not used

**When to use:**
- When you need flexible reviewer assignment for each task
- When automatic distribution is not needed

### Automatic Queue Distribution

**How it works:**
- Reviewers are distributed automatically according to the queue
- When creating a review task, the system selects the next reviewer from the queue
- Reviewer order can be changed by dragging rows in the table

**When to use:**
- When you need to evenly distribute workload among reviewers
- When there is a fixed list of reviewers for the channel

**Setting up the queue:**
1. Enable automatic distribution
2. Select "Automatic Queue Distribution" type
3. Save settings
4. Add reviewers to the queue (see [Managing Reviewer Queue](#managing-reviewer-queue) section)

---

## How It Works

1. **Creating review task:** When a review task is created (via UI or `!review` command), the system checks channel settings

2. **Automatic assignment:** If automatic queue distribution is enabled, the system:
   - Gets list of active reviewers (not on vacation)
   - Assigns next reviewer from queue
   - Updates task with assigned reviewer

3. **Vacation check:** The system uses `absenceService` to check reviewer availability and automatically skips those who are on vacation

4. **Cron job:** Every minute the system checks tasks without assigned reviewers and automatically assigns them

---

## Integration with Existing System

- Uses existing `absenceService` for vacation checks
- Integrates with `reviewCronService` for automatic assignment
- Compatible with existing `!review` and `!reop` commands
- Uses existing logging system

---

## Logging

All operations are logged with prefix `[ReviewDistributionService]` and `[ReviewCron]` for debugging convenience.

---

## Frequently Asked Questions

### How to find Channel ID?

Channel ID can be found in several ways:
1. In the Mattermost channel URL (after `/channels/`)
2. Contact the system administrator

### Can I configure review for multiple channels?

Yes, review settings are configured separately for each channel. For each channel you need to:
1. Open the settings page with the corresponding `channel_id`
2. Configure parameters for that channel

### What happens if the reviewer queue is empty?

If the reviewer queue is empty and "Automatic Queue Distribution" type is selected:
- When creating a review task, the system will not be able to automatically assign a reviewer
- It is recommended to add reviewers to the queue or select "Manual Assignment" type

### Can I change reviewer order after adding?

Yes, reviewer order can be changed at any time:
1. Drag the reviewer row to the desired position
2. Order is saved automatically

### What to do if I don't see the needed user in the list when adding?

Possible reasons:
- User is not a channel member
- User is already added to the queue (not shown in the list)
- User is deleted from Mattermost or is a bot

---

## Additional Information

- Settings are saved automatically when changed
- Changes are applied immediately after saving
- For automatic distribution to work, settings must be enabled and the queue must not be empty

