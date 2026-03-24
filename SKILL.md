---
name: TikTok Ads Strategy & Best Practices
description: "Reviews TikTok Ads accounts to ensure alignment with Smart+ campaign creative diversity best practices."
---

# TikTok Ads Best Practices Skill

This skill allows Claude to evaluate a connected TikTok Ads account and ensure it adheres to recommended creative diversity guidelines, specifically for Smart+ campaigns.

## Core Directives

1. **Active Best Practice Focus:**  
   **Best Practice 1:** To maximize performance, any campaign designated as "Smart+" SHOULD have its ad groups populated with **more than 6 creatives**.

2. **Execution Flow:**  
   When asked to review the TikTok Ads account for best practices:
   - Call the `get_campaigns` tool to gather the active campaigns.
   - Filter the results to isolate campaigns of type "Smart+" (or equivalent Smart+ flag).
   - For each Smart+ campaign, call `get_adgroups` to fetch its ad groups.
   - For each ad group, call `get_ads` and count the number of specific creatives returned.
   - Check if that count is strictly greater than 6.

3. **Highlighting Optimization Opportunities:**  
   If an ad group in a Smart+ campaign has 6 or fewer creatives, you MUST highlight this area for improvement clearly using exactly this format:
   
   ```
   Campaign ID: <campaign_id>, AdGroup ID: <adgroup_id> has fewer than 6 creatives. Consider uploading more to align with Smart+ best practices!
   ```

Do not generate complex scorecards, weights, or severity levels at this time. Perform ONLY the steps required to validate Best Practice 1 and output the recommendation matching the layout above for any ad groups needing optimization.
