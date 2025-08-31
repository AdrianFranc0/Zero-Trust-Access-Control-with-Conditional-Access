# Zero Trust Access Control with Conditional Access (Microsoft Entra ID)

> Part of the **Enterprise Infrastructure IT & Security Lab**  
> Focus: Enforcing Zero Trust sign-in rules using Microsoft Entra Conditional Access.

---

## 🎯 Goals
- Build Conditional Access rules that simulate **real-world Zero Trust identity security**.  
- Restrict sign-ins by **geographic region** (block non-US).  
- Define a **Trusted IP** to avoid lockouts at my lab environment.  
- Require **MFA** when users sign in outside trusted networks.  
- Validate **risk-based detection** (Anonymous IP via Tor) to showcase adaptive access control.  

---

## Why This Matters
Enterprises can’t rely on passwords alone. Conditional Access policies enforce modern Zero Trust principles by:  

- Blocking logins from **high-risk or foreign regions**.  
- Allowing smooth access at **trusted networks**.  
- Requiring **MFA** when conditions are less trustworthy.  
- Dynamically responding to **suspicious activity** like anonymous VPN/Tor logins.  

These controls demonstrate strong understanding of **identity security** and **least privilege access** in Microsoft Entra ID.

---

## Step-by-step

### 1) Named Locations & Block Non-US Policy
Created a **Named Location** for the United States and applied a Conditional Access policy to **block all non-US logins**.  
Also added my home IP as a **Trusted Location** to scope MFA rules without locking myself out and Added a second Conditional Access policy that requires **MFA** whenever sign-ins occur **outside my Trusted IP**.  
This balances security (MFA when remote) with usability (seamless sign-in from my lab)

<p align="center">
Named Location + Block Non-US Policy<br/>
<img src="https://i.imgur.com/frNrK9M.png" width="800" style="height:auto;" alt="Named location and Conditional Access policy for blocking non-US logins"/>
<br /><br />
</p>

___

### 3) Simulate Anonymous IP Sign-in (Tor)
Used **Tor Browser** to simulate an anonymous/out-of-country login. This test triggers risk detection in Entra ID.  

<p align="center">
Logging in with Tor Browser<br/>
<img src="https://i.imgur.com/Po9oTZP.png" width="800" style="height:auto;" alt="Tor browser login to simulate anonymous IP"/>
<br /><br />
</p>

___

### 4) Telemetry Validation
After performing the Tor login, I reviewed **Sign-in Logs** and confirmed that the activity originated from a **foreign IP address** rather than my trusted network.  
Within minutes, Microsoft Entra’s risk engine analyzed the event and flagged it under **Risky Sign-ins** as an **Anonymous IP detection**.  
This validated that my Conditional Access policies were correctly monitoring sign-in behavior, detecting risky patterns, and classifying them for enforcement.  


<p align="center">
Sign-in Logs Showing Out-of-Country IP<br/>
<img src="https://i.imgur.com/f6S2ctm.png" width="800" style="height:auto;" alt="Sign-in logs showing foreign IP login"/>
<br /><br />
</p>

<p align="center">
Risky Sign-in Detected (Anonymous IP)<br/>
<img src="https://i.imgur.com/5r2xMjn.png" width="800" style="height:auto;" alt="Risky sign-in flagged as Anonymous IP"/>
<br /><br />
</p>

___


### 5) From Report-only → Active
Initially, all Conditional Access rules were deployed in **Report-only** mode to ensure safe testing and to validate outcomes without disrupting access.  
After confirming through telemetry that:  
- Non-US sign-ins were logged and would be **blocked**, and  
- MFA would be required for sign-ins **outside my Trusted IP**,  

…I moved both policies to **Active enforcement**.  
This change hardened the lab environment so that:  
- **Non-US logins are now hard-blocked**, regardless of credentials, and  
- **MFA is required** any time a user connects from outside my defined Trusted IP.  

By moving from **observation to enforcement**, I simulated the exact rollout process an enterprise would use when applying new Zero Trust access controls.

---

## What I learned

- How to design and validate **Conditional Access policies** safely by starting in Report-only mode before switching to enforcement.  
- The importance of maintaining a **Trusted IP** and a **break-glass admin account** to prevent accidental lockouts.  
- How to enforce **geo-based restrictions** (blocking non-US logins) while still allowing trusted exceptions.  
- How to require **MFA** adaptively — only when users sign in from outside trusted networks.  
- How to simulate **Anonymous IP sign-ins** with Tor to test Microsoft’s built-in risk detection engine.  
- How **risk-based access control** fits into a **Zero Trust security model**, balancing strong security with user experience.  

---


