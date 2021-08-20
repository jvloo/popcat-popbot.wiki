## Resolve Problem

It doesn't matter if it's present on the "leaderboard.popcat.click", which is used for loading the leaderboard scores.
This is not related to the click API "stats.popcat.click" and would not stop you from sending clicks to PopCat.
You may just ignore the CORS error and wait another 30 seconds for the script to re-send the API request.

![CORS error](https://user-images.githubusercontent.com/54534702/130139967-ebae237a-674c-4fc1-9efd-9f111fadd646.png)

## How to Check If API Request Accepted?

In order to check whether your API request (clicks) is accepted:
1. Tap `F12` to open developer tools
2. Navigate to the "Network" tab
3. Check those lines starting with "pop?pop_count=800&captcha_token..."

![Network Tab](https://user-images.githubusercontent.com/54534702/130139659-dcf3d2c1-27ad-41fe-b695-ee680dd0d9c1.png)

- If the status column shows "200" or "201", this means you API request is accepted.
- Other than those two values, indicates a rejected request (whole line present as red text).

> *TIPS:* You may use the network search bar to filter out only relevant API requests. Just type "pop_count" as the keyword.
>
> ![filter API request](https://user-images.githubusercontent.com/54534702/130141591-f63cc68d-5d2f-4e81-bc4c-97155192d14d.png)

## What Happen If API Request Rejected?

You may check for other [troubleshoot guide](https://github.com/jvloo/popcat-popbot/wiki) or [create an issue](https://github.com/jvloo/popcat-popbot/issues/new) to seek for my help.

---

<a rel="license" href="http://creativecommons.org/licenses/by-nc/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-nc/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-nc/4.0/">Creative Commons Attribution-NonCommercial 4.0 International License</a>. You must give appropriate credit, provide a link to the original GitHub repository, and indicate if changes were made.

Please includes the line below in your redistributed and/or modified content:

> Original author: Xavier Loo (https://github.com/jvloo/popcat-popbot)

