We have several applications that request various data. As a general rule, Brave tries to reduce the accessible data for each connection. This document explains what our current use of scopes are for each application.



### Twitter

We currently request read-only access to the user. This is the least amount of permissions we can request. 

![image](https://user-images.githubusercontent.com/5459225/92142796-f9a13800-edd9-11ea-8192-68b1707faf9a.png)


### Gemini

| Scope | Reason |
| ----- | -------|
| balances:read | Allows us to determine if funds were correctly deposited into a users account |
| account:read | Allows us to receive Verified status and country information. Determines if a user is payable. | 
| payments:create | Allows us to create an address to deposit funds to | 