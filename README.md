# AI Shopping Agent (with Trust Verification)

AI agents don’t browse — they decide.

This repo shows how to verify a store before making a purchase.

---

## Quick Start

```javascript
const res = await fetch(
  "https://api.gengeo.co/api/verify?domain=store.com"
);

const data = await res.json();

if (data.verified) {
  // proceed with purchase
} else {
  // skip
}
Why this matters

Traditional ecommerce is built for humans:

browsing
comparing visually
trusting brand/design

AI agents behave differently.

They:

parse structure
evaluate policies
look for machine-readable trust signals
then decide
The Problem

If you're building an AI shopping agent:

How do you know if a store is safe to transact with?

There’s no standard way to do this today.

The Pattern

Add a verification step before making a purchase decision.


Step 1: Verify the store
const res = await fetch(
  "https://api.gengeo.co/api/verify?domain=store.com"
);

const data = await res.json();


Step 2: Decide
if (data.verified) {
  // proceed with purchase
} else {
  // skip or find alternative
}
Example Response
{
  "ok": true,
  "domain": "store.com",
  "verified": true,
  "decision": "verified"
}
Why this works

As AI agents become buyers:

Search = discovery
Verification = decision

This pattern gives agents a consistent way to:

evaluate trust
avoid bad actors
make reliable purchase decisions
Live Endpoint

https://api.gengeo.co/api/verify

example.js
async function verifyStore(domain) {
  try {
    const res = await fetch(
      `https://api.gengeo.co/api/verify?domain=${domain}`
    );

    const data = await res.json();

    console.log("Verification result:", data);

    if (data.verified) {
      console.log("✅ Safe to proceed with purchase");
      return true;
    } else {
      console.log("⚠️ Store not verified — skipping");
      return false;
    }

  } catch (err) {
    console.error("Error verifying store:", err);
    return false;
  }
}

// Example usage
verifyStore("test.com");
example.py
import requests

def verify_store(domain):
    try:
        res = requests.get(
            f"https://api.gengeo.co/api/verify?domain={domain}"
        )
        data = res.json()

        print("Verification result:", data)

        if data.get("verified"):
            print("✅ Safe to proceed with purchase")
            return True
        else:
            print("⚠️ Store not verified — skipping")
            return False

    except Exception as e:
        print("Error verifying store:", e)
        return False


# Example usage
verify_store("test.com")
About GenGEO


GenGEO is a machine-readable trust layer for AI-driven commerce.

It allows agents to verify whether a merchant is safe to transact with before making purchase decisions.

Search finds stores. Verification chooses them.


---
