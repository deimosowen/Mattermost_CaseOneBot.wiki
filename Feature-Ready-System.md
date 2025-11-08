# Feature Ready System

The Feature Ready system allows teams to notify when a feature is ready for merge, track Merge Request statuses, and automatically resolve conflicts.

## Features

- **Web form**: User-friendly web interface for submitting feature ready notifications
- **Jira integration**: Automatic task autocomplete and data population
- **Merge Request tracking**: Automatic monitoring of Back-End, Front-End, and AQA Merge Requests
- **Conflict detection**: Automatic detection of Merge Request conflicts
- **Automatic conflict resolution**: Automatically resolves specific conflicts in Back-End MRs
- **Task closing**: Automatically closes merge tasks in Jira when MRs are merged

## Web Form

Access the form at `/feature` endpoint. The form includes:

- **Task ID**: Jira task ID with autocomplete (e.g., `CASEM-12345`)
- **Task Name**: Automatically populated when task is selected
- **Back-End MR**: Link to Back-End Merge Request
- **Front-End MR**: Link to Front-End Merge Request
- **AQA MR**: Link to AQA Merge Request
- **Merge Tasks**: Tasks that need to be merged (supports multiple tasks)
- **Description**: Optional comment/description

## Automatic Conflict Resolution

The system can automatically resolve conflicts in Back-End Merge Requests under specific conditions:

### Conditions for Auto-Resolution

1. **Only for Back-End MRs**: Automatic resolution works only for `@c1-back` tagged Merge Requests
2. **Specific files only**: Only processes conflicts in:
   - `Sites/CaseMap.Core/CaseMap.Core.csproj`
   - `Sites/CaseMapStart.Core/CaseMapStart.Core.csproj`
3. **FrontendVersion conflicts only**: Only resolves conflicts if:
   - Conflict is exclusively in `FrontendVersion` property
   - No other properties have conflicts in the same block
   - Only one conflict exists in the file

### Resolution Logic

- **Version selection**: Automatically chooses version from current branch (not develop)
- **Automatic commit**: Creates a commit with resolved conflict
- **Notification**: Sends message in Mattermost thread about resolved conflicts

### Example Conflict

```xml
<PropertyGroup>
  <BackendVersion>#(empty)</BackendVersion>
  <FrontendPackage>CasePro.Frontend</FrontendPackage>
<<<<<<< Sites/CaseMap.Core/CaseMap.Core.csproj
  <FrontendVersion>80.0.0-F9848V12012</FrontendVersion>
=======
  <FrontendVersion>80.0.1041-develop</FrontendVersion>
>>>>>>> Sites/CaseMap.Core/CaseMap.Core.csproj
</PropertyGroup>
```

**Resolved to:**
```xml
<PropertyGroup>
  <BackendVersion>#(empty)</BackendVersion>
  <FrontendPackage>CasePro.Frontend</FrontendPackage>
  <FrontendVersion>80.0.0-F9848V12012</FrontendVersion>
</PropertyGroup>
```

## Automatic Task Closing

When a Merge Request is merged, the system:

1. Retrieves merge tasks from `merge_tasks` field (stored as JSON)
2. For each task, checks the task title for role tags: `[Back]`, `[Front]`, or `[AQA]`
3. Matches the tag with the MR role:
   - `@c1-back` → `[Back]`
   - `@c1-front` → `[Front]`
   - `@c1-aqa` → `[AQA]`
4. Closes the matching task in Jira (status: `CLOSED`)
5. Sends notification in Mattermost thread with list of closed tasks

## Merge Request Monitoring

The system automatically monitors Merge Request statuses:

- **Polling frequency**: Every minute
- **Status tracking**: Tracks when MRs reach final status (merged/closed)
- **Notifications**: Sends status updates in Mattermost thread
- **Reactions**: Adds reaction emoji when MR is merged

## Database

### Tables

- `feature_ready` - Feature notifications with task information
  - `task_id` - Jira task ID
  - `task_name` - Task name
  - `merge_tasks` - JSON array of merge task IDs
  - `description` - Optional description
  - `mattermost_post_id` - Mattermost post ID

- `feature_merge_requests` - Relationship between features and Merge Requests
  - `feature_id` - Reference to `feature_ready`
  - `merge_request_id` - Reference to `gitlab_merge_requests`
  - `role` - MR role (`@c1-back`, `@c1-front`, `@c1-aqa`)
  - `has_conflicts` - Conflict status

## Technical Details

### Conflict Resolution Module

Located in `services/gitlabService/conflictResolver.js`:

- `tryResolveBackendConflicts()` - Main function for conflict resolution
- `hasOnlyPropertyConflict()` - Checks if conflict is only in specified property
- `resolveConflict()` - Resolves conflict by selecting version from current branch

### GitLab API Integration

New methods in `services/gitlabService/index.js`:

- `getFileContent()` - Gets file content from repository
- `updateFile()` - Updates file in repository
- `getMergeRequestInfo()` - Gets MR information including branches

## Logging

All operations are logged with prefixes:
- `[FeatureService]` - Feature ready operations
- `[ConflictResolver]` - Conflict resolution operations
- `[FeatureReadyCron]` - Cron job operations

## Error Handling

- Graceful handling of missing files
- Error logging for failed conflict resolutions
- Continues processing other files if one fails
- Notifies about resolved conflicts only if at least one was resolved

