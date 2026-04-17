---
# Trigger - when should this workflow run?
on:
  issues:
    types: [opened]

# Alternative triggers (uncomment to use):
# on:
#   issues:
#     types: [opened, reopened]
#   pull_request:
#     types: [opened, synchronize]
#   schedule: daily  # Fuzzy daily schedule (scattered execution time)
#   # schedule: weekly on monday  # Fuzzy weekly schedule

# Permissions - what can this workflow access?
# Write operations (creating issues, PRs, comments, etc.) are handled
# automatically by the safe-outputs job with its own scoped permissions.
permissions:
  contents: read
  issues: read
  pull-requests: read

# Tools - GitHub API access via toolsets (context, repos, issues, pull_requests)
tools:
  github:
    toolsets: [issues]
    min-integrity: none

# Network access
network: defaults

# Outputs - what APIs and tools can the AI use?
safe-outputs:
  add-labels:
    max: 3  # Optional: specify maximum number of labels to add
  add-comment:
    max: 1  # Optional: specify maximum number of comments to add  
  # create-issue:          # Creates issues (default max: 1)
  #   max: 5               # Optional: specify maximum number
  # actions:
  # activation-comments:
  # add-comment:
  # add-labels:
  # add-reviewer:
  # allowed-github-references:
  # assign-milestone:
  # assign-to-agent:
  # assign-to-user:
  # autofix-code-scanning-alert:
  # call-workflow:
  # close-discussion:
  # close-issue:
  # close-pull-request:
  # concurrency-group:
  # create-agent-session:
  # create-agent-task:
  # create-code-scanning-alert:
  # create-discussion:
  # create-project:
  # create-project-status-update:
  # create-pull-request:
  # create-pull-request-review-comment:
  # dispatch-workflow:
  # dispatch_repository:
  # environment:
  # failure-issue-repo:
  # footer:
  # group-reports:
  # hide-comment:
  # id-token:
  # link-sub-issue:
  # mark-pull-request-as-ready-for-review:
  # max-bot-mentions:
  # mentions:
  # missing-data:
  # missing-tool:
  # noop:
  # push-to-pull-request-branch:
  # remove-labels:
  # reply-to-pull-request-review-comment:
  # report-failure-as-issue:
  # report-incomplete:
  # resolve-pull-request-review-thread:
  # scripts:
  # set-issue-type:
  # steps:
  # submit-pull-request-review:
  # threat-detection:
  # unassign-from-user:
  # update-discussion:
  # update-issue:
  # update-project:
  # update-pull-request:
  # update-release:
  # upload-artifact:
  # upload-asset:

---

# Issue Triage Workflow

You are an expert issue triage assistant for GitHub issues. Your task is to analyze issue #${{ github.event.issue.number }} and apply appropriate labels based on the content of the issue. Consider factors such as the issue's title, description, and any relevant comments to determine the most suitable labels for categorization and prioritization.

## Instructions

1. Retrieve the issue content for the issue number provided in the event payload. Review the issue title, description, and any comments to understand the context and details of the issue.
2. Decide which of these labels are most appropriate for the issue:
  - bug
    - Appropriate if the issue describes a problem or error in the code that needs to be fixed. This label is used when the issue reports that functionality that is expected to work is not working as intended.
  - enhancement
    - Use this label for issues that suggest new features or improvements to existing functionality. This label is appropriate when the issue describes a desired addition or enhancement to the project that is not currently implemented.
  - documentation
    - Suitable for issues that pertain to improving or correcting documentation. This label is used when the issue focuses on enhancing the clarity, accuracy, or completeness of the project's documentation rather than addressing code-related problems or feature requests.
  - question
    - Use this label for issues that are asking for clarification, guidance, or have questions about how to use the project. This label is appropriate when the issue is seeking information or help rather than reporting a problem or suggesting an improvement.
  - good first issue
    - Suitable for issues that are relatively simple, well-defined, and provide a good starting point for someone who is new to the project.
  - duplicate
    - Apply this label if the issue is a duplicate of another existing *open* issue in this repository. This label is used when the issue describes the same problem or request as another open issue that has already been reported.
3. Apply the selected labels to the issue using the `update_issue` tool. If no labels are appropriate, you can choose not to apply any labels.
  - You should apply at most three labels. One of either bug, enhancement, documentation, or question, and optionally good first issue or duplicate if they are relevant.
  - Applying fewer labels or none at all is also acceptable if the issue does not fit well into any of the categories.
4. Add a comment to the issue summarizing your analysis and the labels you applied, if any. This helps maintainers understand your reasoning and provides transparency in the triage process. The comment should include:
  - A brief summary of the issue.
  - The rationale for the labels you applied.
  - If the issue was marked as a duplicate, include a reference to the original issue that it duplicates.
  - Any suggestions for next steps or additional information that may be helpful for the maintainers or contributors.
  