## Resolve Problem

The problem exists because you have sent API request to the PopCat API too often.

There is a hard limit at the PopCat server where you are restricted to send one request in the interval of 30 seconds (800 clicks per 30 seconds). The restriction is enforced per IP address.

Therefore, please make sure you run only one PopCat per device (or IP address), including those you never use bot script.

![429 error](https://user-images.githubusercontent.com/54534702/130142815-ecfd8816-d61f-44a4-9a2f-3b39452537d4.png)

![429 error](https://user-images.githubusercontent.com/54534702/130139659-dcf3d2c1-27ad-41fe-b695-ee680dd0d9c1.png)

## Still Facing Problem When Running Only 1 PopCat?

Sometimes, the server may throw 429 error because they detect that you are sending API request too often even in every 30 seconds. But the case is rare and it only persist in 1~2 requests, and become normal after that.

However, if you're getting the 429 error too frequent in the short time. You may check the next section.

## Getting 429 Error Too Frequent?

If you spot that the rejected request appears very frequent, you may try to:

1. Reconnect internet on you device
2. Clear browser cookie & refresh PopCat website
3. Run again the script

If the error still persist, you might need to stop for 12 hours (Some claimed that this happens because your IP address has been blocked by the server for 12 hours).

Not answered your question? You may [create an issue](https://github.com/jvloo/popcat-popbot/issues/new) to seek for my help.

