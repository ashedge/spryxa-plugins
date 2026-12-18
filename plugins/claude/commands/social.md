---
description: Review your social content queue, or draft and schedule posts
argument-hint: "[what to post, or a platform]"
disable-model-invocation: true
---

Follow the `managing-spryxa-social` skill. Use the post or platform the user supplied.

1. Make sure a project is active, then read
   `spryxa_list_content_review_queue` and `spryxa_list_platform_connections`.
2. With no request, report failed posts first, then posts waiting for approval,
   then what is scheduled. Recommend one next step.
3. To draft something new, check that the queue doesn't already cover it. State
   the credit cost and wait for a yes before `spryxa_start_content_generation`.
4. Show the full draft before offering to schedule it. Confirm the date, time
   and timezone.

Never schedule, approve or publish without the user's explicit yes to that post.
