# Chapter 1 — Introduction to Cloud

## What is Cloud?

Storing data and running applications on someone else's computer over the internet is called **Cloud**.

---

## Features of Cloud

1. **Go global in minutes** — Deploy infrastructure worldwide instantly.
2. **Capital Expense → 0 / Operational Expense ↓** — No upfront hardware investment (CapEx); pay only for what you use (OpEx).
3. **Anywhere, Anytime, Any device** — Access resources from any location via the internet.

---

## Types of Cloud

| Type | Description |
|------|-------------|
| **Public** | Hosted by a third-party provider. We don't have control over the underlying resources. |
| **Private** | Hosted on your own infrastructure. Full control over underlying resources. |
| **Hybrid** | Combination of Public + Private cloud. |

---

## Services of Cloud

| Service Model | Full Form | Example | You Own |
|---------------|-----------|---------|---------|
| **IaaS** | Infrastructure as a Service | EC2 | Code + OS |
| **PaaS** | Platform as a Service | DynamoDB | Only Data |
| **SaaS** | Software as a Service | Gmail | Nothing |

### Quick Memory Aid

```
IaaS → Most control  (you manage: Code + OS + Data)
PaaS → Middle ground (you manage: Data only)
SaaS → Least control (provider manages everything)
```

---

## Review Notes

- **CapEx vs OpEx** is a key cloud selling point — traditional on-premise setups require heavy upfront capital expenditure (servers, data centers). Cloud shifts this to operational expenditure (pay-as-you-go).
- **IaaS example — EC2**: AWS gives you a virtual machine. You install the OS, deploy your code, manage scaling.
- **PaaS example — DynamoDB**: AWS manages the database engine and infrastructure. You only interact with your data.
- **SaaS example — Gmail**: Everything is managed. You just use the application.
- The **Shared Responsibility Model** flows from these layers — the more managed the service (IaaS → PaaS → SaaS), the more AWS is responsible for, and the less you need to manage.
