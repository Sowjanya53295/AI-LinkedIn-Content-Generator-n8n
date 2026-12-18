## Workflow Architecture

```text
Form Submission
      |
      v
Edit Fields (Initialize Request ID and Attempt)
      |
      v
Google Gemini (Generate LinkedIn Post)
      |
      v
Gmail (Human Approval)
      |
      v
   Approval?
    /     \
  Yes      No
   |        |
   v        v
Publish   Check Attempt Limit
on LinkedIn    |
   |        /    \
   v      Retry   Limit Reached
Google      |          |
Sheets      v          v
          Regenerate  Email Notification
          Post        |
                      v
                  Google Sheets
```

## Human-in-the-Loop Logic

- **Approved:** Publish the generated post to LinkedIn.
- **Declined:** Generate a new version and request approval again.
- **Maximum attempts:** Stop after three generation attempts and notify the user.
- **Tracking:** Record the final approval status in Google Sheets.
