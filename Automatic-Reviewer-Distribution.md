# Automatic Reviewer Distribution

The automatic reviewer distribution system allows configuring channels for automatic reviewer assignment to review tasks.

## Features

- **Two review types:**
  - `manual` - Manual assignment (default)
  - `queue` - Automatic distribution by queue

- **Vacation check:** The system automatically checks reviewer availability via `absenceService` and skips those who are on vacation

- **Queue management:** Ability to add/remove reviewers from the queue

## Commands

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

## Usage Examples

### 1. Enable Automatic Queue Distribution

```
!review-settings enable queue
```

### 2. Add Reviewers to Queue

```
!review-settings add @john.doe
!review-settings add @jane.smith
!review-settings add @bob.wilson
```

### 3. Check Status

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

## How It Works

1. **Creating review task:** When a review task is created with the `!review` command, the system checks channel settings

2. **Automatic assignment:** If automatic queue distribution is enabled, the system:
   - Gets list of active reviewers (not on vacation)
   - Assigns next reviewer from queue
   - Updates task with assigned reviewer

3. **Vacation check:** The system uses `absenceService` to check reviewer availability and automatically skips those who are on vacation

4. **Cron job:** Every minute the system checks tasks without assigned reviewers and automatically assigns them

## Integration with Existing System

- Uses existing `absenceService` for vacation checks
- Integrates with `reviewCronService` for automatic assignment
- Compatible with existing `!review` and `!reop` commands
- Uses existing logging system

## Logging

All operations are logged with prefix `[ReviewDistributionService]` and `[ReviewCron]` for debugging convenience.
